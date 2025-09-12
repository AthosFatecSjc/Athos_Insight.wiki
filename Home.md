# 📖 Wiki - Fluxo DevOps

## 🔎 Visão Geral

Este repositório segue um fluxo inspirado no conceito de que **Desenvolvimento != DevOps**.
O objetivo é garantir qualidade, rastreabilidade e automação desde o backlog até o monitoramento em produção.

Fluxo geral:

1. Problema → Proposta de Solução
2. Product Backlog → Sprint Backlog → Controle de Versão
3. Integração Contínua (CI) → Testes → QA → Deploy Automático
4. Monitoramento + Documentação

---

## 📝 Backlog e Desenvolvimento

### 📂 Product Backlog

* Organização em **Tasks**, **Stories** e **Epics**.
* Critérios de aceite (**DOR – Definition of Ready**).

### 🚀 Sprint Backlog

* Planejamento por sprint.
* Exemplo de itens: Task 1, Task 2, Task 3.

### 🔀 Controle de Versão

* Padrão de branches:

  * `feature/*`
  * `bugfix/*`
  * `release/*`
* Padrão de commits.
* Pull Requests e code review.

---

## ⚙️ Integração Contínua (CI/CD)

### 🔧 CI

* Ferramenta: **GitHub Actions** (ou outra definida).
* Pipelines básicos: build, lint, testes.

### 📦 Deploy Automático

* Ambientes: Homologação / Produção.
* Estratégia: Blue/Green, Rolling Update, etc.

### 🧪 Testes

* Tipos de testes: Unitário, Integração, Aceitação.
* Ferramentas: Jest, JUnit, Postman, etc.

### ✅ QA

* Processo de validação antes do deploy.
* Critérios de aprovação de release.

---

## 🛠️ Operações e Suporte

### 🗄️ Banco de Dados (BD)

> *(Seção placeholder – sem responsável no momento)*

* Versionamento de scripts SQL.
* Backup & Restore.
* Migrações: Flyway, Liquibase.

### 📊 Monitoramento

* Métricas: CPU, memória, erros, logs.
* Ferramentas: Prometheus, Grafana, New Relic.

---

## 📚 Documentação

### 📄 Docs

> *(Seção placeholder – sem responsável no momento)*

* Padrão de documentação do projeto.
* Uso do **Swagger/OpenAPI** para APIs.
* Atualizações nesta Wiki.


