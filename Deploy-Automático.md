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

## 🔍 Plano de Testes para RNFs no Deploy Automático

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

# 📑 Relatório de Testes de Performance

---

## 🔍 Cenário 1 — 15 usuários, ramp-up 10s

### 🧩 Configuração geral

| Serviço | CPU Limit | Mem Limit | Função principal |
|---------|-----------|-----------|----------------|
| app (Gunicorn/Django) | 1 CPU | 512 MB | Processamento das requisições |
| db (PostgreSQL) | 1 CPU | 1 GB | Armazenamento e queries |
| pgadmin | 0.5 CPU | 256 MB | Interface administrativa |
| locust | sem limite | n/a | Geração de carga |

### 📊 Resultados observados

| Container | CPU (%) | Memória (%) | Interpretação |
|-----------|---------|-------------|---------------|
| app | 71.02% | 18.36% (93.9 MiB / 512 MB) | CPU-bound, saturação do Gunicorn |
| db | 29.54% | 4.91% (50.3 MiB / 1 GB) | Banco saudável, folga de CPU e memória |
| pgadmin | 0.03% | 88% | Consumo relativo à cota, apenas overhead |
| locust | 1.42% | 0.5% | Sem impacto, gerando carga |

**Sintomas:**
- Algumas requisições não foram processadas → limite de worker (1) atingido  
- CPU da app alta (~71%) → saturação estável, throughput limitado

**Interpretação Técnica:**

| Área | Diagnóstico | Evidência |
|------|------------|-----------|
| Aplicação | Gargalo primário | CPU 71%, requisições incompletas |
| Banco de dados | Comportamento saudável | CPU < 30%, memória < 5% |
| Infra geral | OK | Nenhum container atingiu limite ou OOM |

**Próximos passos sugeridos:**  
- Teste 3: Dobrar usuários (30)  
- Teste 4: Aumentar CPU app → 2.0  
- Teste 5: Ativar logs de query lenta no PostgreSQL  

---

## 🔍 Cenário 2 — 30 usuários, ramp-up 20s

**Observações:**  
- CPU app manteve ~71%, sem falhas → saturação estável  
- DB continua com folga, mas NET I/O aumentou 13×  
- Latência média ligeiramente maior, ainda aceitável

**Conclusão:**  
- Escalabilidade vertical boa, app no limite de CPU do worker único  
- Próximo passo: adicionar mais workers e monitorar throughput

---

## 🔍 Cenário 3 — Rebuild da aplicação sem derrubar

**Observações:**  
- Erros momentâneos (<0.5%) durante rebuild → Gunicorn reiniciou e se recuperou  
- CPU oscilou 40–70%, depois estabilizou  
- DB mais leve após rebuild → falhas não foram de I/O  

**Endpoints mais pesados:**  
- `/relatorios/produtividade` e `/relatorios` → joins ou cálculos agregados  
- Latência média 534–837 ms para 30 usuários em 1 CPU  

**Conclusão:**  
- App resiliente; falhas momentâneas aceitáveis  
- Rebuild mostrou recuperação automática sem intervenção

**Próximos testes sugeridos:**  
- Teste 4: Rebuild controlado com downtime  
- Teste 6: Stress test com 50 usuários  
- Teste 7: Monitorar latência p95/p99  

---

## 🔍 Cenário 6 — 50 usuários, 2 CPUs, ramp-up 20s

### Containers

| Serviço | CPU % | Memória | Observação |
|---------|-------|---------|------------|
| app | 70% (picos) | 88.8 MiB / 512 MB | CPU travada no teto natural → limite de workers |
| db | 30% | 21.6 MiB / 1 GB | Banco sem gargalo, tráfego 200 MB / 96 MB rede |
| locust | 2.7% | 70 MiB | OK |
| pgadmin | 0.02% | 91% | Sem impacto |

### Locust (resumo agregado)

- Requests: 3588  
- Falhas: 0  
- Mediana: 720 ms  
- Média: 989 ms  
- Máx: 3829 ms  
- p95: 2600 ms  

### Interpretação

- CPU do app limitada pelo número de workers → 2 CPUs não totalmente aproveitadas  
- Banco de dados com folga → gargalo é processamento Python/Gunicorn  
- Memória não é limitante → sistema CPU-bound  

### Conclusão Cenário 6

| Área | Status | Interpretação |
|------|--------|---------------|
| App (Django/Gunicorn) | ⚠️ Gargalo CPU / workers | Limite de paralelismo atingido |
| Banco de dados | ✅ Estável | Sem impacto |
| Infraestrutura | ✅ Confiável | Sem reinícios ou OOM |
| Resiliência | ✅ Alta | Sem falhas, apenas aumento de latência |
| Desempenho sob carga | ⚠️ Instável (p95 > 2 s) | Capacidade máxima atingida |

### Resumo Evolutivo

| Cenário | Usuários | CPUs | Falhas | CPU App | Tempo Médio | Situação |
|---------|----------|------|--------|---------|-------------|----------|
| 1 | 15 | 1 | 0 | 71% | 600 ms | Estável |
| 2 | 30 | 1 | 0 | 71% | 620 ms | Escalável |
| 3 | 30 | 1 | 0.5% | 70% | 600–800 ms | Rebuild com oscilação |
| 4 | 30 | 2 | 0 | 40–70% | 600 ms | Mais estável |
| 6 | 50 | 2 | 0 | 70% | ~1 s (p95 2.6 s) | Limite de saturação atingido |

### Observações gerais

- CPU do app já chegou a 200% → perto do limite de processamento  
- Banco ainda com folga → gargalo é Python/Gunicorn, não Postgres  
- Nenhuma query longa aparente → latência é processamento do backend  

---

## 💡 Resumo Técnico Consolidado

- Sistema estável e resiliente, limitado pelo paralelismo da aplicação  
- Ajustar **workers** e **CPU disponível** deve aumentar throughput e reduzir latência  
- Próximos testes gradativos permitirão alcançar **2000 usuários** sem saturar o DB


