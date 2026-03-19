# Guia Rápido de Padronização

**Data:** 08/08/2025  

---

## 1. Propósito
Este guia estabelece convenções de nomenclatura para arquivos e pastas, visando aumentar a clareza, consistência, compatibilidade e eficiência na organização digital, especialmente em projetos de desenvolvimento.

---

## 2. Convenções de Nomenclatura

### 2.1. Para Pastas e Arquivos Gerais (Não-Código)
- **Convenção:** `kebab-case`  
- **Formato:** Tudo em minúsculas, palavras separadas por hífens (`-`).  
- **Motivo:** Compatibilidade universal (todos os SOs), evita problemas com espaços, amigável para web/URLs e legível.  

**Exemplos:**
- **Pastas:** `documentos-pessoais`, `relatorios-2024`, `imagens-app`  
- **Arquivos:** `contrato-cliente-x-2024.pdf`, `ata-reuniao-2024-05-08.docx`  

---

### 2.2. Para Pastas e Arquivos de Código-Fonte (Programação)

A escolha depende da convenção da linguagem/framework, mas a consistência interna é crucial.

#### Pastas de Projeto (nível superior, ex: `src/`)
- **Convenção:** `kebab-case`  
- **Exemplos:** `meu-app/src`, `meu-app/docs`, `meu-app/config`  

#### Pastas de Componentes/Telas (Frontend - JS/TS)
- **Convenção:** `PascalCase`  
- **Exemplos:** `src/components/Button`, `src/pages/HomePage`  

#### Pastas de Utilitários/Serviços (Frontend - JS/TS)
- **Convenção:** `kebab-case`  
- **Exemplos:** `src/utils/date-helpers`, `src/services/user-api`  

#### Arquivos de Código (JS/TS)
- **Componentes/Classes/Tipos:** `PascalCase`  
  - Ex.: `Button.jsx`, `HomePage.tsx`, `AuthService.ts`  
- **Módulos Utilitários/Funções:** `kebab-case`  
  - Ex.: `date-utils.js`, `user-api.ts`  
- **Índice de Módulos:** `index.js` ou `index.ts`  

#### Arquivos de Código (Python)
- **Convenção:** `snake_case` (PEP 8)  
- **Exemplos:** `user_manager.py`, `database_utils.py`  

#### Constantes (em Código)
- **Convenção:** `SCREAMING_SNAKE_CASE`  
- **Exemplos:** `API_BASE_URL`, `MAX_RETRIES`  

---

## 3. Benefícios da Padronização
- **Clareza e Legibilidade:** Facilita a compreensão imediata do conteúdo.  
- **Redução de Erros:** Minimiza problemas de compatibilidade e referências quebradas.  
- **Colaboração Eficaz:** Simplifica o trabalho em equipe e o *onboarding*.  
- **Automação Simplificada:** Permite scripts e ferramentas mais robustos.  

---

## 4. Ações Recomendadas
1. **Adote e Pratique:** Aplique as convenções consistentemente em novos arquivos e pastas.  
2. **Documente:** Mantenha um registro das convenções (ex: no `README.md` do projeto).  
3. **Automatize:** Utilize linters e formatadores de código para impor o padrão automaticamente.  

### [**> Retornar à Página Inicial.**](/README.md)
