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

### 🔀 [Controle de Versão](https://github.com/AthosFatecSjc/Athos/wiki/%F0%9F%94%80-Controle-de-Vers%C3%A3o)

---

## ⚙️ Integração Contínua (CI/CD)

### CI/CD Pipeline - Validação de Commits e Pull Requests

Este repositório utiliza dois pipelines principais de CI (Continuous Integration) configurados no GitHub Actions:  
um para validação de commits em branches de tarefa e outro para validação de Pull Requests direcionados para os ramos principais de desenvolvimento e release.

---

### Estrutura de Branches

O fluxo de versionamento segue a seguinte convenção:

- **ATHOS-\***: branch de tarefa individual. Cada desenvolvedor cria uma branch para sua task.
- **develop**: branch principal de integração. As tarefas aprovadas são integradas aqui.
- **release**: branch de preparação para versão. Código consolidado e pronto para ir à produção.

---

### 1. Commit Validation

**Arquivo:** `.github/workflows/commit-validation.yml`  
**Gatilho:**  
Executa automaticamente ao realizar push em qualquer branch que siga o padrão `ATHOS-*`.

#### Objetivo
Garantir que cada commit submetido em uma branch de tarefa esteja funcional e não quebre a base de código.  
Esse pipeline realiza validações rápidas, permitindo que o desenvolvedor tenha feedback imediato.

#### Etapas do Pipeline

1. **Configuração do ambiente**
   - Utiliza o sistema operacional `ubuntu-latest`.
   - Configura as versões Python `3.12` e `3.13` para garantir compatibilidade.

2. **Instalação de dependências**
   - Atualiza o `pip` e instala todos os pacotes definidos no `requirements.txt`.

3. **Verificação de sintaxe**
   - Compila todos os arquivos `.py` para garantir ausência de erros de sintaxe.

4. **Análise estática com Pylint (Django)**
   - Executa o `pylint` com suporte ao Django para verificar a qualidade e padronização do código.

5. **Aplicação de migrações**
   - Executa `python manage.py migrate` utilizando um banco SQLite em memória, simulando o ambiente de execução.

6. **Execução de testes unitários**
   - Roda `python manage.py test` para garantir que os testes não falhem após o commit.

#### Resultado Esperado
Ao final da execução, o pipeline garante que o commit:
- está com a sintaxe válida;
- segue os padrões de lint definidos;
- aplica migrações corretamente;
- passa em todos os testes unitários.

---

### 2. PR Validation

**Arquivo:** `.github/workflows/pr-validation.yml`  
**Gatilho:**  
Executa automaticamente ao abrir ou atualizar um Pull Request direcionado para as branches:
- `develop`
- `release`

#### Objetivo
Executar uma análise completa antes que o código seja mesclado.  
Este pipeline atua como uma barreira de qualidade, garantindo que apenas código revisado e seguro seja integrado.

#### Etapas do Pipeline

1. **Configuração do ambiente**
   - Utiliza `ubuntu-latest` com as versões Python `3.12` e `3.13`.

2. **Instalação de dependências**
   - Atualiza o `pip` e instala pacotes do `requirements.txt`.

3. **Análise estática com Pylint**
   - Executa o `pylint` com suporte ao Django, validando o padrão e a qualidade do código.

4. **Verificação de segurança com Bandit**
   - Analisa o código em busca de vulnerabilidades comuns de segurança.
   - Gera um relatório `bandit-report.json` com o resultado da análise.

5. **Execução de testes e cobertura**
   - Executa os testes unitários com `coverage` para medir a cobertura de código.
   - Gera o relatório `coverage.xml` com os resultados.

6. **Upload de artefatos**
   - Envia os relatórios de cobertura (`coverage.xml`) e segurança (`bandit-report.json`) como artefatos do GitHub Actions.

#### Variáveis de Ambiente
O pipeline utiliza variáveis seguras configuradas nos *secrets* do repositório, como:
- `SECRET_KEY`
- `JIRA_BASE_URL`
- `JIRA_USER`
- `JIRA_TOKEN`

Essas variáveis garantem a execução segura dos testes e integrações externas.

#### Resultado Esperado
Ao final da execução, o pipeline:
- valida a qualidade e segurança do código;
- executa todos os testes com cobertura;
- disponibiliza relatórios detalhados como artefatos da execução;
- impede o merge caso alguma validação falhe.

---

### Fluxo Resumido

| Etapa | Gatilho | Objetivo | Ferramentas Principais | Resultado |
|-------|----------|-----------|------------------------|------------|
| **Commit Validation** | push em `ATHOS-*` | Verificação rápida de commits | Pylint, Django Test, SQLite | Feedback imediato para o dev |
| **PR Validation** | PR para `develop` ou `release` | Validação completa antes do merge | Pylint, Bandit, Coverage | Garantia de qualidade e segurança |

---

### Conclusão

A combinação dos dois pipelines garante:
- Commits sempre testados antes de integração;
- Código validado em múltiplas versões do Python;
- Padronização e segurança contínua do projeto;
- Facilidade para rastrear e corrigir falhas ainda na fase de desenvolvimento.

### 📦 Deploy Automático

* Ambientes: Homologação / Produção.
* Estratégia: Blue/Green, Rolling Update, etc.

### 🧪 Testes

* Tipos de testes: Unitário, Integração, Aceitação.
* Ferramentas: Jest, JUnit, Postman, etc.
___
### ✅ QA

O QA (Quality Assurance), ou Garantia de Qualidade, dentro de um processo DevOps, deixa de ser uma etapa isolada ao final do desenvolvimento e passa a assumir um papel contínuo, colaborativo e integrado a todo o ciclo de vida do software. Essa mudança representa uma transformação cultural e metodológica essencial, em que a qualidade deixa de ser responsabilidade apenas do time de testes e passa a ser um compromisso compartilhado por toda a equipe.
A qualidade deve estar presente do início ao fim do processo, refletindo no código, nas cerimônias, na colaboração entre os times e na responsabilidade individual de cada integrante.

Como avaliamos nossa evolução na qualidade?
Através de métricas que mostram potencial risco e nossa evolução para atingir a qualidade em todos os aspectos.

Ferramentas para Métricas

* Jira
* Github Actions
* SonarQube

Quais métricas usamos?

## Média por Sprint

| Sprint     | Número de Histórias| Aguardando Review | Em Andamento |
|------------|------------------:|------------------:|-------------:|
| Sprint 1   | 3                 | 13 horas          | 13 dias      |
| Sprint 2   | 6                 | 9 horas           | 12 dias      |
| Sprint 3   | 7                 | 8 horas           | 7 dias       |


## Média por Tarefa - Todas as Sprints

| Número de Tarefas| A Fazer | Aguardando Merge| Aguardando Review| Em Andamento |
|------------------|---------|-----------------|------------------|--------------|
| 94               | 11 dias | 11 horas        | 2 dias           | 3 dias       |



## SonarQube

| Sprint     | Cobertura de Teste | Issues | Duplicação |
|------------|--------------------:|-------:|-----------:|
| Sprint 1   | 2%                  | 63     | 0.33%      |
| Sprint 2   | 40%                 | 31     | 0.3%       |
| Sprint 3   | 83.52%              | 1      | 0.23%      |



## Média de Participação da Equipe em Reuniões

| Sprint     |% Participação     |
|------------|------------------:|
| Sprint 1   | 95                | 
| Sprint 2   | 70                | 
| Sprint 3   | 75                | 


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


