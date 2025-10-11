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

## ⚙️ Testes Planejados (versão otimizada)

| Teste | Usuários / Ramp-up          | CPUs / Workers        | CPU App (%)  | Latência Média (ms) | Objetivo / Observações |
| ------ | ---------------------------- | ---------------------- | ------------- | --------------------- | ------------------------ |
| 🟢 **T1** | 15 usuários, ramp-up 10s     | 1 CPU / 1 worker       | 70–75%        | ~600                 | **Baseline inicial.** Mede capacidade mínima com 1 worker. |
| 🟡 **T2** | 30 usuários, ramp-up 20s     | 1 CPU / 3 workers      | 70–80%        | 600–800              | Avaliar impacto de mais workers no throughput. |
| 🟠 **T3** | 50 usuários, ramp-up 30s     | 2 CPUs / 5 workers     | 70–110%       | ~1s (p95 2.5s)       | **Limite de estabilidade.** Ver se CPU satura antes do DB. |
| 🟠 **T4** | 100 usuários, ramp-up 40s    | 2 CPUs / 7 workers     | 110–150%      | 1.3–1.5s             | Início de saturação — observar filas internas do Gunicorn. |
| 🔴 **T5** | 300–500 usuários, ramp-up 60–90s | 3 CPUs / 11 workers | 150–190%      | 1.8–2.5s             | Testar resistência e estabilidade sob carga sustentada. |
| 🔴 **T6** | 1500–2000 usuários, ramp-up 120s | 4 CPUs / 13–15 workers | 180–200% | 2.5–3s | **Cenário alvo.** Identificar gargalos críticos antes de escalar para 10k usuários. |

---
# 📊 Relatório de Testes de Carga e Proposta de Infraestrutura

## 🔎 1. Contexto e Objetivo

O objetivo dos testes foi avaliar o desempenho da aplicação Django sob diferentes níveis de concorrência, com foco em **identificar gargalos de CPU, latência e escalabilidade**, considerando a futura integração entre dois bancos:
- **Banco OLTP** (modelo relacional, CRUDs da aplicação)
- **Banco OLAP (Snowflake)** para consolidação e análises diárias via ETL.

Os testes foram realizados em ambiente Linux (Docker Compose), com o Locust simulando requisições simultâneas aos endpoints principais da API.

---

## ⚙️ 2. Síntese dos Testes Realizados

| Teste | Usuários / Ramp-up | Configuração | CPU App (%) | Latência Média (ms) | Status / Gargalo |
|------|--------------------|---------------|-------------|--------------------|------------------|
| 🟢 **1** | 15 usuários / 10s | 1 CPU / 1 worker | 21% | 200–600 | Estável, sem gargalos |
| 🟡 **2** | 30 usuários / 20s | 1 CPU / 3 workers | 88% | ~630 | Início de saturação |
| 🟠 **3** | 50 usuários / 30s | 2 CPUs / 5 workers | 160% | 400–600 | Latência crescente |
| 🔴 **4** | 100 usuários / 40s | 2 CPUs / 7 workers | 200% | 3000–5000 | Gargalo CPU + banco |
| 🔴 **5** | 300–500 usuários / 60–90s | 3 CPUs / 11 workers | 300% | 18000–20000 | Saturação crítica |
| 🔴 **6** | 1500–2000 usuários / 120s | 4 CPUs / 13–15 workers | 310% | 90000+ | Sistema no limite |

**Resumo:**  
- O sistema apresentou **bom desempenho até 30–50 usuários simultâneos**.  
- A partir de 100 usuários, a CPU da aplicação e o banco começam a saturar.  
- Em 300+ usuários, há **latência crítica (>20s)** e **falhas ocasionais nas requisições**.  
- O banco OLTP chega a 100% de uso, enquanto o Snowflake manteve estabilidade (sem ser o gargalo direto).

---

## 🧩 3. Diagnóstico Técnico

| Componente | Situação | Análise |
|-------------|-----------|---------|
| **Aplicação (Gunicorn + Django)** | CPU-bound | Aumentar workers melhora até certo ponto; após 7 workers, o ganho é marginal. |
| **Banco OLTP (PostgreSQL)** | Gargalo em alta carga | Saturação >70% em cenários acima de 100 usuários. Sugere-se separar instância. |
| **Banco OLAP (Snowflake)** | OK | Operações ETL diárias podem ser mantidas; não é gargalo operacional. |
| **Memória / I/O** | OK | Containers usam <80% da memória disponível. |
| **Rede** | OK | Sem impacto significativo até 500 usuários. |

---

## 🚀 4. Conclusão dos Testes e Planejamento de Escala

O ambiente atual demonstrou bom desempenho até **50 usuários simultâneos** com uso de CPU entre **70–80%** e **latência média <800 ms**.  
O gargalo identificado ocorre a partir de **100 usuários**, quando o processamento da aplicação e as consultas ao banco OLTP começam a saturar.  

Para sustentar o crescimento até **2000 usuários (1 ano)** e **10000 usuários (18 meses)**, será necessária expansão gradual, priorizando:
- **Escala horizontal** (mais instâncias leves, não máquinas grandes);
- **Otimização de consultas OLTP e uso de cache**;
- **Isolamento da camada analítica (Snowflake)**.

---
# 🧩 5. Proposta Técnica de Infraestrutura

## 🟢 Cenário 1 – Produção Atual (até 30 usuários simultâneos)
**Período:** Atual (deploy inicial)  
**Objetivo:** Operação estável, custo reduzido e fácil manutenção.

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Servidor App (Django + Gunicorn + Nginx)** | Compute otimizado | 2 vCPUs / 6 GB RAM / SSD 60–80 GB | Baseado nos testes T2 (estável até 30 usuários). |
| **Servidor Banco (PostgreSQL + integração Snowflake)** | Memória otimizada | 2 vCPUs / 8 GB RAM / SSD 100 GB | OLTP isolado, integra com Snowflake via ETL diário. |
| **Ambiente Consolidado (VM Local)** | Docker Compose (App + PostgreSQL + ETL) | 4 vCPUs / 8 GB RAM / 100 GB SSD | Executa todo o stack em uma única VM local ou desktop. |
| **Sistema Operacional** | Ubuntu Server 22.04 LTS | Docker + Compose | Padronização e isolamento do ambiente. |
| **Rede / Segurança** | Host-only + HTTPS opcional | Firewall local + proxy reverso (Nginx) | Ideal para desenvolvimento e testes offline. |

### 💰 Estimativa de Custo Mensal – Operação mínima (2 vCPU para App e 2 vCPU para Banco)

| Provedor | Servidor App | Servidor Banco | Valor Mensal (R$) | Valor Anual (R$) | Observações |
|:---|:---|:---|:---|:---|:---|
| **Azure (Free Tier) - Opção VM/VM** | B2ats v2 (2 vCPU / 1 GiB RAM) | B2pts v2 (2 vCPU / 1 GiB RAM) | **R$ 0,00** | **R$ 0,00** | Duas VMs gratuitas com 2 vCPUs separadas (App + Banco). **Atenção:** 1 GiB de RAM por VM é baixo para S.O. + Carga. |
| **Azure (Free Tier) - Opção VM/PaaS** | B2ats v2 (2 vCPU / 1 GiB RAM) | **PostgreSQL/MySQL Flexible B1MS** (1 vCPU / **2 GiB RAM** / **32 GB** SSD) | **R$ 0,00** | **R$ 0,00** | **Recomendada:** O banco de dados como serviço (PaaS) tem o dobro de RAM (2 GiB) e mais armazenamento, otimizando o desempenho do banco. |
| **Hostinger (KVM 2)** | 2 vCPU / 8 GB RAM / 100 GB NVMe | 2 vCPU / 8 GB RAM / 100 GB NVMe | **R$ 77,98/mês** | **R$ 935,76/ano** | Melhor custo-benefício para operação leve. |
| **AWS (EC2)** | t4g.small (2 vCPU / 2 GB RAM / 30 GB EBS) | r5.large (2 vCPU / 16 GB RAM / 50 GB EBS) | **R$ 212/mês** | **R$ 2.544/ano** | Alta confiabilidade e escalabilidade. |
| **Snowflake (Data Warehouse)** | — | Plano Always Free (10 GB + 400 créditos) | **R$ 0,00** | **R$ 0,00** | Usado para ETL e consultas analíticas leves. |
| **Alternativa Local (VM / Desktop)** | Docker Compose (App + Banco) | 4 vCPUs / 8 GB RAM / 100 GB SSD | **R$ 0,00** | **R$ 0,00** | Ideal para testes e desenvolvimento local. |

---

## 🟠 Cenário 2 – Escalonamento Intermediário (~2000 usuários)
**Período:** Implantação planejada / ambiente de homologação ampliado  
**Objetivo:** Garantir desempenho sob carga média e modularidade.

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Servidor App (3 instâncias)** | Compute otimizado | 3 × 2 vCPUs / 8 GB RAM / 100 GB SSD | Escalonamento horizontal com balanceador (NGINX). |
| **Servidor Banco (PostgreSQL)** | Memória otimizada | 4 vCPUs / 16 GB RAM / 200 GB SSD | Alta disponibilidade com backup diário. |
| **OLAP / Snowflake** | Cloud Warehouse | Plano Standard (on demand) | Conectado via ETL incremental. |
| **Sistema Operacional** | Ubuntu Server 22.04 LTS | Docker + Compose / Ansible | Automatização de deploy. |
| **Rede / Segurança** | HTTPS + Load Balancer | Firewall e Proxy reverso | Certificados e auditoria de logs. |

### 💰 Estimativa de Custo Mensal – Escalonamento Intermediário

| Provedor | Servidor App | Servidor Banco | Valor Mensal (R$) | Valor Anual (R$) | Observações |
|-----------|---------------|----------------|--------------------|------------------|--------------|
| **Azure (Pago)** | 3 × B2ms (2 vCPU / 8 GB RAM) | D4s_v3 (4 vCPU / 16 GB RAM / 200 GB SSD) | **R$ 1.556/mês** | **R$ 18.672/ano** | Escala horizontal, estável até ~2000 usuários. |
| **Hostinger (KVM 4)** | 3 × KVM 4 (4 vCPU / 16 GB RAM / 200 GB NVMe) | 1 × KVM 4 (4 vCPU / 16 GB RAM / 200 GB NVMe) | **R$ 219,96/mês** | **R$ 2.639,52/ano** | Excelente custo, balanceamento simples. |
| **AWS (EC2)** | 3 × t3.large (2 vCPU / 8 GB RAM) | 1 × t3.xlarge (4 vCPU / 16 GB RAM) | **R$ 1.610/mês** | **R$ 19.320/ano** | Alta disponibilidade e auto-scaling. |
| **Snowflake (Data Warehouse)** | — | Plano on demand (Cloud) | **R$ 710/mês** | **R$ 8.520/ano** | BI e relatórios diários. |

---

## 🔴 Cenário 3 – Escalonamento Completo (~10 000 usuários)
**Período:** Expansão total / ambiente de produção corporativo  
**Objetivo:** Sustentação de alta carga com alta disponibilidade e redundância.

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Cluster App (10 instâncias)** | Compute otimizado | 10 × 2–4 vCPUs / 8–16 GB RAM | Escala horizontal com Kubernetes (AKS / EKS). |
| **Cluster Banco (PostgreSQL / Read Replicas)** | Memória otimizada | 3 × 4–8 vCPUs / 32 GB RAM / 400 GB SSD | Banco replicado e distribuído. |
| **OLAP / Snowflake** | Warehouse médio-grande | On demand / escalável | Alta performance para analytics e BI. |
| **Sistema Operacional** | Ubuntu Server 22.04 LTS | Docker + Kubernetes | Implantação automatizada (CI/CD). |
| **Rede / Segurança** | HTTPS + Load Balancer + VNet | Firewall + Observabilidade | Logs centralizados e redundância de rede. |

### 💰 Estimativa de Custo Mensal – Escalonamento Completo

| Provedor | Cluster App | Cluster Banco | Valor Mensal (R$) | Valor Anual (R$) | Observações |
|-----------|--------------|---------------|--------------------|------------------|--------------|
| **Azure (Pago)** | 10 × B2ms (2 vCPU / 8 GB RAM) | 3 × E4ds_v5 (4 vCPU / 32 GB RAM / 400 GB SSD) | **R$ 5.740/mês** | **R$ 68.880/ano** | Kubernetes (AKS) e replicação. |
| **Hostinger (KVM 8)** | 10 × KVM 8 (8 vCPU / 32 GB RAM / 400 GB NVMe) | 3 × KVM 8 (8 vCPU / 32 GB RAM / 400 GB NVMe) | **R$ 1.433/mês** | **R$ 17.196/ano** | Melhor custo para cluster distribuído. |
| **AWS (EC2)** | 10 × t3.large (2 vCPU / 8 GB RAM) | 3 × t3.xlarge (4 vCPU / 16 GB RAM) | **R$ 5.362/mês** | **R$ 64.344/ano** | Cluster EKS com auto-scaling e observabilidade. |
| **Snowflake (Data Warehouse)** | — | Warehouse médio-grande (on demand) | **R$ 1.065/mês** | **R$ 12.780/ano** | Para relatórios e dashboards analíticos. |

---

## 📊 Conclusão Comparativa

| Fase | Escala | Melhor Custo-Benefício | Melhor Desempenho | Recomendação |
|------|---------|------------------------|-------------------|---------------|
| **1 – MVP (15–30 usuários)** | Pequena | **Hostinger KVM 2** | Azure B2s | Hostinger para produção leve; Azure para teste gratuito. |
| **2 – Intermediária (2000 usuários)** | Média | **Hostinger KVM 4** | AWS / Azure | Hostinger ideal para escalar barato; Azure equilibrado. |
| **3 – Completa (10 000 usuários)** | Alta | **Hostinger KVM 8** | Azure E4ds_v5 | Hostinger oferece custo baixo; Azure/AWS para missão crítica. |

---

📅 **Elaborado por:** Ruth da Silva Mira  
📂 **Data:** Outubro / 2025


