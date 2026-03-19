# Changelog - Dashboard Power BI (Problemas & RDMs)

> Versão: 1.4.0 
> Autor: Agilidade e Eficiência  


--
## [1.4.0] - 2025-09-23

### Atualizado - Problemas
- Alterado o método de atualização, agora a atualização incremental foi desativada, devido ao alto numero de requisições feitas pelo Power BI. Script atualizado para ter apenas uma fonte de dados que será atualizado pelo N8N.


## [1.4.0] - 2025-09-23

### Adicionado - RDMs
- Nova coluna na tabela fato, como link + condicional `Chave do Item`.

### Alterado - RDMs
- alterado cor do titulo do gráfico de rosca para o cinza escuro
- alterado a fonte e o tamanho do título do gráfico de rosca
- alterado template do gráfico de rosca com o de barras que mostra a distribuição por aliança
- adicionado valor total de RDMs dentro do gráfico de rosca


- Atualização da Tabela de Detalhes, inclusão de coluna `Link`.
- Link - possiblita acessar a issue específica no Jira, apenas com 1 clique.


### Adicionado - Problemas
- Nova coluna na tabela fato, como link + condicional `Chave do Item`.

### Alterado - Problemas
- Atualização da Tabela de Detalhes, inclusão de colunas `Aliança` e `Link`.
- Link - possiblita acessar a issue específica no Jira, apenas com 1 clique.

## [1.3.0] - 2025-09-15

### Alterado (Problemas)
- Alterei a atualização incremental para apenas 1 dia, pois com mais de 2 dias, estava gerando mais arquivos de bakcup no bucket
- Gerei uma nova versão para validação de processo de versionamento também.


## [1.2.0] - 2025-09-15

### Adicionado
- Nova medida DAX: `Tempo Médio Resolução (dias)`
- Incremental Refresh ajustado para 3 execuções diárias (07h, 11h, 15h)
- Documentação técnica atualizada (v1.1)

### Alterado
- Ajustado script M para uso de parâmetro `RangeStart`/`RangeEnd` dinâmicos
- Melhoria na performance da tabela fato (menos colunas derivadas no Power BI, mais tratamento no n8n)
- Alterei a tabela fato, pois migramos para um workspace Premium do Power BI, mantive a versão pois não houve uma alteração grande.

### Corrigido
- Bug no filtro de status que duplicava registros em alguns cenários
- Problema de encoding UTF-8 em CSV exportado do n8n
- Data Atualizado não estava respeitando fuso horário UTC no incremental


### Adicionado
- Implementado fluxo incremental no n8n com watermark
- Backup diário no GitBucket (/raw e /curated)

---

## [1.1.0] - 2025-08-01

### Adicionado
- Estrutura de dimensões (Dim_Responsavel, Dim_Status, Dim_Categoria)
- Primeira versão validada do Full Load histórico

---

## [1.0.0] - 2025-07-15

### Criado
- Pipeline inicial Jira → n8n → GitBucket → Power BI
- Tabela fato: Fato_Problemas
- Primeiras medidas DAX básicas (Qtd Abertos, Qtd Fechados)
