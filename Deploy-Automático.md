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

## 🖥️ 5. Proposta Técnica de Infraestrutura

### 🟢 Cenário 1 – Produção Atual (até 30 usuários simultâneos)

**Período:** Atual (deploy inicial)  
**Objetivo:** Operação estável, custo reduzido e manutenção simples, com base nos resultados de teste de performance (T2 estável até 30–50 usuários).

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Servidor App (Django + Gunicorn + Nginx)** | Compute otimizado | **2 vCPUs / 4–8 GB RAM / SSD 60–80 GB** | Baseado nos testes T2 (estável até 30 usuários); pode operar com Gunicorn 3 workers e Nginx reverso |
| **Servidor Banco (PostgreSQL + integração Snowflake)** | Memória otimizada | **2 vCPUs / 8–16 GB RAM / SSD 100 GB** | Banco OLTP isolado para evitar competição de CPU com a aplicação; integração com Snowflake via ETL agendado |
| **Sistema Operacional** | Ubuntu Server 22.04 LTS | Docker + Compose | Padronização e isolamento de serviços |
| **Rede / Segurança** | VPC interna + HTTPS | Certificados SSL e firewall | Recomendado uso de proxy reverso com Nginx e rede privada entre App ↔ Banco |

### 💰 Estimativa de Custo Mensal – Operação mínima (2 vCPU para App e 2 vCPU para Banco)

| Provedor | Servidor App | Servidor Banco | Valor Mensal | Valor Anual (R$) | Observações |
|-----------|---------------|----------------|---------------|------------------|--------------|
| **Contabo (Cloud VPS)** | **VPS S (2 vCPU / 6 GB / 100 GB SSD)** | **VPS S (2 vCPU / 6 GB / 100 GB SSD)** | **€ 14 / mês (~R$ 84)** | **~R$ 1.008** | Melhor custo-benefício; servidores separados garantem estabilidade e isolamento de carga |
| **AWS EC2 (pago após Free Tier)** | **t4g.small (2 vCPU / 2 GB)** | **r5.large (2 vCPU / 16 GB)** | **~US$ 35–40 / mês (~R$ 220)** | **~R$ 2.640** | Alta confiabilidade; escalável automaticamente, mas custo mais elevado |
| **Render / Railway (Free + Paid Combo)** | **App Django (Free Tier)** — *512 MB RAM / 0,1–0,2 vCPU / Build automático*  + **PostgreSQL (Paid Tier)** — *Shared instance com até 1 vCPU / 1 GB RAM / 1 GB Storage* | - | **US$ 7 / mês (~R$ 42)** | **~R$ 504 / ano** | Solução híbrida: aplicação no plano gratuito e banco pago. Ideal para MVPs e ambientes de teste com baixo volume de acesso; limitações de CPU e storage podem afetar cargas intensas. |
| **Snowflake (Data Warehouse)** | – | **Plano Free Trial / Always Free** — até **10 GB + 400 créditos** | **US$ 0 / mês** | **~R$ 0** | Pode ser usado para ETL leve e consultas analíticas diárias sem custo inicial |
| **Alternativa Local (VM / Desktop)** | **Docker Compose (App + PostgreSQL + ETL)** — ex: **4 vCPU / 8 GB / 100 GB SSD** | **Infra própria | R$ 0** | **R$ 0** | Ideal para desenvolvimento e testes offline; desempenho consistente com SSD e swap configurada |

---

> 💡 **Recomendação:**  
> - Para o **MVP e primeiros meses de produção**, utilize **2 VPS Contabo S** (uma para o App e outra para o Banco).  
> - Mantenha o **Snowflake** apenas sob demanda, evitando custos de cloud analytics até o aumento real de uso.  
> - A arquitetura isolada App ↔ Banco garante maior estabilidade e previsibilidade de performance.  
> - O uso da **infra local (Docker Compose)** continua sendo excelente para ambientes de desenvolvimento e pipelines internos e uma alternativa gratuita para o primeiro momento.

---

### 🟢 Cenário 1 – Produção Atual (até 30 usuários simultâneos)

**Período:** Atual (deploy inicial)  
**Objetivo:** Operação estável, custo reduzido, fácil manutenção.

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Servidor App (Django + Gunicorn + Nginx)** | Compute otimizado | **2 vCPUs / 4–8 GB RAM / SSD 60–80 GB** | Baseado nos testes T2 (estável até 30–50 usuários) |
| **Servidor Banco (PostgreSQL + integração Snowflake)** | Memória otimizada | **2 vCPUs / 8–16 GB RAM / SSD 100 GB** | OLTP isolado, integra com Snowflake via ETL |
| **Sistema Operacional** | Ubuntu Server 22.04 LTS | Docker + Compose | Padronização e isolamento |
| **Rede / Segurança** | VPC interna + HTTPS | Certificados SSL e firewall | Recomendado proxy reverso com Nginx |

---

### 💰 Estimativa de Custo Mensal – Operação mínima (2 vCPU para App e 2 vCPU para Banco)

| Provedor | Servidor App | Servidor Banco | Valor Mensal | Valor Anual (R$) | Observações |
|-----------|---------------|----------------|---------------|------------------|--------------|
| **Contabo (Cloud VPS)** | **VPS S (2 vCPU / 6 GB RAM / 100 GB SSD)** | **VPS S (2 vCPU / 6 GB RAM / 100 GB SSD)** | **€ 14 / mês (~R$ 84)** | **~R$ 1.008** | Melhor custo-benefício; servidores separados garantem estabilidade e isolamento de carga |
| **AWS EC2 (pago após Free Tier)** | **t4g.small (2 vCPU / 2 GB RAM / 30 GB EBS)** | **r5.large (2 vCPU / 16 GB RAM / 50 GB EBS)** | **~US$ 35–40 / mês (~R$ 220)** | **~R$ 2.640** | Alta confiabilidade e suporte; escalável automaticamente, mas custo mais elevado |
| **Render (Free + Paid Combo)** | **Plano Free (App)** — *1 vCPU / 512 MB RAM / 0.5 GB storage* | **PostgreSQL Starter (US$ 7/mês)** — *Shared CPU / 256 MB RAM / 1 GB storage* | **US$ 7 / mês (~R$ 42)** | **~R$ 504** | App gratuito (sem dormência) + banco pago básico; adequado para MVP e APIs leves (< 20 req/s) |
| **Railway (Free + Paid Combo)** | **Plano Free (App)** — *1 vCPU / 512 MB RAM / 1 GB storage* | **PostgreSQL Hobby (US$ 5/mês)** — *Shared CPU / 512 MB RAM / 1 GB storage* | **US$ 5 / mês (~R$ 30)** | **~R$ 360** | App gratuito (hiberna após inatividade) e banco pago; ideal para ambientes de staging e demonstração |
| **Snowflake (Data Warehouse)** | – | **Plano Free Trial / Always Free** — até **10 GB + 400 créditos** | **US$ 0 / mês** | **~R$ 0** | Pode ser usado para ETL leve e consultas analíticas diárias sem custo inicial |
| **Alternativa Local (VM / Desktop)** | **Docker Compose (App + PostgreSQL + ETL)** — Ex: **4 vCPU / 8 GB RAM / 100 GB SSD** | **Infra própria | R$ 0** | **R$ 0** | Ideal para desenvolvimento e testes offline; desempenho consistente com SSD e swap configurada |

---

> 💡 *Recomendação:* para o MVP e primeiros meses de produção, utilize **1 instância Contabo VPS S** (rodando Django + PostgreSQL)  
> e integre o **Snowflake apenas sob demanda**, evitando custos contínuos de cloud analytics.

---

### 🟠 Cenário 2 – Escalonamento Intermediário (Meta 1 ano – 2000 usuários simultâneos)

**Período:** +12 meses  
**Objetivo:** Suportar tráfego elevado com redundância e balanceamento de carga.

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Serviço de Balanceamento** | Nginx Load Balancer ou AWS ALB | Distribui tráfego entre instâncias | Requisito essencial para escalabilidade |
| **Servidores App (x3)** | Compute otimizado | **3× instâncias de 2 vCPU / 4–6 GB RAM** | ~15 workers por nó; escalável horizontalmente |
| **Servidor Banco OLTP (dedicado)** | Memória otimizada | **4 vCPU / 16–24 GB RAM / SSD 200 GB** | Ajustar parâmetros de cache e índices |
| **Snowflake (OLAP)** | Cloud SQL Engine (on demand) | Auto-scale sob demanda | Mantém análises diárias sem impacto no OLTP |
| **Monitoramento** | Prometheus + Grafana | CPU, latência e throughput | Necessário para tuning contínuo |

### 💰 **Estimativa de Custo Mensal - Escalonamento intermediário (3 apps + banco robusto)**

| Provedor | Servidor App | Servidor Banco | Valor Mensal | Valor Anual (R$) | Observações |
|-----------|--------------|----------------|--------------------------|----------------|--------------|
| **Contabo (Cloud VPS)** | 3 × VPS S (2 vCPU / 6 GB) | VPS M (4 vCPU / 16 GB) | **€ 35 / mês (~R$ 210)** | **~R$ 2.520** | Custo estável e baixo; bom para homologação |
| **AWS (EC2)** | 3 × t3.large | t3.xlarge (4 vCPU / 16 GB) | **US$ 303.69 / mês (~R$ 1.800)** | **~R$ 21.600** | Alta confiabilidade, escalabilidade imediata |
| **DigitalOcean / Linode / Vultr** | 3 × (2 vCPU / 4 GB) | 4 vCPU / 8 GB | **US$ 130 / mês (~R$ 770)** | **~R$ 9.240** | Alternativa equilibrada entre custo e performance |
| **Snowflake (Data Warehouse)** | — | Cloud SQL Engine (on demand) | **US$ 120 / mês (~R$ 710)** | **~R$ 8.520** | Acesso multiusuário simultâneo; ideal para dashboards e BI |


---

### 🔴 Cenário 3 – Escalonamento Completo (Meta 18 meses – 10000 usuários simultâneos)

**Período:** +18 meses  
**Objetivo:** Alta disponibilidade, elasticidade total e resiliência sob carga pesada.

| Função | Recurso | Configuração Sugerida | Observações |
|--------|----------|------------------------|--------------|
| **Orquestração e Balanceamento** | Kubernetes (EKS / GKE / k3s) | Auto-scaling horizontal e failover | Cluster multi-nó |
| **Servidores App (cluster)** | 10–12 instâncias leves | **2 vCPU / 4–6 GB RAM cada** | Distribuição horizontal (20–24 vCPU totais) |
| **Banco OLTP (cluster PostgreSQL)** | 3 nós replicados | **4–8 vCPU / 16–32 GB RAM cada** | Replicação e failover automático |
| **Snowflake (OLAP)** | Warehouse médio-grande | Auto-scale sob demanda | Para analytics massivos |
| **Cache e CDN** | Redis Cluster + Cloudflare / CloudFront | Cache de API e assets | Reduz latência global |
| **Monitoramento / Logging** | Prometheus + Loki + Grafana | Alertas automáticos | Visibilidade total de performance |

### 💰 **Estimativa de Custo Mensal - Escalonamento completo (cluster app + cluster banco)**

| Provedor | Cluster App | Cluster Banco | Valor Mensal | Valor Anual (R$) | Observações |
|-----------|--------------|----------------|--------------------------|----------------|--------------|
| **Contabo (Cloud VPS)** | 10 × VPS S (2 vCPU / 6 GB) | 3 × VPS M (4 vCPU / 16 GB) | **€ 112 / mês (~R$ 675)** | **~R$ 8.100** | Custo excelente para ambientes de alta disponibilidade |
| **AWS (EC2)** | 10 × t3.large | 3 × t3.xlarge | **US$ 1,011.61 / mês (~R$ 6.000)** | **~R$ 72.000** | Infraestrutura empresarial, escalável e resiliente |
| **DigitalOcean / Linode / Vultr** | 10 × (2 vCPU / 4 GB) | 3 × (4 vCPU / 8 GB) | **US$ 320 / mês (~R$ 1.880)** | **~R$ 22.560** | Alternativa intermediária com boa previsibilidade |
| **Snowflake (Data Warehouse)** | — | Cloud SQL Engine (on demand) | **US$ 180 / mês (~R$ 1.065)** | **~R$ 12.780** | Alto volume de dados, cobrança por uso (storage + compute) |


---

## 💡 Recomendação Estratégica

| Fase | Horizonte | Meta | Estratégia |
|------|------------|------|-------------|
| **Fase 1 – Atual** | 0–6 meses | 30 usuários | Deploy produtivo simples (2 vCPU) e tuning fino |
| **Fase 2 – Escalonamento** | 6–12 meses | 2000 usuários | Balanceamento + múltiplas instâncias leves |
| **Fase 3 – Escala Completa** | 12–18 meses | 10000 usuários | Cluster Kubernetes e replicação de banco |

> 🔍 O foco deve ser **crescer horizontalmente** com instâncias leves (2 vCPUs), mantendo **eficiência e custo reduzido**, em vez de investir em máquinas grandes com baixa utilização.

---

## ✅ Conclusão Final

O sistema demonstrou comportamento consistente e escalável até o ponto de saturação esperado.  
Com a arquitetura proposta (App + Banco isolados) e as configurações recomendadas, será possível **atender o crescimento projetado com segurança e desempenho**, mantendo o custo controlado e baseando futuras decisões em métricas reais de uso.

---

📅 **Elaborado por:** Ruth da Silva Mira   
📂 **Data:** Outubro / 2025

