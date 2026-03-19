# Changelog - Dashboard Power BI (Work Items)

> Versão: 1.0 

> Autor: Agilidade e Eficiência  


## [1.0] - 2025-09-19

### Criado
- Criado estrutura do reposiório: pastas dev, prod e backup; Changelog iniciado
- Inclusão da extração dos Work Itens
- Criação de arquivo DEV para criação dos primeiros visuais e testes de medidas.
- Estruturado a fonte de dados via bitbucket para facilitar a futura automatização de atualizações.
- Cards quantiativos e de status de Backlog, já validados com os dados do Jira
- Gráficos de Lead Time, Throughput, Aging.
- Página de Detalhes, contendo a tabela com informações relevantes, e coluna de link para acesso ao Jira.
- Criação de medidas específicas para cálculos como de Lead Time, Aging, Percentis e etc.
- Atualização Sidebar para acesso aos outros dashboards como RDM & Problemas.

---



## [1.1] - 2025-09-19

### Criado
- Automação do dashboard com N8N
- Criação de pasta de backup no Bitbucket para versionamento

### Atualizado
- Visual: Gráfico de Dispersão - Aging
- Adicionado título no topo do dashboard
- Power Query - tabela fato para aceitar atualização incremental, com criação de `Range Start` e `Range End` para parametrizar as atualizações.


---

## [1.2] - 2025-09-19


### Atualizado
- **Atualização Importante:** Devido ao alto numero de requisições do Power BI, para atualização incremental, foi decidido mudar a estrutura do fluxo, desativando a atualização incremental. Script M da tabela fato também sofreu alterações para só considerar a fonte de dado do bitbucket, que sera atualizado pelo N8N automaticamente.