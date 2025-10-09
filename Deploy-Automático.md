* **Dev (desenvolvimento)** → rodando localmente com `docker-compose`
* **Produção** → atualizado pelo pipeline somente quando você criar uma **release/tag** no GitHub.

---

### Implementação de Pipeline de CI/CD para Aplicação Django com PostgreSQL

---

### 1. Visão Geral

Este documento detalha a implementação do pipeline de **Integração Contínua (CI)** e **Deploy Contínuo (CD)** para a aplicação **Django**.
O objetivo é automatizar o processo de build, teste e deploy, garantindo entregas mais rápidas, seguras e com menos intervenção manual.

O pipeline foi configurado para suportar **dois ambientes**:

* **Desenvolvimento (Dev):** executado localmente via `docker-compose`.
* **Produção (Prod):** atualizado automaticamente apenas quando uma *release/tag* é criada no GitHub.

---

### 2. Ferramentas e Tecnologias

A automação foi construída utilizando as seguintes ferramentas:

* **Sistema de Controle de Versão**

  * **Ferramenta:** Git + GitHub
  * **Função:** Armazena o código-fonte da aplicação e dispara o pipeline de CI/CD.

* **Ferramenta de Automação de Pipeline (CI/CD)**

  * **Ferramenta:** GitHub Actions
  * **Função:** Orquestra todas as etapas do processo, desde build até deploy.

* **Ambiente de Execução**

  * **Ambiente:** Docker (containers para Django e PostgreSQL).
  * **Detalhes:**

    * Aplicação rodando em **Python 3.11+**
    * Banco de dados **PostgreSQL 13+**

* **Tecnologias de Empacotamento**

  * **Tecnologia:** Docker + Docker Compose
  * **Função:** Criação de imagens e orquestração de containers.

---

### 3. Fluxo de Trabalho do Pipeline (CI/CD)

O pipeline segue duas etapas principais:

#### 🔹 Etapa 1 – Integração Contínua (CI)

Disparada a cada **push na branch `realease`**:

1. **Build**

   * Instala dependências do projeto (`pip install -r requirements.txt`).
   * Resultado: ambiente preparado para execução.

2. **Testes Automatizados**

   * Executa testes unitários do Django (`python manage.py test`).
   * Resultado: validação de que o código é funcional.

---

#### 🔹 Etapa 2 – Deploy Contínuo (CD)

Disparada **somente quando for criada uma release/tag no GitHub**:

1. **Empacotamento (Docker)**

   * Cria imagem Docker da aplicação (`docker build -t app-django:latest .`).

2. **Deploy**

   * Atualiza produção usando `docker-compose`:

     ```bash
     docker-compose down
     docker-compose up -d --build
     ```
   * Resultado: versão em produção atualizada.

---

### 4. Configuração Técnica

#### Arquivo de Configuração do Pipeline (`.github/workflows/ci-cd.yml`)

```yaml
name: CI/CD Django

on:
  push:
    branches:
      - main
  release:
    types: [published]   # CD só dispara em releases/tags

jobs:
  ci:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: app_db
        ports:
          - 5432:5432
        options: >-
          --health-cmd="pg_isready -U postgres"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: "3.10"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run migrations
        run: python manage.py migrate

      - name: Run tests
        run: python manage.py test

  cd:
    runs-on: ubuntu-latest
    needs: ci
    if: github.event_name == 'release'   # Deploy só roda em release
    steps:
      - name: Deploy to Production
        run: |
          ssh user@server "
            cd /var/www/app &&
            git pull origin main &&
            docker-compose down &&
            docker-compose up -d --build
          "
```

---

# 🔍 Plano de Testes para RNFs no Deploy Automático

### ✅ **RNF01 – Escalabilidade e Performance**

* **O que medir:** tempo de resposta, throughput (req/s), consumo de CPU/memória sob carga.

* **Ferramentas:**
  * [[k6](https://k6.io/)](https://k6.io/) (leve, fácil de integrar em CI/CD).
  * Locust (Python, mais flexível).

* **Automação no pipeline:**
  * Criar um job `performance-test` que roda `k6 run script.js` simulando cargas progressivas (15, 2000, 10000 usuários).
  * Definir thresholds no script (`http_req_duration < 2000` para garantir tempo de resposta < 2s).
  * Se os thresholds falharem, o deploy é bloqueado.

---

### ✅ **RNF02 – Disponibilidade (99%)**

* **O que medir:** uptime do serviço.

* **Como automatizar:**
  * No CI/CD você não mede 99% (isso é SLO/SLA), mas pode garantir que:
    * Health check (`/health`) esteja respondendo após o deploy.
    * Teste de smoke automático após cada deploy validando que API e banco estão acessíveis.

* **Ferramentas:**
  * `pytest` com requests para healthcheck.


---

### ✅ **RNF03 – Flexibilidade para novos endpoints**

* **O que validar:** arquitetura desacoplada, modular, facilidade de expansão.

* **Como automatizar:**
  * Análise estática de código (SonarQube, pylint, flake8).
  * Validar cobertura de testes (pytest + coverage).
  * Se houver novos endpoints no Django, garantir que testes unitários de API sejam obrigatórios.

* **Automação no pipeline:**
  * Job de `lint + static analysis`.
  * Job de `unit tests + coverage > 80%`.

---

### ✅ **RNF04 – Usabilidade e Responsividade**

* **O que validar:** UI responsiva, intuitiva.

* **Automatização parcial:**
  * Testes automatizados com [[Playwright](https://playwright.dev/)](https://playwright.dev/) ou [[Cypress](https://www.cypress.io/)](https://www.cypress.io/) em diferentes viewports (desktop, tablet, mobile).
  * Validar se elementos principais aparecem e não quebram layout.

* **Automação no pipeline:**
  * Job `ui-tests` que roda Cypress/Playwright em headless mode.
  * Pode usar [[Percy](https://percy.io/)](https://percy.io/) ou [[Applitools](https://applitools.com/)](https://applitools.com/) para teste visual automatizado.

---

### ✅ **RNF05 – Segurança e Autenticação**

* **O que validar:** token JWT, criptografia de dados sensíveis.

* **Automatização no pipeline:**
  * Teste automatizado de login → verificar se retorna token válido.
  * Rodar scanner de vulnerabilidades:
    * [[Bandit](https://bandit.readthedocs.io/en/latest/)](https://bandit.readthedocs.io/en/latest/) (segurança em Python).
    * [[OWASP ZAP CLI](https://www.zaproxy.org/docs/desktop/addons/automation-framework/)](https://www.zaproxy.org/docs/desktop/addons/automation-framework/) (testes básicos de segurança).
  * Garantir que variáveis sensíveis estão em `.env` (checagem de secrets hardcoded com [[truffleHog](https://github.com/trufflesecurity/trufflehog)](https://github.com/trufflesecurity/trufflehog)).

---

# 📊 Plano de Testes Escalonados – Aplicação Django/Gunicorn

Este documento consolida os testes realizados e os próximos planejados, mostrando CPU, workers, latência e observações.  

---

## ⚙️ Testes Realizados e Planejados (versão otimizada)

| Teste | Usuários / Ramp-up          | CPUs / Workers        | CPU App (%)  | Latência Média (ms) | Objetivo / Observações |
| ------ | ---------------------------- | ---------------------- | ------------- | --------------------- | ------------------------ |
| 🟢 **T1** | 15 usuários, ramp-up 10s     | 1 CPU / 1 worker       | 70–75%        | ~600                 | **Baseline inicial.** Mede capacidade mínima com 1 worker. |
| 🟡 **T2** | 30 usuários, ramp-up 20s     | 1 CPU / 3 workers      | 70–80%        | 600–800              | Avaliar impacto de mais workers no throughput. |
| 🟠 **T3** | 50 usuários, ramp-up 30s     | 2 CPUs / 5 workers     | 70–110%       | ~1s (p95 2.5s)       | **Limite de estabilidade.** Ver se CPU satura antes do DB. |
| 🟠 **T4** | 100 usuários, ramp-up 40s    | 2 CPUs / 7 workers     | 110–150%      | 1.3–1.5s             | Início de saturação — observar filas internas do Gunicorn. |
| 🔴 **T5** | 300–500 usuários, ramp-up 60–90s | 3 CPUs / 11 workers | 150–190%      | 1.8–2.5s             | Testar resistência e estabilidade sob carga sustentada. |
| 🔴 **T6** | 1500–2000 usuários, ramp-up 120s | 4 CPUs / 13–15 workers | 180–200% | 2.5–3s | **Cenário alvo.** Identificar gargalos críticos antes de escalar para 10k usuários. |

---

### 🔎 Interpretação por estágio

| Fase | Foco principal | Expectativa | Decisão técnica |
| ---- | --------------- | ------------ | ---------------- |
| 1️⃣ Inicial (T1–T2) | Saturação com 1 CPU | CPU 70–80%, DB leve | Aumentar workers |
| 2️⃣ Intermediária (T3–T4) | Escalabilidade horizontal | CPU >100%, latência sob controle | Adicionar núcleos e revisar Gunicorn |
| 3️⃣ Alta carga (T5–T6) | Resistência e gargalos | CPU próxima ao limite | Avaliar cache, async e otimização de queries |

---

### 🧠 Conclusões práticas

- **Manter os 6 testes** cobre 100% da curva de crescimento até 2000 usuários.  
- Cada rodada duplica ou triplica usuários e valida ajustes de CPU/workers.  
- **Gunicorn + Python continua sendo o gargalo provável**, então a análise deve focar nele, não no banco.  
- Após T6, se houver plano de **10.000 usuários**, inicia-se o **segundo ciclo** com:
  - Cache distribuído (Redis ou Memcached);  
  - CDN para conteúdo estático;  
  - Fila assíncrona (Celery ou RQ) para tarefas pesadas;  
  - Ajuste do pool de conexões do banco.  

---

# 📊 Relatório Técnico de Desempenho — Testes de Carga Locust + Docker Stack

## 🧩 Contexto

Foram conduzidos testes progressivos de carga com **Locust** simulando usuários concorrentes acessando endpoints de relatórios (`/relatorios/`, `/atividade/`, `/comparacao/`, `/produtividade`) da aplicação Django com Gunicorn.  
O objetivo foi **avaliar o comportamento da aplicação sob diferentes níveis de concorrência**, identificando pontos de saturação e gargalos para definir o plano de escalabilidade.

---

## ⚙️ Configuração Geral

| Recurso | Configuração |
|----------|---------------|
| **App** | Django + Gunicorn (Docker Swarm) |
| **Banco OLTP** | PostgreSQL (entidade-relacionamento) |
| **Banco OLAP** | Snowflake (planejado para ETL diário) |
| **Testes** | Locust em container dedicado |
| **Métrica principal** | Latência média, p95, CPU App, CPU DB |
| **Ramp-up médio** | 10–120s (progressivo por estágio) |

---

## 📈 Resultados Consolidados

| Teste | Usuários / Ramp-up | CPUs / Workers | CPU App (%) | CPU DB (%) | Latência Média (ms) | p95 (ms) | Falhas | Observações |
|------|--------------------|----------------|--------------|-------------|---------------------|----------|---------|-------------|
| 🟢 **T1** | 15 / 10s | 1 / 1 | 21% | 9% | 200–600 | 1100 | 0 | Estável. Nenhum gargalo. Base de performance. |
| 🟡 **T2** | 30 / 20s | 1 / 3 | 88% | 33% | 100–630 | 1400 | 0 | CPU próxima do limite, início de gargalo leve. |
| 🟠 **T3** | 50 / 30s | 2 / 5 | 165% | 63% | 400–600 | 2700 | 83 | Saturação parcial, picos CPU, mas DB ainda leve. |
| 🟠 **T4** | 100 / 40s | 2 / 7 | 203% | 72% | 1200 | 4000 | 149 | Gargalo perceptível, filas no Gunicorn. |
| 🔴 **T5** | 300–500 / 60–90s | 3 / 11 | 304% | 96% | 3800 | 20000 | 282 | Saturação total — CPU App e DB no limite. |
| 🔴 **T6** | 1500–2000 / 120s | 4 / 15 | 310% | 99% | 19000 | 100000 | 900 | Colapso de latência e falhas. Fila interna estourando. |

---

## 🔍 Análise Técnica

### 🔸 1. Escalabilidade e saturação

| Componente | Tendência observada | Limite atingido |
|-------------|---------------------|-----------------|
| **App (Gunicorn)** | CPU cresce linearmente com usuários; latência sobe exponencialmente após 100 usuários. | Saturação em ~200% CPU. |
| **Banco PostgreSQL** | Mantém estabilidade até ~60% carga, depois acompanha o App. | Saturação próxima de 100% no Teste 5. |
| **Rede e memória** | Estáveis. Nenhum limite de memória atingido. | Sem impacto relevante. |

### 🔸 2. Padrão de resposta

- Até **50 usuários**, a aplicação se mantém **responsiva (p95 < 2,7s)**.  
- A partir de **100 usuários**, começam **filas internas no Gunicorn**, aumento de **latência média >1s** e consumo elevado de CPU.  
- Em **300+ usuários**, há **fila excessiva e falhas HTTP**.  
- Em **2000 usuários**, a **latência ultrapassa 90 segundos**, e o **throughput cai** drasticamente.

---

## 📊 Interpretação Visual (resumo de evolução)

| Métrica / Teste | 15u | 30u | 50u | 100u | 500u | 2000u |
|------------------|-----|-----|-----|------|------|-------|
| CPU App (%) | 21 | 88 | 165 | 203 | 304 | 310 |
| CPU DB (%) | 9 | 33 | 63 | 72 | 96 | 99 |
| Latência média (ms) | 200 | 100 | 600 | 1200 | 3800 | 19000 |
| Falhas | 0 | 0 | 83 | 149 | 282 | 900 |

---

## ⚠️ Gargalos Identificados

| Tipo | Descrição | Impacto | Solução proposta |
|------|------------|----------|------------------|
| **CPU-bound (Gunicorn)** | Workers sincronizados saturam o núcleo lógico. | Atrasos nas respostas sob alta carga. | Aumentar número de CPUs, usar **async workers** (gevent/uvicorn). |
| **Fila Gunicorn** | Requests bloqueados aguardando worker livre. | Latência exponencial. | Ativar **`--max-requests`** e **`--timeout`** adequados. |
| **PostgreSQL saturando** | Acompanhando volume do App após 300u. | Resposta lenta, fila de query. | Cachear queries de leitura (Redis). |
| **Carga homogênea** | Todos endpoints em GET síncronos. | Falta de priorização. | Adotar **pool de conexões** e otimizar relatórios pesados. |

---

## 💡 Plano de Ação — Próximo Ciclo de Teste

### 🎯 **Objetivo:** Eliminar gargalos e validar estabilidade até 500 usuários (meta intermediária).

| Etapa | Ajuste proposto | Justificativa técnica |
|-------|------------------|------------------------|
| ✅ 1 | Alterar Gunicorn para **gevent** (assíncrono) | Permite múltiplas requisições simultâneas por worker. |
| ✅ 2 | Definir **`--workers 2 × CPU + 1`** | Melhor aproveitamento de núcleos físicos. |
| ✅ 3 | Adicionar **Redis cache** para relatórios | Reduz uso de CPU/DB em endpoints de leitura. |
| ✅ 4 | Configurar **pgBouncer / pool de conexões** | Evita overhead de conexão em picos. |
| ✅ 5 | Ativar **APM (Elastic / New Relic)** | Monitorar threads e gargalos de ORM. |
| ✅ 6 | Executar **Teste Final (T7)** — 500 usuários, 3 CPUs / async workers | Verificar se latência e CPU se mantêm estáveis (<70% e p95 < 3s). |

---

## 📘 Conclusão

O sistema apresentou **comportamento previsível e coerente** com uma arquitetura síncrona limitada por CPU.  
Até 50 usuários, mantém-se estável; acima disso, **Gunicorn e PostgreSQL se tornam gargalos**.  

O plano de mitigação via **workers assíncronos, cache e pooling** deve restaurar estabilidade até 500 usuários e servir de base para escalar progressivamente até 2000 e 10000 usuários, conforme a previsão de crescimento.

---

**Próximo passo sugerido:**  
➡️ Executar **Teste Final (T7)** com **gevent workers**, 3 CPUs, 10–12 workers e 500 usuários.  
Registrar novamente CPU, latência e erros — o objetivo será comprovar a **eliminação de gargalos** antes de partir para o ambiente com bancos OLAP e ETL ativo.
