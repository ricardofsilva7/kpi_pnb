# Documentação Técnica do Modelo de Dados Power BI – Work Items

> **Versão:** 1.0  
> **Autor:** Agilidade e Eficiência  
> **Data:** 2025-10-21  

---

## 1. Objetivo  

Este documento descreve a **arquitetura, modelagem e governança** do pipeline de dados para o **dashboard de Work Items (Jira → n8n → GitBucket → Power BI)**.  

O objetivo do modelo é permitir **monitoramento e análise do fluxo de trabalho** de itens Jira — **histórias, tarefas e falhas** — com foco em:  
- Aging e tempo em andamento;  
- Acompanhamento por tribo, squad e sigla;  
- Identificação de gargalos (status intermediários como *Parking Lot*, *Ready for QA*, *QA*);  
- Evolução do WIP (Work In Progress) ao longo do tempo.  

---

## 2. Arquitetura e Fluxo  

1. **Jira (Fonte)**  
   - Extração via API REST (Work Items, Status Changelog, Responsáveis, etc.).  
2. **n8n (Orquestração)**  
   - Full load inicial e incremental via watermark.  
   - Merge (upsert) em CSV curado.  
3. **GitBucket (Camada de Armazenamento e Versionamento)**  
   - Estrutura `/raw` e `/curated`.  
4. **Power BI (Modelagem e Visualização)**  
   - Modelo estrela + medidas DAX.  
   - Incremental Refresh configurado no Service.  

📌 **Notas:**  
- Dados atualizados em janelas de 24h.  
- Dataset publicado com agendamento automático.  
- Logs e commits versionados para rastreabilidade.  

---

## 3. Estrutura de Dados  

### 3.1. Tabela Fato — `Fato_WorkItems`

| Campo               | Descrição |
|----------------------|-----------|
| Chave do Item        | Identificador único no Jira |
| Tipo de Item         | História, Tarefa ou Falha |
| Situação             | Status atual |
| Sigla                | Identificação do time/projeto |
| Criado               | Data de criação |
| Alterado em          | Última atualização no Jira |
| Data de Conclusão    | Quando o item passou para “Concluída” |
| Aging (Dias)         | Dias desde saída de backlog |
| Duração (dias)       | Tempo entre criação e conclusão |
| Etapa_Num            | Ordem numérica do status atual |

---

### 3.2. Dimensões  

| Dimensão | Campos Principais | Descrição |
|-----------|-------------------|-----------|
| **Dim_Calendário** | Data, Mês, Ano, Trimestre | Suporte a análises temporais |
| **Dim_Situação** | Situação, Ordem_Status | Mapeamento dos status Jira |
| **Dim_TipoDeItem** | Tipo de Item | Classificação (História/Tarefa/Falha) |
| **Dim_Responsável** | Responsável | Dono atual do item |
| **Dim_Solicitante** | Solicitante | Criador do item |
| **Dim_Prioridade** | Prioridade | Nível de prioridade (Baixa a Crítica) |
| **Dim_Times** | Tribo, Squad, Sigla, Aliança | Estrutura organizacional |
| **Dim_Status_Changelog** | Categoria, De, Para | Histórico de transições |
| **Dim_Aging_WIP** | DataSaidaBacklog, AgingDias, OrdemNumérica | Apoio para dispersão de aging |
| **Dim_Itens_Concluídos** | DataConclusão, TipoDeItem | Análises de throughput |

---

## 4. Automação n8n → Bitbucket *(em construção)*  

> *Esta seção será preenchida com os detalhes técnicos da automação implementada via n8n e Bitbucket.*

### 4.1. Objetivo da Automação  
_(Espaço reservado para descrição do propósito da automação — coleta, consolidação e envio incremental de dados.)_

### 4.2. Estrutura do Workflow n8n  
_(Espaço reservado para descrever os nós, triggers e integrações utilizados.)_

### 4.3. Lógica de Incremental Refresh e Watermark  
_(Espaço reservado para explicar como o n8n busca atualizações recentes e faz merge no dataset.)_

### 4.4. Integração com GitBucket  
_(Espaço reservado para o fluxo de commit, versionamento e atualização de CSV curado.)_

### 4.5. Logs e Alertas  
_(Espaço reservado para detalhar mecanismos de monitoramento e notificação.)_

---

## 5. Modelo Estrela (ERD Simplificado)

| Chave Fato              | Dimensão Associada       |
|--------------------------|--------------------------|
| Responsável              | Dim_Responsável          |
| Solicitante              | Dim_Solicitante          |
| Tipo de Item             | Dim_TipoDeItem           |
| Situação                 | Dim_Situação             |
| Sigla                    | Dim_Times                |
| Criado / Alterado        | Dim_Calendário           |
| Ordem_Num / Status       | Dim_Aging_WIP, Dim_Status_Changelog |

🧩 *Modelo visual conforme anexo da estrutura Power BI (ver figura “Modelo Estrela – Work Items”).*  

---

## 6. Medidas DAX — Blocos Principais  

### 6.1 Contagens  

```dax
Qtd Itens = COUNTROWS(Fato_WorkItems)
```

```
Qtd_Itens_Concluidos = 
VAR ItensConcluidos =
    SUMMARIZE(
        FILTER(
            Fato_WorkItems,
            Fato_WorkItems[Situação] = "Concluída"
        ),
        Fato_WorkItems[Chave do item]
    )
RETURN
COUNTROWS( ItensConcluidos )
```

```
Qtd Itens Em Andamento =
CALCULATE([Qtd Itens],
    NOT(Fato_WorkItems[Situação] IN {"Concluída", "Cancelado", "Backlog"}))
```

### 6.2 Aging e Duração  

```dax
Aging (Dias) =
IF(Fato_WorkItems[Situação] <> "Concluída",
    DATEDIFF(Fato_WorkItems[Criado], TODAY(), DAY),
    BLANK())
```

```
Aging Médio = AVERAGE(Fato_WorkItems[Aging (Dias)])
```

```
Aging Máximo = MAX(Fato_WorkItems[Aging (Dias)])
```

### 6.3 Tempo de Ciclo  

```dax
Tempo de Ciclo (dias) =
DATEDIFF(Fato_WorkItems[Criado], Fato_WorkItems[Data de Conclusão], DAY)
```

### 6.4 Work In Progress (WIP)  

```dax
Qtd WIP =
CALCULATE([Qtd Itens],
    FILTER(Fato_WorkItems,
        NOT(Fato_WorkItems[Situação] IN {"Backlog", "Cancelado", "Concluída"})))
```

### 6.5 Outras medidas

```
Eficiência de Fluxo (P85) = 
VAR P85_Trabalho = [P85 Tempo em Trabalho (RemoveTop15)]
VAR P85_Fila     = [P85 Tempo em Fila (RemoveTop15)]
VAR TotalTempo   = P85_Trabalho + P85_Fila
RETURN
IF(
    NOT ISBLANK(TotalTempo) && TotalTempo > 0,
    DIVIDE(P85_Trabalho, TotalTempo),
    BLANK()
)
```

```
Lead Time (P85) = 
PERCENTILEX.INC(
    FILTER(
        Fato_WorkItems,
        Fato_WorkItems[Situação] = "Concluída"
            && NOT ISBLANK(Fato_WorkItems[LeadTimeDias])
    ),
    Fato_WorkItems[LeadTimeDias],
    0.85
)
```

```
Quantidade_Falha_NaoConcluida = 
CALCULATE(
    COUNTROWS(Fato_WorkItems),
    FILTER(
        Fato_WorkItems,
        Fato_WorkItems[Tipo de Item] = "Falha"
        && NOT ( Fato_WorkItems[Situação] IN { "Concluída", "Closed", "Cancelado" } )
    )
)
```

```
Throughput = 
CALCULATE (
    COUNTROWS ( Dim_Itens_Concluidos ),
    USERELATIONSHIP ( Dim_Tribo[Sigla], Dim_Itens_Concluidos[Sigla] )
)

```

```
Motivo de Bloqueio = 
COUNTROWS(
    SUMMARIZE(
        FILTER(
            'Fato_WorkItems',
            NOT ISBLANK('Fato_WorkItems'[Motivo de Bloqueio])
        ),
        'Fato_WorkItems'[Motivo de Bloqueio],
        'Fato_WorkItems'[Chave do item]
    )
)
```

```
P85 Tempo em Fila (RemoveTop15) = 
VAR TabelaFila =
    FILTER(
        ADDCOLUMNS(
            ALL(Fato_WorkItems[Chave do item]),
            "TempoFila", [Tempo em Fila]
        ),
        NOT(ISBLANK([TempoFila]))
    )
VAR N = COUNTROWS(TabelaFila)
VAR Remove = CEILING(N * 0.15, 1)
VAR Keep = N - Remove
VAR TabelaRank =
    ADDCOLUMNS(
        TabelaFila,
        "RankAsc", RANKX(TabelaFila, [TempoFila], , ASC, SKIP)
    )
VAR Resultado =
    CALCULATE(
        MAXX(TabelaRank, [TempoFila]),
        FILTER(TabelaRank, [RankAsc] = Keep)
    )
RETURN
IF(N > 0, Resultado, BLANK())

```

```
P85 Tempo em Trabalho (RemoveTop15) = 
VAR TabelaTrabalho =
    FILTER(
        ADDCOLUMNS(
            ALL(Fato_WorkItems[Chave do item]),
            "TempoTrabalho", [Tempo em Trabalho]
        ),
        NOT(ISBLANK([TempoTrabalho]))
    )
VAR N = COUNTROWS(TabelaTrabalho)
VAR Remove = CEILING(N * 0.15, 1)
VAR Keep = N - Remove
VAR TabelaRank =
    ADDCOLUMNS(
        TabelaTrabalho,
        "RankAsc", RANKX(TabelaTrabalho, [TempoTrabalho], , ASC, SKIP) 
    )
VAR Resultado =
    CALCULATE(
        MAXX(TabelaRank, [TempoTrabalho]),
        FILTER(TabelaRank, [RankAsc] = Keep)
    )
RETURN
IF(N > 0, Resultado, BLANK())

```

---

## 7. Incremental Refresh — Power BI  

- Parâmetros: `RangeStart` e `RangeEnd`.  
- Histórico: 5 anos.  
- Incremental: últimos 5 dias.  
- Dataset publicado no workspace **Agilidade e Eficiência**.  
- Atualizações agendadas às **07h00, 11h00 e 15h00**.  

---

## 8. Governança e Versionamento  

- Arquivos no repositório GitBucket com versionamento automático.  
- Nomenclatura: `[Projeto]_WorkItems_[ENV]_vX.Y.pbix`.  
- Estrutura de diretórios:  
  - `/dev` → desenvolvimento  
  - `/prod` → produção  
  - `/backup` → snapshots críticos  
- Fluxo de publicação: **DEV → validação → PROD → publicação Service**.  

---

## 9. Próximos Passos  

✅ Estrutura de modelo validada.  
✅ Relações e medidas principais publicadas.  
✅ Refresh incremental ativo no Service.  

**Pendentes / próximos incrementos:**  
- 🔄 Detalhar automação n8n + Bitbucket.  
- 📊 Incluir novas métricas de aging médio por squad e WIP trend.  
- ⚙️ Automatizar alerta de falhas no refresh via webhook.  

---

*Fim do Documento.*
