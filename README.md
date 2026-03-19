# 📊 Dashboards de Governança e Agilidade — KPI Framework

![n8n](https://img.shields.io/badge/n8n-FF6C37?style=for-the-badge&logo=n8n&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![JIRA](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![CSV](https://img.shields.io/badge/Data-CSV-blue?style=for-the-badge)

## 🚀 Visão Geral e Valor de Negócio

Este repositório contém a infraestrutura e documentação de um pipeline de dados robusto, desenvolvido para automatizar a extração, processamento e visualização de indicadores de Agilidade e Governança Operacional.

O objetivo central é fornecer transparência e eficiência sistêmica, permitindo a identificação de gargalos operacionais e a otimização do fluxo de entrega de valor em ecossistemas de tecnologia de alta complexidade.

### 💡 Impactos Gerados
*   **Eficiência Operacional:** Automação total da coleta de dados via APIs, eliminando processos manuais de consolidação e mitigando riscos de inconsistência.
*   **Decisões Baseadas em Dados (Data-Driven):** Monitoramento contínuo de métricas de fluxo (*Lead Time*, *Cycle Time*, *Flow Efficiency*) para suporte à tomada de decisão estratégica.
*   **Transparência e Governança:** Visibilidade unificada do WIP (*Work In Progress*) e dos processos de gestão de mudanças (RDM) e problemas.

---

## 🛠️ Arquitetura Técnica

O fluxo de dados foi estruturado seguindo princípios de escalabilidade e versionamento:

```mermaid
graph LR
    A[Data Source API] -->|Extração de Work Items| B(n8n Orchestrator)
    B -->|Tratamento & Curadoria| C[Git Storage - CSV]
    C -->|Carregamento Incremental| D(Power BI Engine)
    D -->|Dashboards Estratégicos| E[Stakeholders]
```

1.  **Orquestração (n8n):** Workflows automatizados responsáveis pelo ciclo de vida do dado (*Full Load* e *Incremental* via lógica de *watermark*).
2.  **Armazenamento (Git/CSV):** Camada de dados versionada que garante rastreabilidade total das transformações e histórico de snapshots.
3.  **Visualização (Power BI):** Modelagem Estrela (*Star Schema*) com cálculos avançados em DAX para análise de performance de entrega (P85).

---

## 📂 Estrutura do Repositório

*   [`/docs`](/docs): Documentação técnica de arquitetura, padrões de governança e guias de implementação.
*   [`/power-bi`](/power-bi): [PLACEHOLDER] Arquivos `.pbix` dos painéis de Agilidade e Governança.
*   [`/curated`](/curated): Exemplos de datasets processados (anonimizados) para validação do pipeline.

---

## 📈 Métricas Estratégicas

*   **Aging Analysis:** Monitoramento da idade dos itens em aberto para prevenção de estagnação.
*   **Flow Predictability:** Previsão de entrega baseada no percentil 85 (P85) do Lead Time.
*   **Efficiency Ratio:** Proporção entre tempo ativo de trabalho e tempo de espera no fluxo.
*   **WIP Monitoring:** Controle da carga de trabalho para evitar sobrecarga e maximizar o *Throughput*.

---

## 📄 Documentações Detalhadas

1.  [Documentação Técnica de Dashboards](/docs/documentation-issues-rdm.md)
2.  [Modelo de Dados - Work Items](/docs/documentation-workitem.md)
3.  [Gestão de Versionamento & Commits](/docs/branch-management.md)
4.  [Guia de Estilo (Dashboard Styling)](/docs/dashboard-style-guide.md)

---

## 👤 Especialista Responsável

**Ricardo Silva** — *Automation Engineer | Especialista em Automação de Processos e IA*

---
> *Este projeto integra uma solução de ponta a ponta que conecta gestão estratégica, engenharia de dados e cultura de agilidade.*
