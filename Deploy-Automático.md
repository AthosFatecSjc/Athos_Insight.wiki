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

## ⚙️ Testes Realizados e Planejados

| Teste    | Usuários / Ramp-up        | CPUs / Workers      | CPU App (%) | Latência Média (ms) | Observações / Objetivo                                         |
| -------- | ------------------------ | ----------------- | ----------- | ----------------- | --------------------------------------------------------------- |
| 🟢 Teste 1  | 15 usuários, ramp-up 10s  | 1 CPU / 1 worker  | 71%         | 600               | Saturação inicial, limite de throughput do worker único        |
| 🟢 Teste 2  | 30 usuários, ramp-up 20s  | 1 CPU / 1 worker  | 71%         | 620               | Escalabilidade vertical limitada, CPU estabilizada             |
| 🟡 Teste 3  | 30 usuários, ramp-up 20s  | 1 CPU / 3 workers | 70%         | 600–800           | Teste com aumento de workers, verificar throughput e latência  |
| 🟡 Teste 4  | 30 usuários, ramp-up 20s   | 2 CPUs / 3 workers | 40–70%      | 600               | Mais estável, CPU aproveitando múltiplos núcleos               |
| 🟠 Teste 5  | 50 usuários, ramp-up 20s   | 2 CPUs / 5 workers | 70%         | ~1 s (p95 2.6 s) | Limite de saturação atingido, filas do Gunicorn crescendo      |
| 🟠 Teste 6  | 75 usuários, ramp-up 30s   | 2 CPUs / 5 workers | 80–120%     | 1.2 s             | Avaliar escalabilidade com workers paralelos                  |
| 🟠 Teste 7  | 100 usuários, ramp-up 40s  | 2 CPUs / 7 workers | 110–150%    | 1.4 s             | Testar saturação parcial e limite de CPU                       |
| 🔴 Teste 8  | 150 usuários, ramp-up 50s  | 2 CPUs / 7–9 workers | 120–160%   | 1.6 s             | Limite de CPU e filas do Gunicorn                              |
| 🔴 Teste 9  | 200–300 usuários, ramp-up 60s | 2–3 CPUs / 9–11 workers | 140–180% | 1.8–2 s           | Tendência de saturação, latência crescente                     |
| 🔴 Teste 10 | 500–1000 usuários, ramp-up 90s | 3 CPUs / 11–13 workers | 160–190% | 2–2.5 s           | Resistência antes de 2000 usuários                             |
| 🔴 Teste 11 | 1500–2000 usuários, ramp-up 120s | 4 CPUs / 13–15 workers | 180–200% | 2.5–3 s           | Cenário alvo: identificar gargalos críticos                     |

**Legenda cores:**  
- 🟢 Estável  
- 🟡 Atenção – leve saturação  
- 🟠 Saturação moderada – monitorar CPU/latência  
- 🔴 Saturação crítica – risco de gargalo  

---

## 🔍 Observações Técnicas

- **CPU do App:** cresce conforme mais usuários e workers, próximo do limite de processamento em cenários com >150 usuários.
- **Banco de Dados:** CPU < 35%, memória baixa → gargalo não é o DB.
- **Memória:** nenhum container próximo do limite → sistema CPU-bound.
- **Latência:** picos aumentam com o número de usuários, mas sem falhas críticas até 50–75 usuários.

---

## 💡 Estratégia de Escalonamento

1. **Iniciar testes pequenos (15–30 usuários, 1 CPU / 1 worker)**  
   → Avaliar saturação do worker único.  

2. **Adicionar workers antes de aumentar CPUs**  
   → Melhora throughput sem gastar recursos extras.  

3. **Escalar CPUs (2–4 cores)** conforme crescimento de usuários  
   → Aproveitar melhor paralelismo do Gunicorn.  

4. **Monitorar logs e latência**  
   → Garantir que o backend Python não se torne gargalo.  

5. **Alvo final:** 1500–2000 usuários  
   → Identificar gargalos críticos antes de produção em alta carga.

---





