# Documentação do Dashboard de Problemas e RDMs

---

## 1. O que esse dashboard responde 🎯

- Quantos problemas temos abertos? (KPI “Total de Problemas Abertos”).
- Quanto tempo estão levando para serem resolvidos? (maior tempo em aberto e tempo médio de resolução).
- Estamos melhorando ou piorando ao longo dos meses? (linha “Em Aberto x Fechado”).
- Onde estão os gargalos? (barras por prioridade/status + evolução histórica por ano).

---

## 2. Principais Vantagens 🚀

- **Clareza imediata**: em segundos, diretoria enxerga volume, tendência e criticidade dos problemas.
- **Comparação aberta x fechado**: visibilidade da eficiência de resolução ao longo do tempo.
- **Priorização inteligente**: separa os problemas por criticidade (alta, média, baixa, paralisação).
- **Histórico consolidado**: evolução desde 2021.
- **Navegação por áreas (menu superior)**: filtros de Arquitetura, Dados, Governança, Infra, Lojas, Pefisa, Segurança e Varejo.

---

## 3. Impacto para Gestão 📈

- **Decisão baseada em dados**: foco imediato em prioridades altas/paralisações.
- **Gestão de performance**: acompanhamento da taxa de fechamento e redução do tempo em aberto.
- **Eficiência operacional**: identificação de gargalos antes de impactos críticos.

---

## 4. Estrutura do Dashboard

### Dashboard Problemas
- KPIs: Total de Problemas Abertos, Maior Tempo em Aberto.
- Gráficos: evolução aberta x fechados, problemas por prioridade e status, evolução histórica (ano/mês).
- Indicadores adicionais: tempo médio de resolução (dias), taxa de fechamento mês a mês (%).
- Filtros: data, prioridade (bookmarks ocultos), aliança (menu superior).

📌 ![Dashboard Problemas](/docs/assets/imgs/dash-problema.png)

---

### Dashboard RDMs
- KPIs: Total RDMs, Em execução, Refinamento para execução, Em revisão pós-implantação.
- Gráficos: distribuição por prioridade e situação, evolução aberta x fechados.
- Tabela de apoio: lista de RDMs em execução com ID, chave, resumo e status.
- Filtros: por situação e status de resolução.

📌 **Espaço reservado para imagem do Dashboard RDMs**

---


## 5. Estrutura de Dados

### Tabelas de Fato e Dimensão
- **Fato_Problema**: registros de problemas.
  - Atributos: ID, Data Criado, Data Atualizado, Situação, Prioridade, Tempo Aberto (dias).
- **Dim_Calendário**: base temporal para cálculos (YTD, MTD, YoY).
- **Demais Dimensões**: Prioridade, Responsável, Solicitante, Situação, Aliança.

### Relacionamentos
- Datas de criação e atualização ligadas à Dim_Calendário.
- Chaves de ligação entre Fato_Problema e dimensões de negócio (responsável, solicitante, prioridade, etc.).

📌 ![Modelo de Dados](/docs/assets/imgs/modelo-estrela.png)

---

## 7. Links Úteis
- [Documentação Técnica Power BI](https://github.com/ricardofsilva7/kpi_pnb/blob/main/docs/documentation-issues-rdm.md)
- [Documentação Fluxo de atualização dos dados (n8n → GitBucket → Power BI)]()

