# Estratégia de Desenvolvimento e Otimização de Custos — EnerSight

**Documento:** Estratégia de evolução tecnológica, infraestrutura e gestão de desenvolvimento  
**Projeto:** EnerSight  
**Data de referência:** Novembro de 2026  
**Objetivo:** Reduzir custos operacionais, corrigir limitações da arquitetura inicial e preparar a aplicação para crescimento sustentável.

---

# 1. Objetivo estratégico

Esta estratégia tem como objetivo revisar as decisões tecnológicas tomadas durante a implantação inicial do EnerSight, identificar oportunidades de redução de custos e estabelecer um plano de evolução da arquitetura.

A primeira implantação priorizou a rapidez de disponibilização do backend e a familiaridade da equipe com as ferramentas escolhidas. Entretanto, a utilização inicial da infraestrutura permitiu identificar pontos que não haviam sido suficientemente considerados no planejamento, principalmente:

- Custos recorrentes de uma máquina virtual executada continuamente.
- Dimensionamento da infraestrutura sem uma análise prévia do perfil de consumo.
- Dependência de um banco de dados hospedado fora da infraestrutura principal.
- Necessidade de melhorar a disponibilidade e a independência dos componentes.
- Possibilidade de utilizar serviços gerenciados e execução sob demanda.
- Necessidade de reavaliar ferramentas de desenvolvimento considerando o custo e o tamanho da equipe.

A proposta é substituir decisões baseadas principalmente na familiaridade inicial por uma estratégia orientada a três critérios:

1. **Eficiência financeira:** contratar somente os recursos necessários para a demanda atual.
2. **Adequação arquitetural:** utilizar serviços compatíveis com a arquitetura Java, PostgreSQL/PostGIS e processamento assíncrono.
3. **Evolução progressiva:** permitir ampliar a infraestrutura conforme o aumento da utilização, sem antecipar custos desnecessários.

A migração não deve ser tratada apenas como uma troca de provedor. Trata-se de uma revisão da estratégia de hospedagem, processamento, armazenamento e implantação do EnerSight.

# 2. Análise da arquitetura atual

## 2.1. Tecnologias utilizadas

O EnerSight possui uma arquitetura baseada em tecnologias que permitem separar a interface, a lógica de negócio, o armazenamento e o processamento de dados.

| Componente | Tecnologia |
|---|---|
| Frontend | Vue.js, TypeScript, Vite e Vuetify |
| Backend | Java 17 e Spring Boot |
| Banco de dados | PostgreSQL |
| Extensão geográfica | PostGIS |
| Containerização | Docker |
| Hospedagem atual | AWS EC2 |
| Sistema operacional | Ubuntu Server 24.04 |
| Gerenciamento da aplicação | Systemd |
| Versionamento | Git e GitHub |
| Integração contínua | GitHub Actions |
| Análise de qualidade | SonarCloud |
| Gestão do desenvolvimento | Jira |

O repositório também possui componentes separados relacionados à API, séries temporais e processamento. Essa separação representa uma oportunidade para evoluir a arquitetura sem exigir que todos os módulos sejam executados permanentemente no mesmo servidor.

## 2.2. Arquitetura atualmente implantada

A primeira implantação colocou o backend Spring Boot em uma instância AWS EC2.

A configuração implementada utiliza:

| Configuração | Valor |
|---|---|
| Provedor | Amazon Web Services |
| Serviço | EC2 |
| Região | Ohio (`us-east-2`) |
| Instância | `t3.micro` |
| Sistema operacional | Ubuntu Server 24.04 |
| Java | 17 |
| Diretório da aplicação | `/opt/enersight` |
| Artefato | `app.jar` |
| Serviço Linux | `enersight.service` |
| Banco de dados | PostgreSQL + PostGIS externo à EC2 |
| Conectividade com o banco | Tailscale |

O backend foi configurado como serviço do sistema operacional por meio do Systemd, permitindo inicialização, reinicialização e consulta de logs.

A aplicação também passou a contar com um processo de deploy automatizado por meio do GitHub Actions.

### Fluxo atual de implantação

```mermaid
flowchart TD
    A[Desenvolvedor] --> B[GitHub - feature/*]
    B --> C[GitHub - develop]
    C --> D[Pull Request para release]
    D --> E[Aprovação e merge]
    E --> F[GitHub Actions]
    F --> G[Build Maven]
    G --> H[Geração do JAR]
    H --> I[Transferência SSH]
    I --> J[AWS EC2]
    J --> K[Substituição do app.jar]
    K --> L[Reinicialização Systemd]
    L --> M[EnerSight API em produção]
```

Esse processo já está funcionando e representa uma melhoria importante em relação à implantação manual.

Entretanto, o método atual ainda depende de uma máquina virtual permanentemente ligada.

## 2.3. Problemas identificados

A análise da infraestrutura revelou que a arquitetura inicial não estava totalmente alinhada ao perfil de utilização esperado.

### Problema 1 — Recursos computacionais permanentemente provisionados

A EC2 permanece ligada independentemente da quantidade de requisições recebidas.

Isso significa que a cobrança da instância ocorre continuamente, mesmo durante períodos de baixa ou nenhuma utilização da API.

Para uma aplicação cujo tráfego pode variar, esse modelo pode representar provisionamento de recursos ociosos.

### Problema 2 — Banco de dados externo à infraestrutura principal

O PostgreSQL foi inicialmente mantido em uma máquina Windows, por meio do Docker Desktop.

A EC2 acessa esse banco utilizando Tailscale.

Essa configuração permitiu acelerar a implantação inicial, mas cria uma dependência operacional:

- A máquina externa precisa permanecer ligada.
- O Docker precisa manter o contêiner do PostgreSQL ativo.
- O Tailscale precisa manter a conectividade.
- A aplicação depende da disponibilidade desse ambiente para executar operações que consultam o banco.

Consequentemente, a EC2 pode permanecer ativa enquanto o banco de dados está indisponível.

### Problema 3 — Modelo de hospedagem não otimizado para o perfil de processamento

O worker do EnerSight foi informado como acionado por eventos ou solicitações, em vez de precisar executar continuamente.

Esse comportamento favorece a utilização de serviços que iniciam o processamento quando necessário e encerram os recursos após a conclusão da tarefa.

A utilização de uma máquina virtual permanentemente ligada para acomodar componentes com padrões de execução distintos não representa necessariamente a alternativa mais eficiente.

### Problema 4 — Estimativa financeira inicial incompleta

O planejamento inicial priorizou a disponibilização da aplicação, mas não considerou suficientemente o custo total da infraestrutura, o perfil de consumo, a camada de dados e as possibilidades de execução sob demanda.

A revisão busca corrigir essa lacuna de planejamento.

---

# 3. Análise financeira da infraestrutura atual

## 3.1. Consumo real observado

Durante as primeiras duas semanas de utilização da AWS, foi registrado um consumo de:

| Indicador | Valor |
|---|---:|
| Período observado | 14 dias |
| Consumo informado | US$ 14,00 |
| Média diária | US$ 1,00 |
| Projeção linear para 30 dias | US$ 30,00 |

A projeção utiliza o consumo efetivamente informado, e não somente o preço teórico da instância.

## 3.2. Projeção de custos da AWS

Para fins de planejamento, será utilizado o seguinte cenário:

- Consumo médio observado de US$ 1 por dia.
- Permanência da infraestrutura atual.
- Nenhum aumento ou redução de capacidade.
- Projeção de meses de 30 dias.
- Ausência de crescimento adicional de consumo.

A fórmula aplicada é:

\[
Custo\ acumulado = 1,00 \times dias
\]

### Projeção financeira acumulada

| Período | Custo estimado em USD | Custo aproximado em BRL |
|---|---:|---:|
| 1 mês | US$ 30,00 | R$ 166,77 |
| 3 meses | US$ 90,00 | R$ 500,32 |
| 6 meses | US$ 180,00 | R$ 1.000,64 |
| 12 meses | US$ 360,00 | R$ 2.001,28 |

*Conversão indicativa de US$ 1 = R$ 5,5591, consultada em 27/11/2026. O valor efetivo pode variar conforme câmbio, impostos e condições de cobrança.*

### Evolução do custo acumulado

```mermaid
xychart-beta
    title "Projeção acumulada da AWS"
    x-axis ["1 mês", "3 meses", "6 meses", "12 meses"]
    y-axis "Custo em USD" 0 --> 400
    bar [30, 90, 180, 360]
```

A projeção demonstra que, mantendo o ritmo observado, o custo pode chegar a aproximadamente US$ 360 em doze meses.

Essa estimativa não representa uma garantia de cobrança. Ela pressupõe estabilidade do consumo e não considera eventual crescimento da aplicação.

## 3.3. Interpretação financeira

O custo observado não demonstra, isoladamente, que a EC2 seja uma solução inviável.

A questão principal é a relação entre o modelo de cobrança e a forma como a aplicação utiliza os recursos.

A API pode apresentar períodos de baixa demanda, enquanto a instância continua provisionada. Ao mesmo tempo, o worker possui um padrão de execução acionado, o que abre a possibilidade de cobrança por utilização.

Portanto, a oportunidade de otimização está em substituir recursos permanentemente provisionados por serviços capazes de acompanhar a demanda real.

---

# 4. Estratégia de evolução da arquitetura

## 4.1. Diretriz arquitetural

A proposta é evoluir o EnerSight para uma arquitetura baseada em contêineres gerenciados e execução sob demanda.

Embora a arquitetura atual não seja serverless, sua separação entre API, worker e banco de dados permite realizar essa transição progressivamente.

O objetivo é que cada componente tenha um modelo de execução adequado à sua responsabilidade.

| Componente | Necessidade | Modelo proposto |
|---|---|---|
| Frontend Vue | Servir arquivos estáticos | Hospedagem estática |
| Backend Spring Boot | Atender requisições HTTP | Container serverless |
| Worker | Executar tarefas acionadas | Jobs sob demanda |
| Banco PostgreSQL/PostGIS | Armazenar dados persistentes | Banco gerenciado |
| CI/CD | Automatizar publicação | GitHub Actions |

A arquitetura deverá reduzir a necessidade de administração direta de servidores e permitir que a quantidade de recursos computacionais acompanhe a utilização real do sistema.

## 4.2. Alternativas avaliadas

Foram consideradas plataformas que permitem executar aplicações em contêineres ou oferecem infraestrutura gerenciada.

| Plataforma | Característica | Avaliação |
|---|---|---|
| Google Cloud Run | Execução de contêineres sob demanda | Principal candidato |
| Azure Container Apps | Contêineres com escalabilidade automática | Alternativa competitiva |
| Railway | Hospedagem simplificada por consumo | Limitação de armazenamento |
| Render | Serviços, workers e PostgreSQL gerenciado | Alternativa com custo superior para a composição necessária |

### Google Cloud Run

O Google Cloud Run permite executar aplicações em contêineres sem administrar diretamente máquinas virtuais.

Principais recursos:

- Escalonamento automático.
- Possibilidade de reduzir serviços a zero instâncias.
- Cobrança baseada no consumo.
- Execução de aplicações Java em contêineres.
- Execução de tarefas por meio de Cloud Run Jobs.
- Integração com ferramentas de CI/CD.

A plataforma possui uma franquia de utilização para serviços com cobrança por requisição, incluindo 180 mil vCPU-segundos, 360 mil GiB-segundos e 2 milhões de requisições mensais, conforme as condições e preços de referência definidos pelo provedor.

O consumo que ultrapassar as franquias é cobrado conforme a região e o modelo de execução escolhido. São Paulo (`southamerica-east1`) está entre as regiões disponíveis, com preço regional próprio.

Documentação: https://cloud.google.com/run/pricing

### Azure Container Apps

O Azure Container Apps também permite executar contêineres com escalabilidade automática e cobrança por consumo.

O plano Consumption possui franquias de utilização e permite reduzir réplicas a zero quando não há demanda, conforme a configuração do serviço.

É tecnicamente compatível com o modelo de aplicação do EnerSight, mas deve permanecer como alternativa para comparação de preço e disponibilidade regional.

Documentação: https://azure.microsoft.com/pricing/details/container-apps/

### Railway

O Railway oferece uma experiência simplificada de implantação e cobrança por utilização.

O plano Hobby possui consumo mínimo de US$ 5 por mês e inclui até 5 GB de armazenamento em volumes.

Entretanto, o banco do EnerSight foi estimado entre 2 GB e 8 GB.

Como o limite de volume pode ser inferior ao tamanho máximo informado do banco, Railway não será adotado como primeira alternativa de produção sem uma confirmação do tamanho real e de uma solução de armazenamento compatível.

Documentação: https://railway.com/pricing

### Render

O Render oferece hospedagem de serviços, workers e PostgreSQL gerenciado.

A tabela oficial apresenta serviços básicos a partir de US$ 7 mensais, com 512 MB de memória, e PostgreSQL pago a partir de US$ 6 mensais para uma configuração de memória reduzida. Configurações maiores possuem custos superiores.

Embora seja uma alternativa funcional, a composição de serviços necessária para o EnerSight pode superar o custo da solução proposta com Cloud Run e Supabase.

Documentação: https://render.com/pricing

---

# 5. Arquitetura de migração recomendada: Google Cloud Run + Supabase

## 5.1. Justificativa da escolha

A opção recomendada para a prova de conceito é combinar:

- Google Cloud Run para API e processamento.
- Supabase Pro para PostgreSQL e PostGIS.
- GitHub Actions para integração e implantação automatizadas.

Essa combinação foi selecionada por atender aos requisitos conhecidos do EnerSight e apresentar um custo-base estimado inferior ao ritmo de consumo atual da AWS.

A proposta deve ser validada antes da migração definitiva, especialmente em relação ao desempenho do Spring Boot e ao tamanho real do banco.

## 5.2. Google Cloud Run — API e processamento

O Spring Boot será empacotado em uma imagem Docker e executado como serviço no Cloud Run.

O serviço poderá aumentar ou reduzir a quantidade de instâncias de acordo com a demanda.

A configuração de escala até zero permitirá que a aplicação deixe de manter instâncias ativas durante períodos sem requisições, desde que não sejam configuradas instâncias mínimas.

Para o worker, a proposta é utilizar Cloud Run Jobs.

O fluxo será:

1. Uma tarefa de processamento é solicitada.
2. O mecanismo de execução inicia o Job.
3. O contêiner processa os dados.
4. Os resultados são gravados no PostgreSQL.
5. A execução é encerrada.

Esse modelo evita manter um processo de worker permanentemente ligado quando a tarefa é acionada apenas ocasionalmente.

Documentação: https://cloud.google.com/run/pricing

## 5.3. Supabase — Banco PostgreSQL e PostGIS

O banco do EnerSight exige suporte ao PostgreSQL e à extensão PostGIS.

O Supabase foi selecionado para avaliação por oferecer banco PostgreSQL gerenciado e suporte documentado ao PostGIS.

A plataforma permite habilitar a extensão e utilizar recursos geográficos, como tipos geométricos, consultas espaciais e índices GiST.

Documentação: https://supabase.com/docs/guides/database/extensions/postgis

### Planos avaliados

| Plano | Preço | Limite relevante |
|---|---:|---|
| Free | US$ 0/mês | 500 MB de banco |
| Pro | US$ 25/mês | 8 GB de disco por projeto |

O plano Free não atende ao tamanho estimado do banco, pois o EnerSight possui entre 2 GB e 8 GB.

O plano Pro inclui:

- 8 GB de disco por projeto.
- US$ 10 mensais em créditos de computação.
- Computação Micro de aproximadamente 1 GB de RAM.
- 250 GB de transferência de saída.
- Backups diários com retenção de sete dias.
- Retenção de logs de sete dias.

O preço-base do Pro é US$ 25 mensais. O crédito de computação cobre uma instância Micro, desde que não sejam necessários recursos maiores ou adicionais.

Fonte: https://supabase.com/pricing

### Atenção ao tamanho do banco

A estimativa atual de 2–8 GB precisa ser confirmada por consulta direta ao PostgreSQL.

O limite de 8 GB do Supabase Pro exige planejamento de crescimento e espaço operacional.

Se o banco estiver próximo do limite, pode ser necessário ampliar o armazenamento, gerando cobrança adicional.

A configuração Micro também precisa passar por testes de desempenho. Caso 1 GB de RAM seja insuficiente, a computação Small acrescenta aproximadamente US$ 5 mensais após o crédito de US$ 10 incluído no plano Pro.

Consequentemente:

- Supabase Pro com Micro: aproximadamente US$ 25/mês.
- Supabase Pro com Small: aproximadamente US$ 30/mês.

Fonte: https://supabase.com/docs/guides/platform/manage-your-usage/compute

---

# 6. Estimativa financeira da arquitetura proposta

## 6.1. Cenário recomendado de menor custo

A composição de menor custo que atende aos requisitos conhecidos é:

| Serviço | Configuração | Custo mensal estimado |
|---|---|---:|
| Google Cloud Run | API com escala até zero | US$ 0 dentro da franquia aplicável |
| Google Cloud Run Jobs | Worker acionado sob demanda | US$ 0 dentro da franquia aplicável |
| Supabase Pro | PostgreSQL/PostGIS com Micro | US$ 25,00 |
| **Total estimado** | | **US$ 25,00/mês** |

A estimativa considera consumo da API e dos Jobs dentro das franquias aplicáveis do Cloud Run.

A configuração real deverá ser validada na região de São Paulo, pois preços e franquias dependem das condições regionais e do modelo de cobrança.

Não estão incluídos:

- Consumo adicional do Cloud Run.
- Tráfego excedente.
- Armazenamento acima dos limites incluídos.
- Serviços adicionais de monitoramento.
- Recursos de contingência ou alta disponibilidade.
- Impostos e variações cambiais.

## 6.2. Cenário de maior capacidade para o banco

Caso os testes indiquem que a computação Micro não atende ao desempenho necessário, será considerada a configuração Small.

| Serviço | Configuração | Custo mensal estimado |
|---|---|---:|
| Google Cloud Run | API e Jobs dentro das franquias | US$ 0 |
| Supabase Pro | Plano-base | US$ 25,00 |
| Supabase Compute | Small, descontando US$ 10 de crédito | US$ 5,00 |
| **Total estimado** | | **US$ 30,00/mês** |

Esse cenário representa uma arquitetura com maior capacidade de banco, mas sem economia recorrente em relação ao ritmo atual estimado da AWS.

A escolha entre Micro e Small deverá ser baseada em benchmark, e não apenas no preço.

## 6.3. Comparação de custos acumulados

Para demonstrar a diferença financeira ao cliente, será considerado:

- AWS atual: US$ 30 mensais, projetados a partir do consumo observado.
- Nova arquitetura: US$ 25 mensais, no cenário Micro.
- Cloud Run dentro das franquias.
- Custo recorrente estável durante o período.

| Período | AWS atual | Nova arquitetura | Economia estimada |
|---|---:|---:|---:|
| 1 mês | US$ 30 | US$ 25 | US$ 5 |
| 3 meses | US$ 90 | US$ 75 | US$ 15 |
| 6 meses | US$ 180 | US$ 150 | US$ 30 |
| 12 meses | US$ 360 | US$ 300 | US$ 60 |

### Conversão aproximada para reais

| Período | AWS atual | Nova arquitetura |
|---|---:|---:|
| 1 mês | R$ 166,77 | R$ 138,98 |
| 3 meses | R$ 500,32 | R$ 416,93 |
| 6 meses | R$ 1.000,64 | R$ 833,87 |
| 12 meses | R$ 2.001,28 | R$ 1.667,73 |

*Conversão ilustrativa de US$ 1 = R$ 5,5591, em 27/11/2026. Não representa cotação contratual.*

### Economia projetada em 12 meses

```mermaid
xychart-beta
    title "Comparativo de custo acumulado"
    x-axis ["1 mês", "3 meses", "6 meses", "12 meses"]
    y-axis "USD" 0 --> 400
    bar [30, 90, 180, 360]
    line [25, 75, 150, 300]
```

- AWS atual: US$ 360 em 12 meses.
- Nova arquitetura: US$ 300 em 12 meses.
- Economia estimada: US$ 60 em 12 meses.

A economia projetada é de aproximadamente 16,7% em relação ao custo mensal de US$ 30 utilizado como referência.

**Essa economia não é garantida.** Ela depende da permanência do banco na configuração Micro e do Cloud Run permanecer dentro das franquias aplicáveis.

Se for necessário utilizar a computação Small, o custo-base da nova arquitetura será de aproximadamente US$ 30 mensais.

---

# 7. Estratégia de migração da infraestrutura

A migração deverá ser conduzida por etapas, mantendo a aplicação atual como contingência até que o novo ambiente seja homologado.

O objetivo é evitar interrupções, perda de dados e incompatibilidades entre versões do banco e da aplicação.

## Fase 1 — Auditoria da infraestrutura atual

**Objetivo:** identificar o consumo real dos recursos e eliminar incertezas antes da migração.

Atividades:

1. Consultar o AWS Cost Explorer.
2. Agrupar a cobrança por serviço.
3. Identificar custos de EC2, EBS, IPv4 e transferência.
4. Verificar o tipo e tamanho real do volume EBS.
5. Medir CPU e memória da EC2.
6. Consultar o tamanho real do PostgreSQL.
7. Verificar extensões, índices e versões do PostGIS.
8. Mapear as tarefas executadas pelo worker.

**Resultado esperado:**

- Custo real da infraestrutura identificado.
- Tamanho do banco confirmado.
- Recursos necessários para a nova arquitetura definidos.

## Fase 2 — Preparação da aplicação

**Objetivo:** padronizar os artefatos de implantação.

Atividades:

1. Revisar o Dockerfile da API.
2. Criar uma imagem Docker reproduzível.
3. Revisar as variáveis de ambiente.
4. Garantir que credenciais não estejam incluídas na imagem.
5. Configurar health checks.
6. Testar a inicialização do Spring Boot em contêiner.
7. Revisar a configuração de conexões JDBC.
8. Preparar a imagem independente do worker.

**Resultado esperado:**

- API pronta para execução em contêiner gerenciado.
- Worker preparado para execução independente.
- Configuração externa ao código.

## Fase 3 — Criação do ambiente de homologação

**Objetivo:** disponibilizar uma infraestrutura de testes no novo provedor.

Atividades:

1. Criar o projeto no Google Cloud.
2. Configurar billing e alertas de orçamento.
3. Habilitar Cloud Run.
4. Configurar o Artifact Registry.
5. Criar os serviços e permissões necessários.
6. Configurar o projeto Supabase Pro em São Paulo.
7. Habilitar PostGIS.
8. Configurar credenciais e rede.
9. Implantar uma primeira versão da API.

**Resultado esperado:**

- Ambiente de homologação operacional.
- API inicial acessível.
- Banco de dados de destino disponível.

## Fase 4 — Migração do banco de dados

**Objetivo:** transferir os dados do PostgreSQL atual para o ambiente gerenciado.

Atividades:

1. Realizar backup completo do banco.
2. Conferir tamanho, extensões e versões.
3. Restaurar os dados no Supabase.
4. Validar o PostGIS.
5. Validar tabelas, índices e sequences.
6. Conferir os dados geográficos.
7. Executar consultas de DEC e FEC.
8. Executar as consultas espaciais do mapa.
9. Comparar resultados entre o banco antigo e o banco novo.

**Resultado esperado:**

- Dados preservados.
- Consultas compatíveis.
- Aplicação conectada ao banco de destino.

## Fase 5 — Migração do worker

**Objetivo:** adequar o processamento ao modelo sob demanda.

Atividades:

1. Identificar todos os pontos de acionamento do worker.
2. Separar as tarefas independentes.
3. Criar Cloud Run Jobs para os processamentos que terminam.
4. Configurar os parâmetros de execução.
5. Implementar registro de início e fim.
6. Garantir tratamento de erros.
7. Implementar idempotência.
8. Evitar processamento duplicado.
9. Validar a gravação dos resultados no banco.

**Resultado esperado:**

- Worker executado somente quando necessário.
- Processamentos independentes da API.
- Melhor controle de falhas e reexecuções.

## 5.3. Google Cloud Run Jobs — processamento do worker

O worker de processamento do EnerSight possui execução acionada e não exige funcionamento contínuo.

Com base no planejamento operacional, estima-se que o processamento principal dos dados tenha duração de aproximadamente 15 minutos e seja executado uma vez a cada três meses.

Esse comportamento favorece a utilização do Google Cloud Run Jobs, permitindo que o ambiente computacional seja provisionado somente durante a execução da tarefa.

### Configuração estimada

| Parâmetro | Valor |
|---|---|
| Serviço | Google Cloud Run Jobs |
| CPU | 1 vCPU |
| Memória | 512 MiB |
| Duração estimada | 15 minutos |
| Frequência | Uma execução a cada 3 meses |
| Execuções anuais | 4 |
| Modelo de cobrança | Por tempo de execução |
| Instâncias permanentes | Não necessárias |

A configuração de 1 vCPU e 512 MiB será utilizada como referência inicial, devendo ser validada por testes de desempenho e consumo de memória.

### Funcionamento proposto

1. Uma solicitação ou evento inicia o processamento.
2. O Cloud Run Jobs inicia o contêiner do worker.
3. O worker realiza a coleta e o processamento dos dados.
4. Os dados são validados e normalizados.
5. Os resultados são armazenados no PostgreSQL.
6. A execução é finalizada e os recursos computacionais são liberados.

Esse modelo evita manter uma instância permanentemente ativa para executar uma tarefa que ocorre apenas trimestralmente.

### Estimativa de custo por execução

Considerando 15 minutos de execução, equivalentes a 900 segundos:

**CPU:**

```text
900 segundos × 1 vCPU × US$ 0,000018
= US$ 0,0162
```

**Memória:**

```text
900 segundos × 0,5 GiB × US$ 0,000002
= US$ 0,0009
```

**Custo bruto estimado por execução:**

```text
US$ 0,0162 + US$ 0,0009
= US$ 0,0171
```

### Projeção anual

| Período | Execuções | Custo bruto |
|---|---:|---:|
| 3 meses | 1 | US$ 0,0171 |
| 6 meses | 2 | US$ 0,0342 |
| 9 meses | 3 | US$ 0,0513 |
| 12 meses | 4 | US$ 0,0684 |

O custo bruto anual estimado é de aproximadamente US$ 0,07.

### Aplicação da franquia gratuita

O Cloud Run Jobs possui uma franquia mensal de:

| Recurso | Franquia mensal |
|---|---:|
| CPU | 240.000 vCPU-segundos |
| Memória | 450.000 GiB-segundos |

Uma execução trimestral consome aproximadamente:

- 900 vCPU-segundos.
- 450 GiB-segundos.

Esse consumo representa uma pequena parcela da franquia mensal.

Consequentemente, considerando que a conta de faturamento ainda possua créditos disponíveis, o custo efetivo esperado do worker será de US$ 0,00.

Caso a franquia tenha sido consumida por outros projetos ou serviços da mesma conta, será aplicado o custo correspondente ao consumo excedente.

### Benefício financeiro

A utilização do Cloud Run Jobs permite executar o processamento somente quando necessário, evitando manter recursos computacionais ligados durante os intervalos entre as execuções.

Essa estratégia é adequada ao perfil operacional informado para o EnerSight, no qual o processamento principal ocorre trimestralmente.

Fonte oficial: https://cloud.google.com/run/pricing

## Fase 6 — Migração do CI/CD

**Objetivo:** substituir o deploy atual por SSH e envio de JAR por publicação de imagens de contêiner.

### Processo atual

```text
GitHub Actions
     |
     v
Build Maven
     |
     v
Geração do JAR
     |
     v
Transferência SSH
     |
     v
EC2
     |
     v
Systemd
```

### Processo proposto

```text
GitHub - release
     |
     v
GitHub Actions
     |
     +--> Testes
     |
     +--> SonarCloud
     |
     +--> Build Docker
     |
     v
Artifact Registry
     |
     v
Cloud Run
     |
     +--> Atualização da API
     |
     +--> Atualização do Worker
     |
     v
Health Check
     |
     v
Deploy concluído
```

O pipeline continuará sendo iniciado somente após o merge na branch `release`.

A autenticação com o Google Cloud deverá utilizar Workload Identity Federation, evitando a necessidade de manter uma chave privada permanente de serviço no GitHub.

**Resultado esperado:**

- Deploy automatizado.
- Artefatos versionados.
- Publicação reproduzível.
- Menor dependência de administração manual de servidores.

## Fase 7 — Homologação e validação

**Objetivo:** garantir que o novo ambiente tenha comportamento equivalente ao atual.

Testes necessários:

- Autenticação e autorização.
- Cadastro e gerenciamento de usuários.
- Conexão com PostgreSQL.
- Consultas DEC e FEC.
- Ranking de distribuidoras.
- Filtros de mapas.
- Consultas PostGIS.
- Processamento do worker.
- Coleta de dados ANEEL.
- Logs e rastreabilidade.
- Testes de carga.
- Testes de escalabilidade.
- Testes de falha e recuperação.

**Resultado esperado:**

- Aplicação validada.
- Dados consistentes.
- Fluxos principais aprovados.

## Fase 8 — Virada de produção

**Objetivo:** direcionar a utilização do EnerSight para a nova infraestrutura.

Atividades:

1. Realizar backup final.
2. Estabelecer janela de migração.
3. Suspender gravações no ambiente antigo durante a sincronização final.
4. Atualizar a base de dados de destino.
5. Atualizar as variáveis de ambiente.
6. Publicar a versão final.
7. Redirecionar o tráfego.
8. Executar testes de produção.
9. Monitorar logs e métricas.
10. Manter a EC2 disponível durante o período de contingência.

**Resultado esperado:**

- Novo ambiente operando.
- Dados consistentes.
- Capacidade de retorno ao ambiente anterior durante a transição.

## Fase 9 — Encerramento da infraestrutura anterior

**Objetivo:** eliminar custos desnecessários após a homologação definitiva.

Atividades:

1. Confirmar estabilidade do novo ambiente.
2. Conferir a integridade dos dados.
3. Validar backups.
4. Registrar o último estado da infraestrutura anterior.
5. Encerrar a EC2.
6. Revisar volumes EBS.
7. Verificar endereços IPv4 e demais recursos faturáveis.
8. Conferir a fatura posterior ao encerramento.

**Resultado esperado:**

- Encerramento da infraestrutura antiga.
- Redução da cobrança recorrente.
- Documentação da nova arquitetura.

---

# 8. Análise estratégica do Jira

## 8.1. Justificativa da escolha inicial

O Jira foi escolhido inicialmente porque a equipe já possuía familiaridade com a ferramenta.

Essa decisão apresentava vantagens operacionais:

- Redução do tempo de adaptação.
- Facilidade no planejamento de sprints.
- Organização do backlog.
- Definição de prioridades.
- Acompanhamento das tarefas.
- Registro de responsáveis e estimativas.
- Integração com o fluxo de desenvolvimento.

A escolha foi coerente com a necessidade de iniciar o desenvolvimento sem adicionar uma curva de aprendizagem desnecessária.

Entretanto, a revisão atual demonstrou que a equipe possui apenas entre 1 e 5 usuários e utiliza o plano Free.

## 8.2. Custo atual do Jira

O plano Jira Free permite até 10 usuários e oferece recursos de backlog, quadros Scrum e Kanban, relatórios e automações limitadas. Também possui 2 GB de armazenamento.

Como a equipe está dentro do limite, o custo atual de licença é:

| Indicador | Valor |
|---|---:|
| Usuários | 1–5 |
| Plano | Free |
| Limite do plano | 10 usuários |
| Custo mensal | US$ 0 |
| Custo anual | US$ 0 |

Fonte oficial: https://www.atlassian.com/software/jira/pricing

**Conclusão:** o Jira não representa um custo financeiro atual para o EnerSight.

Portanto, não se recomenda uma migração imediata apenas para reduzir despesas.

## 8.3. Alternativas analisadas

### GitHub Projects

O GitHub Projects é uma alternativa diretamente integrada ao ambiente utilizado pelo EnerSight.

O GitHub Free inclui Issues e Projects em repositórios públicos e privados, sem custo de licença.

Principais funcionalidades:

- Gestão de Issues.
- Quadros Kanban.
- Visualização em tabela.
- Roadmaps.
- Campos personalizados.
- Iterações para organização de ciclos.
- Integração com Pull Requests.
- Integração com commits e branches.

Fonte oficial: https://github.com/pricing

**Vantagem:** tarefas e desenvolvimento ficam centralizados no mesmo ambiente.

**Limitação:** a equipe precisa adaptar a estrutura de gestão e verificar se os recursos de workflow e relatórios atendem às necessidades do projeto.

### Plane

O Plane oferece uma experiência de gerenciamento de trabalho semelhante à proposta do Jira.

O plano Cloud Free permite até 12 usuários e disponibiliza projetos, tarefas, ciclos e estimativas.

Também possui um importador de Jira, facilitando a migração de dados.

Fonte oficial: https://plane.so/pricing

**Vantagem:** experiência mais próxima do gerenciamento de sprints já utilizado pela equipe.

**Limitação:** recursos avançados podem exigir plano pago. A versão self-hosted também exigiria infraestrutura própria.

## 8.4. Comparação financeira

| Ferramenta | Plano considerado | Custo mensal |
|---|---|---:|
| Jira | Free | US$ 0 |
| GitHub Projects | GitHub Free | US$ 0 |
| Plane | Cloud Free | US$ 0 |

A substituição do Jira por qualquer uma dessas alternativas não produziria economia imediata, pois a ferramenta atual já possui custo de licença zero.

## 8.5. Estratégia recomendada para a gestão

A recomendação é manter o Jira Free durante a fase atual do EnerSight.

Uma eventual migração para GitHub Projects poderá ser realizada caso a equipe decida centralizar a gestão e o desenvolvimento na mesma plataforma.

O Plane deverá permanecer como alternativa para o caso de a equipe preferir uma interface mais próxima do Jira.

A prioridade financeira não será migrar uma ferramenta que já está sendo utilizada gratuitamente, mas garantir que o crescimento futuro não exija uma licença paga sem necessidade.

---

# 9. Comparativo financeiro consolidado

A tabela abaixo reúne os principais custos recorrentes identificados.

| Componente | Situação atual | Estratégia proposta |
|---|---:|---:|
| Hospedagem da API | Incluída na projeção AWS de US$ 30 | Cloud Run sob demanda |
| Banco de dados | Externo à EC2 | Supabase Pro |
| Worker | Estrutura vinculada à arquitetura atual | Cloud Run Jobs |
| Gestão | Jira Free | Jira Free ou GitHub Projects |
| Licença Jira | US$ 0 | US$ 0 |
| **Custo mensal de referência** | **US$ 30** | **US$ 25** |

## 9.1. Projeção anual

| Indicador | AWS atual | Nova arquitetura |
|---|---:|---:|
| Custo mensal | US$ 30 | US$ 25 |
| Custo em 3 meses | US$ 90 | US$ 75 |
| Custo em 6 meses | US$ 180 | US$ 150 |
| Custo em 12 meses | US$ 360 | US$ 300 |
| Licença de gestão | US$ 0 | US$ 0 |
| **Economia anual projetada** | — | **US$ 60** |

Os valores da nova arquitetura representam um cenário-base, com banco Supabase Pro em computação Micro e uso do Cloud Run dentro das franquias aplicáveis.

O custo poderá ser superior caso o banco necessite de computação Small, o disco ultrapasse o limite incluído ou a API exceda as franquias do Cloud Run.

---

# 10. Riscos e controles da estratégia

| Risco | Impacto | Estratégia de mitigação |
|---|---|---|
| Banco próximo de 8 GB | Custo adicional de armazenamento | Medir espaço real e prever crescimento |
| Computação Micro insuficiente | Lentidão em consultas | Benchmark e ajuste de recursos |
| Inicialização a frio da API | Aumento de latência na primeira requisição | Testes e configuração de instâncias mínimas quando necessário |
| Excesso de conexões JDBC | Indisponibilidade do banco | Limitar pool de conexões e instâncias máximas |
| Falha na migração | Perda ou inconsistência de dados | Backup e homologação antes da virada |
| Worker executado duplicadamente | Dados duplicados | Idempotência e controle de execução |
| Cobrança acima do previsto | Aumento de custo | Alertas de orçamento e monitoramento |
| Dependência de provedor | Impacto operacional | Backups exportáveis e documentação de recuperação |
| Falha na publicação | Indisponibilidade | Versionamento de imagens e rollback |

---

# 11. Indicadores de acompanhamento

Após a migração, a equipe deverá acompanhar indicadores para verificar se a nova arquitetura está cumprindo seus objetivos.

| Indicador | Objetivo |
|---|---|
| Custo mensal de hospedagem | Acompanhar a despesa recorrente |
| Consumo de CPU | Identificar necessidade de recursos |
| Uso de memória | Evitar limitações da JVM e do banco |
| Tempo de resposta da API | Avaliar experiência dos usuários |
| Tempo de execução do worker | Avaliar eficiência do processamento |
| Taxa de falha dos Jobs | Identificar problemas nas rotinas |
| Conexões simultâneas ao banco | Evitar esgotamento do PostgreSQL |
| Crescimento do banco | Antecipar necessidade de armazenamento |
| Sucesso dos deploys | Acompanhar estabilidade de publicação |
| Tempo de recuperação | Avaliar capacidade de retorno após falhas |

A revisão de custos deverá ocorrer mensalmente, utilizando os relatórios de cobrança dos provedores.

---

# 12. Cronograma de implementação sugerido

| Etapa | Entrega | Critério de conclusão |
|---|---|---|
| 1 | Auditoria AWS e banco | Custos e tamanho do banco identificados |
| 2 | Dockerização da API e worker | Imagens reproduzíveis |
| 3 | Ambiente Cloud Run | Serviço de homologação ativo |
| 4 | Banco Supabase | PostGIS e dados validados |
| 5 | Worker Jobs | Processamento validado |
| 6 | Novo CI/CD | Publicação automatizada |
| 7 | Testes de homologação | Fluxos principais aprovados |
| 8 | Migração de produção | Aplicação operando no novo ambiente |
| 9 | Encerramento EC2 | Recursos antigos desativados |

O encerramento da EC2 só deverá ocorrer após validação funcional, integridade dos dados, conferência de backups e aprovação da nova infraestrutura.

---

# 13. Decisão técnica recomendada

Com base na arquitetura existente, nos custos observados e no perfil de execução dos componentes, a recomendação é:

| Decisão | Estratégia |
|---|---|
| Hospedagem da API | Migrar para Google Cloud Run |
| Execução do worker | Utilizar Cloud Run Jobs |
| Banco de dados | Avaliar Supabase Pro com PostGIS |
| Computação inicial do banco | Micro, sujeita a benchmark |
| CI/CD | GitHub Actions + Artifact Registry + Workload Identity Federation |
| Gestão de tarefas | Manter Jira Free |
| Alternativa de gestão | GitHub Projects |
| Encerramento da EC2 | Após homologação e migração definitiva |

A alternativa recomendada para migração é a combinação **Google Cloud Run + Supabase Pro**, com custo-base estimado em US$ 25 mensais, desde que o banco caiba adequadamente na configuração incluída e o consumo da API e dos Jobs permaneça dentro das franquias aplicáveis.

Essa combinação representa o menor cenário de custo que identificamos entre as opções avaliadas e que atende, em princípio, ao padrão de aplicação e armazenamento informado.

Entretanto, caso o banco exija uma configuração maior, a projeção poderá subir para aproximadamente US$ 30 mensais. Nesse cenário, a economia financeira direta desaparece, mas ainda podem existir ganhos operacionais pela redução da administração de servidores e pela execução sob demanda.

Em relação ao Jira, a decisão é manter o plano gratuito, pois não existe custo de licença a ser reduzido. O GitHub Projects será a alternativa de migração de menor custo caso a equipe decida consolidar a gestão no GitHub.

---

# 14. Conclusão executiva

A primeira implantação do EnerSight priorizou velocidade de entrega e familiaridade tecnológica. Após a utilização inicial, tornou-se necessário rever o modelo de infraestrutura para adequá-lo ao perfil de processamento e à expectativa de crescimento da aplicação.

A análise identificou que a utilização de uma máquina virtual permanentemente ligada não é necessariamente o modelo mais eficiente para uma API com tráfego variável e um worker acionado sob demanda. Também foi identificada uma dependência operacional do banco de dados, que atualmente permanece em uma máquina externa à infraestrutura principal.

A estratégia proposta busca corrigir esses pontos por meio de uma arquitetura baseada em contêineres gerenciados, processamento sob demanda e banco PostgreSQL gerenciado.

O Google Cloud Run foi selecionado como principal candidato para executar a API e o worker, enquanto o Supabase Pro foi selecionado para avaliação como serviço de banco PostgreSQL/PostGIS.

O cenário-base apresenta custo recorrente estimado de US$ 25 mensais, comparado à projeção de US$ 30 mensais da infraestrutura atual. Mantendo as premissas utilizadas, a economia potencial em doze meses seria de aproximadamente US$ 60.

A gestão do desenvolvimento permanecerá no Jira Free, pois a equipe atual está dentro do limite de usuários e não possui despesa com licenças. O GitHub Projects será mantido como alternativa gratuita caso seja necessário unificar a gestão de tarefas e o versionamento.

A decisão final de migração deverá ocorrer somente após a validação do tamanho real do banco, do desempenho da computação Micro, do consumo regional do Cloud Run e da compatibilidade dos componentes.

O resultado esperado é uma infraestrutura mais adequada ao comportamento do EnerSight, com menor necessidade de administração manual, capacidade de acompanhar a demanda e custos mais previsíveis.

---

# 15. Referências oficiais

## Infraestrutura e execução

- [Google Cloud Run — Pricing](https://cloud.google.com/run/pricing)
- [Google Cloud Run — Documentation](https://cloud.google.com/run/docs)
- [Google Cloud Run Jobs — Documentation](https://cloud.google.com/run/docs/create-jobs)
- [Azure Container Apps — Pricing](https://azure.microsoft.com/pricing/details/container-apps/)
- [Railway — Pricing](https://railway.com/pricing)
- [Render — Pricing](https://render.com/pricing)

## Banco de dados

- [Supabase — Pricing](https://supabase.com/pricing)
- [Supabase — Compute Usage](https://supabase.com/docs/guides/platform/manage-your-usage/compute)
- [Supabase — Database Disk Usage](https://supabase.com/docs/guides/platform/manage-your-usage/disk-size)
- [Supabase — PostGIS](https://supabase.com/docs/guides/database/extensions/postgis)

## Gestão de desenvolvimento

- [Atlassian — Jira Pricing](https://www.atlassian.com/software/jira/pricing)
- [Atlassian — Free Plans](https://www.atlassian.com/br/software/free)
- [GitHub — Pricing](https://github.com/pricing)
- [Plane — Pricing](https://plane.so/pricing)
- [Plane — Billing and Plans](https://docs.plane.so/workspaces-and-users/billing-and-plans)

---

# 16. Observação para aprovação financeira

Os valores apresentados são estimativas de planejamento baseadas no consumo AWS informado e nos preços públicos consultados em novembro de 2026.

Antes da autorização de migração, deverão ser confirmados:

- O detalhamento da fatura AWS.
- O tamanho efetivo do banco.
- A configuração necessária do Supabase.
- A simulação do Cloud Run na região escolhida.
- O consumo esperado de processamento e transferência.
- Os custos pontuais de migração, homologação e transição.

A migração também possui custo pontual de execução, que não está incluído nos valores recorrentes apresentados.

A aprovação definitiva deverá ocorrer somente após a conclusão da prova de conceito e a validação técnica e financeira da nova arquitetura.

