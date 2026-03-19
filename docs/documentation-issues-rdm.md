
# Documentação Técnica do Modelo de Dados Power BI – Problemas e RDMs


> Versão: 1.2  
> Autor: Agilidade e Eficiência  
> Data: 2025-09-15  

<br>

## 1. Objetivo  

Este documento descreve **arquitetura, modelagem, automação e governança** para o pipeline **Jira → n8n → GitBucket → Power BI**, cobrindo:  

- Estrutura de dados (fato e dimensões).  
- Padrões de modelagem (estrela, chaves, nomenclatura).  
- Automação incremental com **watermark + upsert** no n8n.  
- Configuração do **incremental refresh** no Power BI Service.  
- Boas práticas de versionamento e governança.  

<br>

## 2. Arquitetura e Fluxo  

1. **Jira (Fonte)** →  
2. **n8n (Full Load + Incremental)** →  
3. **GitBucket (Raw + Curated)** →  
4. **Power BI Desktop (Modelo Estrela)** →  
5. **Power BI Service (Agendamento + Distribuição)**  

📌 Notas:  
- n8n coleta dados brutos (JSON) e consolida CSVs curados.  
- Full Load (histórico completo) e Incremental (últimas 24h).  
- GitBucket é repositório oficial e versionado.  
- Power BI aplica refresh incremental configurado no Service.  

<br>

## 3. Estrutura de Dados  

### 3.1. Tabela Fato — `Fato_Problemas`  

| Problema_ID | Chave_Item | Data_Criado | Data_Atualizado | Responsavel_ID | Status_ID | Prioridade_ID | Categoria_ID | Situação | Tempo_Aberto (dias) |
|-------------|------------|-------------|-----------------|----------------|-----------|---------------|--------------|----------|---------------------|

- `Data_Criado` e `Data_Atualizado` ligadas à **Dim_Calendário**.  
- `Problema_ID` é a chave primária.  
- Campos extras como **Gerência**, **Solicitante** e **is_deleted** podem ser adicionados.  

### 3.2. Dimensões  

- **Dim_Responsável** – Identificação do responsável.  
- **Dim_Solicitante** – Solicitante original.  
- **Dim_Status** – Situações possíveis.  
- **Dim_Prioridade** – Níveis de prioridade.  
- **Dim_Categoria** – Classificação da ocorrência.  
- **Dim_Gerência** – Campo organizacional extra.  
- **Dim_Calendário** – Datas (Ano, Mês, Trimestre, etc.).  

<br>

## 4. n8n — Workflows  

### 4.1 Full Load (Histórico)  
- Trigger manual.  
- Paginação na API Jira (`startAt`, `maxResults`).  
- Exporta **raw JSON** e gera **CSV curado**.  
- Salva em `/raw/YYYY/MM/dd/` e `/curated/fato_problemas.csv`.  

### 4.2 Incremental (Diário)  
- Trigger: Cron (07h00, 11h00, 15h00).  
- Usa `last_watermark.json` para buscar atualizações.  
- Faz **upsert** no CSV gold (`merge por Problema_ID`).  
- Atualiza watermark e faz commit no GitBucket.  

✅ Implementado e validado.  

<br>

## 5. Power BI — Ingestão e Incremental Refresh  

### 5.1 Parâmetros  
- `RangeStart` e `RangeEnd` (datetimezone).  

### 5.2 Exemplo de M (híbrido)  

```m
seedThreshold = #datetime(2021,1,1,0,0,0),
fullUrl = "https://api.bitbucket.org/.../fato_problemas.csv",
n8nUrl = "https://automation.app.n8n.cloud/webhook/get-problem",
StartText = DateTimeZone.ToText(RangeStart, "yyyy-MM-dd"),
EndText   = DateTimeZone.ToText(RangeEnd, "yyyy-MM-dd"),
SourceBinary =
    if DateTime.From(RangeStart) <= seedThreshold
    then Web.Contents(fullUrl)
    else Web.Contents(n8nUrl, [Query=[RangeStart=StartText, RangeEnd=EndText]]),
Fonte = Csv.Document(SourceBinary, [Delimiter=",", Encoding=65001])
```

### 5.3 Filtro técnico  

```m
FiltroIncremental =
    Table.SelectRows(EtapaAnterior,
        each [Atualizado] >= RangeStart and [Atualizado] < RangeEnd)
```

### 5.4 Configuração no Service  
- Histórico = 6 anos.  
- Incremental = últimos 5 dias.  
- Dataset publicado com credenciais salvas.  
- Refresh automático em **07h00, 11h00, 15h00**.  

✅ Validado no PROD.  

<br>

## 6. Modelo Estrela (ERD Simplificado)  

| Chave Fato        | Dimensão Associada |
|-------------------|--------------------|
| Responsavel_ID    | Dim_Responsável    |
| Solicitante_ID    | Dim_Solicitante    |
| Status_ID         | Dim_Status         |
| Prioridade_ID     | Dim_Prioridade     |
| Categoria_ID      | Dim_Categoria      |
| Data_Criado       | Dim_Calendário     |
| Data_Atualizado   | Dim_Calendário     |

<br>

## 7. Medidas DAX — Blocos Prontos  

### 7.1 Contagens  

```dax
Qtd Problemas = COUNTROWS(Fato_Problemas)

Qtd Problemas Fechados =
CALCULATE([Qtd Problemas], Fato_Problemas[Situação] IN {"Resolvido","Fechado"})

Qtd Problemas Abertos =
CALCULATE([Qtd Problemas], NOT(Fato_Problemas[Situação] IN {"Resolvido","Fechado"}))
```

### 7.2 Temporais  

```dax
Qtd Problemas Acumulado (YTD) =
TOTALYTD([Qtd Problemas], 'Dim_Calendario'[Data])

Qtd Problemas PY =
CALCULATE([Qtd Problemas], SAMEPERIODLASTYEAR('Dim_Calendario'[Data]))

Variação % Ano a Ano =
DIVIDE([Qtd Problemas]-[Qtd Problemas PY], [Qtd Problemas PY])
```

### 7.3 Tempo de Resolução  

```dax
Tempo Médio Resolução (dias) =
CALCULATE(
  AVERAGEX(
    FILTER(Fato_Problemas, Fato_Problemas[Situação] IN {"Resolvido","Fechado"}),
    DATEDIFF(Fato_Problemas[Data Criado], Fato_Problemas[Data Atualizado], DAY)
  ),
  USERELATIONSHIP('Dim_Calendario'[Data], Fato_Problemas[Data Atualizado])
)
```

### 7.4 SLA/Prioridade  

```dax
% Problemas Alta Prioridade =
DIVIDE(
  CALCULATE([Qtd Problemas], Fato_Problemas[Prioridade] = "Alta"),
  [Qtd Problemas]
)
```

<br>

## 8. Testes e Validação  

- Full Load validado com lote reduzido.  
- Incremental validado com **watermark + upsert**.  
- Power BI validado com RangeStart/RangeEnd.  
- Refresh Service validado em todos os horários.  

<br>

## 9. Segurança e Governança  

- Tokens armazenados em parâmetros seguros.  
- Webhook protegido por header + token.  
- Auditoria em logs do n8n + commits GitBucket.  

<br>

## 10. Versionamento e Boas Práticas  

- Nomenclatura PBIX: `[Projeto]_[ENV]_[Descrição]_vX.Y.pbix`.  
- Estrutura:  
  - `/dev` → arquivos de trabalho.  
  - `/prod` → versões publicadas.  
  - `/backup` → snapshots críticos.  
- Fluxo: **DEV → validar → PROD → publicar**.  

    ![Fluxo de Versionamento](/docs/assets/imgs/fluxo-versionamento-bitbucket.svg)

<br>

## 11. Status e Próximos Passos  

✅ Workflow incremental implementado.  
✅ Refresh incremental configurado no Power BI Service.  
✅ Agendamento ativo (07h, 11h, 15h).  

**Próximos passos:**  
- Criar alertas para falhas no n8n.  
- Evoluir dimensões derivadas → n8n.  
- Expandir métricas SLA e análises de Kanban.  

---

<br>

*Fim do Documento.*
