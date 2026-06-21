# EV ChargeOps — Sprint 1: Pesquisa e Documentação

**Equipe:** Cereto Tech1
**Integrantes (RM):**
- Denis Urbano Cereto — RM 569187
- [Nome do(s) demais integrante(s)] — RM [000000]

**Desafio:** Enterprise Challenge 2026 — GoodWe / FIAP
**Sprint:** 01 — Pesquisa e documentação
**Prazo de entrega:** 21/06/2026

---

## 1. Descrição do Problema e Contexto do Desafio

A GoodWe é uma das maiores fabricantes globais de inversores e sistemas de armazenamento de energia, com presença em mais de 100 países e mais de 100 GW de capacidade instalada acumulada. No Brasil, mantém parceria com a FIAP através do Energy Innovation Lab (Unidade Aclimação), onde opera um carregador de veículos elétricos modelo **HCA G2** instalado no estacionamento L1.

O crescimento da frota elétrica brasileira é acelerado: segundo a ABVE, em 2025 foram vendidos 223.912 veículos eletrificados (recorde anual), e em 2026 o ritmo se intensificou — apenas em abril foram emplacados 38.516 veículos eletrificados, equivalente a 16,2% de todas as vendas de automóveis leves no país. Entre janeiro de 2012 e março de 2026, 705.648 modelos híbridos ou elétricos foram emplacados no Brasil.

Esse crescimento expõe um problema operacional concreto: infraestruturas de recarga **compartilhada** — condomínios residenciais, edifícios corporativos, campi universitários — não possuem mecanismos integrados para estruturar sessões por usuário, calcular consumo individual, aplicar rateio justo e oferecer uma experiência digital clara para moradores e gestores. Hoje, a maior parte das soluções do mercado resolve apenas a ponta do hardware (o carregador em si) ou a ponta do app de monitoramento pessoal, mas não a camada de **gestão multiusuário e faturamento** que um ambiente compartilhado exige.

O **EV ChargeOps** propõe transformar os dados gerados em cada sessão de recarga — duração, energia entregue (kWh), horário, frequência, picos e ociosidade — em uma base de inteligência operacional, com IA como motor lógico para detecção de anomalias, previsão de consumo e segmentação de perfis de uso, sustentando um modelo de rateio justo e auditável.

---

## 2. Frente 1 — Contexto e Problema

### 2.1 Infraestruturas de recarga compartilhada: desafios operacionais

Recarga compartilhada é qualquer infraestrutura de carregamento de EV usada por múltiplos usuários não-exclusivos, normalmente sob gestão de um condomínio, administradora de estacionamento ou instituição. Os principais desafios identificados:

- **Atribuição de consumo por usuário**: um único circuito ou medidor de origem atende várias vagas/usuários, dificultando saber "quem consumiu o quê".
- **Rateio justo**: dividir o custo de forma proporcional ao uso real, e não igualmente entre todos os condôminos (o que penaliza quem não tem EV).
- **Gestão de fila e prioridade**: poucos pontos de recarga para muitos usuários potenciais, exigindo agendamento ou rodízio.
- **Conformidade regulatória**: comunicação à distribuidora, uso de protocolos abertos quando o equipamento não é de uso exclusivo privado (ver Frente 2).
- **Experiência digital**: moradores e gestores não têm visibilidade simples sobre custo, histórico e disponibilidade.
- **Capacidade elétrica do prédio**: a infraestrutura elétrica do condomínio/edifício muitas vezes não foi dimensionada para múltiplos carregadores simultâneos, exigindo balanceamento de carga.

### 2.2 Como funciona uma sessão de recarga (visão técnica)

1. **Conexão física**: o usuário conecta o veículo ao carregador (cabo Type 2, no caso do HCA G2).
2. **Autenticação**: a sessão é iniciada por RFID (cartão), aplicativo (APP startup) ou automaticamente ao plugar o conector — autenticação necessária para vincular a sessão a um usuário/unidade.
3. **Negociação de potência**: o carregador e o veículo negociam a corrente/potência disponível (depende da capacidade do circuito e de eventual balanceamento dinâmico de carga).
4. **Entrega de energia**: o carregador fornece energia (AC) ao veículo, monitorando continuamente potência instantânea, tensão e corrente.
5. **Telemetria em tempo real**: dados de status, potência, energia acumulada (kWh) e eventos (início, interrupção, erro) são gerados continuamente e podem ser capturados via as interfaces do equipamento (RS-485, LAN, Wi-Fi, Bluetooth — ver Frente 2) e enviados à nuvem do fabricante (GoodWe SEMS).
6. **Encerramento**: a sessão termina quando o veículo desconecta, atinge 100% de carga, o usuário interrompe manualmente ou ocorre uma falha/timeout.
7. **Dados gerados por sessão**: ID de sessão, ID do usuário/cartão RFID, timestamp de início e fim, duração, energia entregue (kWh), potência média/pico, e eventuais eventos de erro ou interrupção.

Esses dados são a matéria-prima do EV ChargeOps: cada sessão estruturada alimenta o motor de rateio e os modelos de IA.

### 2.3 Modelos de negócio para recarga compartilhada

| Modelo | Como funciona | Quando faz sentido |
|---|---|---|
| Recarga gratuita | Custo embutido na taxa condominial/aluguel, sem cobrança individual | Baixa adesão de EVs, valor simbólico de amenidade |
| Cobrança por kWh | Mede e cobra exatamente a energia consumida por sessão | Modelo mais justo e mais citado como referência de mercado para condomínios |
| Cobrança por tempo | Cobra pelo tempo de conexão, independente da energia entregue | Comum quando não há medição individual de energia, mas penaliza carros que carregam mais lento |
| Assinatura mensal | Valor fixo mensal (com ou sem reembolso de energia) que cobre infraestrutura e suporte | Uso previsível, facilita orçamento do usuário |
| Rateio condominial proporcional | Custo total da energia é dividido entre usuários ativos, proporcional ao consumo medido de cada um | Quando não há tarifa própria de recarga e o custo é absorvido pela conta de energia comum do condomínio |

O EV ChargeOps adota como base a **cobrança por kWh medido**, com fallback de rateio proporcional para casos excepcionais (detalhado na Frente 3).

### 2.4 Opção de aprofundamento escolhida — A) Análise de mercado

| Solução | Problema que resolve | Funcionalidades principais | Modelo de negócio | Limitações |
|---|---|---|---|---|
| **Zaptec** (Noruega) | Gestão de energia e balanceamento de carga para múltiplos carregadores em um único circuito | Balanceamento dinâmico de fases, suporta ~50 veículos em um circuito de 63A (Zaptec Pro), gestão de usuários, app de monitoramento | Venda de hardware + plataforma de gestão (B2B para operadores/condomínios) | Forte em hardware e balanceamento elétrico, mas não é um produto de faturamento/rateio completo nem foi pensado para o contexto regulatório brasileiro |
| **Wallbox Pulsar Plus** | Carregamento residencial/condominial inteligente com app próprio | Conectividade Wi-Fi/Bluetooth, power sharing entre 2 unidades, integração com Alexa/Google Assistant, proteção NEMA Type 4 (uso externo) | Venda de hardware + assinatura de app (myWallbox) | Power sharing limitado a poucas unidades por circuito; não tem motor de rateio multiusuário robusto para condomínios grandes |
| **ChargePoint** | Rede de carregadores públicos/comerciais com monitoramento remoto | App com monitoramento remoto, integração com Alexa, exige circuito dedicado por carregador | Venda/locação de hardware + taxas de rede de carregamento (B2B e B2C) | Maior pegada em carregamento público/comercial do que em rateio fino para uso compartilhado residencial; circuito dedicado aumenta custo de instalação em prédios |
| **Neocharge** | Software de gestão de carregamento inteligente compatível com chargers de terceiros | Compatível com 90%+ dos EVs norte-americanos, funciona sobre Wallbox, ChargePoint e outros chargers já instalados | Software como camada de gestão sobre hardware de terceiros (modelo "agnóstico de hardware") | Foco no mercado norte-americano residencial; não endereça rateio condominial nem conformidade ANEEL |
| **Copel Telecom EV** (Brasil) | Rede de eletropostos públicos/semipúblicos no Paraná | Estações de recarga ultrarrápida operadas pela concessionária/sua subsidiária de telecom | Operação de rede pública de recarga (modelo utility/concessionária) | Foco em recarga pública avulsa, não em gestão de rateio multiusuário dentro de um condomínio ou edifício corporativo |

**Análise própria da equipe:** as soluções internacionais (Zaptec, Wallbox, ChargePoint) resolvem bem o problema de hardware inteligente e balanceamento elétrico, mas tratam o "usuário" como proprietário único do carregador — não como um entre vários moradores compartilhando o mesmo ponto, com necessidade de rateio auditável e fatura individual. Soluções brasileiras como a Copel Telecom EV atacam o problema de recarga pública, não o de gestão condominial. **O espaço em que o EV ChargeOps se diferencia é justamente a camada de software que transforma sessões de um carregador físico (como o GoodWe HCA G2) em rateio justo e fatura individual dentro de uma infraestrutura compartilhada** — um nicho ainda mal coberto pelos players mapeados.

---

## 3. Frente 2 — Base Regulatória e Técnica

### 3.1 Resolução Normativa ANEEL nº 1.000/2021

A RN 1.000/2021 consolidou cerca de 61 normas da ANEEL e reúne direitos e deveres do consumidor de energia elétrica, incluindo, no Capítulo V, as regras sobre estações de recarga de veículos elétricos. Pontos centrais para o EV ChargeOps:

- **Exploração comercial liberada**: qualquer pessoa física ou jurídica pode comercializar energia para recarga de veículos elétricos, sem necessidade de autorização específica da ANEEL.
- **Comunicação prévia à distribuidora**: toda instalação de estação de recarga deve ser previamente comunicada à distribuidora local (art. 550), permitindo que a concessionária avalie impacto na rede.
- **Padrões técnicos**: os equipamentos devem seguir normas técnicas e de segurança da ABNT e demais entidades competentes.
- **Protocolos abertos para uso não exclusivo**: equipamentos que não são de uso exclusivo privado (ou seja, atendem múltiplos usuários, como é o caso de recarga compartilhada em condomínios) devem utilizar protocolos abertos de comunicação — o que reforça a escolha de uma arquitetura baseada em interfaces padronizadas (LAN/Wi-Fi, RFID) em vez de protocolos proprietários fechados.
- **Não impacto tarifário**: a regulação busca evitar que o custo da recarga seja socializado nas tarifas gerais de energia quando prestada por terceiros.

**Implicação para o projeto**: o EV ChargeOps deve (i) garantir que a instalação do carregador no Energy Innovation Lab tenha sido comunicada à distribuidora, e (ii) adotar, sempre que possível, integrações via APIs e protocolos documentados (como a API SEMS da GoodWe), evitando lock-in proprietário incompatível com a exigência de abertura.

### 3.2 Carregador GoodWe HCA G2 — interfaces de conectividade

O HCA G2 está disponível em versões monofásicas (7 kW) e trifásicas (11/22 kW), com IP66 (uso interno/externo) e proteção residual integrada (AC 30 mA + DC 6 mA). Suas interfaces de comunicação:

| Interface | Função | Uso na plataforma |
|---|---|---|
| **RS-485** (2 portas) | Comunicação com inversores fotovoltaicos GoodWe ou medidores MID | Permite integrar a recarga com geração solar local e medição independente de energia entregue |
| **LAN** | Conexão cabeada ao roteador/rede local | Canal mais estável para envio de telemetria de sessão à nuvem SEMS |
| **Wi-Fi** | Conexão sem fio à rede local | Alternativa à LAN em instalações sem cabeamento de rede |
| **Bluetooth** | Pareamento de curto alcance com app móvel | Configuração inicial do equipamento e diagnóstico local |
| **RFID** | Autenticação de início de sessão via cartão | Vincula cada sessão a um usuário/cartão específico — base para o rateio individual |

A combinação RFID (identificação do usuário) + LAN/Wi-Fi (transporte de telemetria) é o que torna viável, tecnicamente, vincular cada sessão de recarga a uma unidade/usuário específico — pré-requisito direto do modelo de rateio do EV ChargeOps.

### 3.3 Opção de aprofundamento escolhida — B) Exploração da API GoodWe (SEMS Portal)

A documentação pública e completa da API SEMS não é aberta ao público em geral — o acesso pleno requer contato com o time GoodWe/parceria técnica. Com base no que está documentado publicamente e em integrações de terceiros (ex.: comunidade Home Assistant), foi possível mapear:

- **Três famílias de API**: OpenAPI (dados de negócio já processados pelo SEMS), Real-Time Data Monitoring API (dados brutos do equipamento, em tempo real) e Batch Remote Control Interface (comandos remotos em lote).
- **Autenticação**: endpoint `CrossLogin` (`POST /api/v1/Common/CrossLogin`) retorna um token usado nas chamadas subsequentes.
- **Dados de estação/inversor**: `GetMonitorDetailByPowerstationId` retorna detalhes da power station associada (inversores, baterias).
- **Dados específicos do carregador EV**: endpoint de detalhe do carregador (`EvChargerDetail`, parametrizado por `stationId`) expõe status da sessão, potência e energia entregue.
- **Formato**: respostas em JSON, compatíveis com consumo direto por um backend (ex.: serviço de ingestão do EV ChargeOps fazendo polling periódico ou recebendo webhooks, quando disponíveis).

**Como alimentaria o EV ChargeOps**: um serviço de ingestão consultaria periodicamente (ou receberia eventos) da API SEMS os dados de status/energia/eventos de sessão do carregador HCA G2 do Energy Innovation Lab, normalizando-os no esquema interno de "sessão" da plataforma (ver Frente 3, seção 4.3) para alimentar o motor de rateio e os modelos de IA.

**Limitação identificada**: a ausência de documentação pública completa é um risco real de projeto — a equipe precisará, na sprint 02, formalizar contato com a GoodWe (via FIAP/Energy Innovation Lab) para obter credenciais e especificação completa dos endpoints antes de implementar a integração real.

---

## 4. Frente 3 — Arquitetura e IA

### 4.1 Camadas da plataforma

```
┌────────────────────────────────────────────┐
│  CAMADA DE APRESENTAÇÃO                     │
│  Dashboard do Gestor (web) | App do Morador │
└───────────────────▲──────────────────────────┘
                    │ API REST/HTTPS
┌───────────────────┴──────────────────────────┐
│  CAMADA DE APLICAÇÃO                          │
│  Session Service | Rateio Engine | AI Engine  │
│  (anomalias, previsão, clustering) | Billing  │
│  Banco de dados (sessões, usuários, faturas)  │
└───────────────────▲──────────────────────────┘
                    │ API SEMS (JSON) / polling ou webhook
┌───────────────────┴──────────────────────────┐
│  CAMADA DE CONECTIVIDADE                      │
│  LAN / Wi-Fi (telemetria) | RS-485 (medição)  │
│  Bluetooth (config local) | Nuvem GoodWe SEMS │
└───────────────────▲──────────────────────────┘
                    │
┌───────────────────┴──────────────────────────┐
│  CAMADA FÍSICA                                │
│  Carregador GoodWe HCA G2 | Cartão RFID | EV  │
└────────────────────────────────────────────────┘
```

Ver também o diagrama em `architecture-diagram.svg` (referenciado na seção 4.5).

- **Física**: o carregador HCA G2, o veículo e o cartão RFID — onde a sessão de recarga ocorre fisicamente.
- **Conectividade**: as interfaces do carregador (RS-485, LAN, Wi-Fi, Bluetooth) e a nuvem GoodWe SEMS, que transportam a telemetria da sessão até a internet.
- **Aplicação**: o backend do EV ChargeOps — serviço de ingestão/normalização de sessões, motor de rateio, motor de IA e serviço de faturamento, com seu banco de dados.
- **Apresentação**: as interfaces voltadas ao usuário final — dashboard do gestor (visão consolidada, configuração de regras de rateio, relatórios) e app/portal do morador (histórico de sessões, fatura, saldo).

### 4.2 Fluxo de dados: da sessão de recarga até a fatura

1. Sessão é iniciada no carregador (autenticação RFID vincula a sessão a um usuário/unidade).
2. Telemetria (potência, kWh acumulado, status) é enviada via LAN/Wi-Fi à nuvem GoodWe SEMS.
3. O serviço de ingestão do EV ChargeOps consulta a API SEMS (polling periódico, ou webhook quando disponível) e recebe os dados em JSON.
4. O **Session Service** normaliza os dados no esquema interno (sessão → usuário → unidade) e persiste no banco.
5. O **AI Engine** processa cada sessão (ou lotes) em paralelo:
   - **Detecção de anomalias** classifica a sessão como normal ou suspeita (ex.: queda abrupta de potência, sessão com kWh zerado mas duração longa).
   - **Previsão de consumo** atualiza o modelo de demanda futura por unidade/condomínio.
6. O **Rateio Engine** aplica as regras de cobrança (seção 4.3) sobre as sessões do período, gerando o valor devido por usuário/unidade.
7. O **Billing Service** consolida as sessões do ciclo em uma fatura e a disponibiliza na camada de apresentação.
8. O morador e o gestor visualizam o histórico, a fatura e os alertas (incluindo os gerados pela IA) na camada de apresentação.

**Onde a IA entra**: não é uma camada decorativa de relatório — ela atua *dentro* do fluxo, antes do rateio (validando que a sessão é legítima antes de cobrar por ela) e depois do rateio (prevendo demanda futura e segmentando perfis para ações do gestor).

### 4.3 Modelo de rateio proposto

**Princípio**: cobrança por energia efetivamente consumida (kWh medido), com regras explícitas para os casos excepcionais.

**Variáveis usadas:**
- `kwh_sessao`: energia entregue na sessão (vinda da telemetria do carregador).
- `tarifa_vigente`: tarifa de energia aplicada (residencial/comercial + tributos, definida pelo condomínio/gestor, podendo refletir a tarifa da distribuidora local).
- `taxa_manutencao_fixa`: valor fixo mensal rateado apenas entre usuários **ativos** no mês (que tiveram ao menos uma sessão), cobrindo custo de manutenção/operação do carregador.
- `unidade_id`: identificador da unidade (apartamento/sala), usado para agregar sessões de mais de um veículo da mesma unidade.

**Cálculo da fatura individual (por ciclo):**

```
fatura_unidade = Σ(kwh_sessao × tarifa_vigente) [todas as sessões da unidade no ciclo]
              + taxa_manutencao_fixa (apenas se a unidade teve ≥ 1 sessão no ciclo)
```

**Tratamento de casos excepcionais:**

| Caso | Regra aplicada |
|---|---|
| Sessão interrompida (corte de energia, erro de equipamento) | Cobra-se apenas o `kwh_sessao` efetivamente entregue até a interrupção; sessões com kWh = 0 e duração > limiar são marcadas como anômalas e não geram cobrança até revisão do gestor |
| Usuário sem nenhuma sessão no mês | Não paga `taxa_manutencao_fixa` nem qualquer valor de energia — rateio é proporcional apenas entre quem usou |
| Duas ou mais sessões/veículos na mesma unidade | Todas as sessões são agregadas por `unidade_id`; a fatura é única por unidade, não por veículo |
| Sessão com consumo muito acima do padrão histórico da unidade | Sinalizada pelo módulo de detecção de anomalias para revisão manual antes da cobrança (evita repassar erro de medição ou uso indevido) |

**Justificativa**: cobrar por kWh medido (em vez de tempo ou taxa fixa) é o modelo mais alinhado ao princípo de causalidade de custo — quem consome mais, paga mais — e é o modelo mais citado como referência em condomínios brasileiros que já adotaram wallboxes inteligentes. A taxa de manutenção fixa cobre o custo de operação do equipamento sem penalizar quem não usa.

### 4.4 Opção de aprofundamento escolhida — B) Papel da IA na solução

| Abordagem | Problema que resolve | Técnica | Dados necessários | Impacto esperado |
|---|---|---|---|---|
| **Detecção de anomalias** | Identificar sessões inválidas, fraudulentas ou com falha de medição antes de gerar cobrança | Métodos estatísticos (z-score) ou modelos não supervisionados (Isolation Forest) sobre duração, kWh e potência média da sessão | Histórico de sessões (duração, kWh, potência, horário) por usuário/equipamento | Reduz erro de faturamento e aumenta confiança no rateio — é o componente mais crítico para a credibilidade do produto |
| **Previsão de consumo** | Estimar a demanda futura de energia por unidade/condomínio para planejamento de capacidade e tarifas | Regressão (linear/árvore) ou modelos de série temporal (ex.: Prophet, ARIMA) sobre o histórico de kWh por período | Série histórica de consumo agregado por unidade e por período (dia/semana) | Permite ao gestor planejar expansão de pontos de recarga e negociar tarifas com a distribuidora com base em dados, não em estimativa |
| **Clustering de perfis de uso** *(complementar)* | Segmentar usuários por padrão de uso (ex.: recarga noturna de baixa potência vs. recarga rápida diurna) | K-means ou clustering hierárquico sobre horário, frequência e potência média das sessões | Histórico de sessões por usuário | Permite comunicação e políticas tarifárias diferenciadas (ex.: incentivo a recarga fora de pico) |

A equipe definiu que a **detecção de anomalias** é o uso de IA estruturalmente mais importante para a sprint 02, pois atua diretamente na integridade do rateio (seção 4.3) — sem ela, qualquer erro de telemetria do carregador se propagaria direto para a fatura do morador. A previsão de consumo é o segundo uso prioritário, por sustentar decisões de capacidade do gestor.

### 4.5 Diagrama de arquitetura

O diagrama completo está disponível em [`architecture-diagram.svg`](./architecture-diagram.svg), representando as quatro camadas (física, conectividade, aplicação, apresentação) e o fluxo de dados descrito na seção 4.2.

### 4.6 Visão de diferenciação — "céu é o limite"

Além de resolver o rateio, a equipe enxerga o EV ChargeOps como o passo que transforma o GoodWe HCA G2 de **hardware isolado** em **nó de um sistema único hardware+software**: o mesmo carregador que hoje só entrega energia passaria a ser, ao mesmo tempo, sensor, ponto de cobrança e fonte de dados de um ecossistema GoodWe nativamente inteligente — carregador e software não como produtos separados, mas como uma única plataforma.

**Precificação dinâmica de energia.** Em vez de uma tarifa única fixa por kWh, o EV ChargeOps usa o próprio modelo de previsão de consumo (seção 4.4) para propor uma tarifa variável por horário: mais barata de madrugada/baixa demanda, mais cara em horário de pico — replicando, na escala de um condomínio, a lógica de tarifa horossazonal que já existe para grandes consumidores. Isso cria um incentivo real para o usuário deslocar a recarga para horários de menor custo, reduzindo a demanda de pico do prédio sem nenhuma intervenção manual do gestor.

**Como ser lucrativo sem cobrar demais do usuário.** A operação cobra do morador o custo real da energia (kWh × tarifa vigente, seção 4.3) mais uma margem de serviço pequena e transparente (ordem de 5–8%, exibida separadamente na fatura como "taxa de operação da plataforma", não escondida no preço do kWh). Essa margem cobre manutenção e a própria inteligência de IA, mas o ganho de escala real do negócio vem de uma segunda linha de receita: um plano "gestor" pago pela administradora/síndico (não pelo morador) com analytics avançado, previsão de capacidade e alertas de anomalia — ou seja, a lucratividade não depende de encarecer o kWh do usuário final, e sim de vender inteligência operacional para quem gere o ativo.

**Expansão futura.** A mesma arquitetura, por já depender de protocolos abertos (exigência da RN 1.000/2021) e de uma camada de aplicação desacoplada do hardware, permite: (i) replicar para múltiplos condomínios/campi com o mesmo backend multi-tenant; (ii) usar a porta RS-485 do HCA G2 para integrar dados de geração solar de inversores GoodWe, possibilitando no futuro recarga priorizada por energia solar própria do prédio; (iii) eventualmente conectar prédios vizinhos em uma rede de compartilhamento de capacidade ociosa de recarga. Nenhuma dessas frentes está no escopo da sprint 02, mas a arquitetura da seção 4.1 já não impede esse caminho — é uma escolha deliberada da equipe.

---

## 5. Plano para a Sprint 02

| Ordem | Entrega | Tecnologias previstas |
|---|---|---|
| 1 | Modelagem e criação do banco de dados (usuário, unidade, sessão, fatura) | PostgreSQL |
| 2 | Serviço de ingestão de sessões (mock da API SEMS, com adaptador para a API real quando credenciais estiverem disponíveis) | Python/Node.js, jobs agendados |
| 3 | Rateio Engine — implementação das regras da seção 4.3 sobre dados simulados | Python |
| 4 | Modelo de detecção de anomalias (primeira versão, treinado sobre dados simulados/dataset público de sessões de recarga) | Python (scikit-learn) |
| 5 | API REST do backend (sessões, fatura, alertas) | FastAPI/Node.js + Express |
| 6 | Dashboard do gestor (MVP web) | React |
| 7 | Modelo de previsão de consumo (segunda versão de IA) | Python (Prophet/regressão) |
| 8 | Testes integrados e vídeo pitch (3 min) | — |

---

## 6. Fontes Consultadas

- ANEEL. Resolução Normativa nº 1.000, de 7 de dezembro de 2021. Disponível em: https://www2.aneel.gov.br/cedoc/ren20211000.html
- ANEEL. Conheça a Resolução 1.000, que reúne os direitos e deveres do consumidor de energia elétrica. Disponível em: https://www.gov.br/aneel/pt-br/assuntos/noticias/2022/conheca-a-resolucao-1-000-que-reune-os-direitos-e-deveres-do-consumidor-de-energia-eletrica
- ANEEL. Veículos Elétricos. Disponível em: https://www.gov.br/aneel/pt-br/assuntos/veiculos-eletricos
- GoodWe. HCA G2 Series EV Charger — Datasheet. Disponível em: https://en.goodwe.com/Ftp/EN/Downloads/Datasheet/GW_HCA-G2_Datasheet-EN.pdf
- GoodWe. HCA G2 Series AC Charger. Disponível em: https://en.goodwe.com/hca-g2
- GoodWe Community. API Introduction (technical documents). Disponível em: https://community.goodwe.com/solution/PV%20System%20Solution/API-introduction
- Karunanayake, B. Accessing GoodWe Sems Portal API: A Comprehensive Guide. Medium. Disponível em: https://binodmx.medium.com/accessing-the-goodwe-sems-portal-api-a-comprehensive-guide-296e0431c285
- TimSoethout/goodwe-sems-home-assistant — Add EV Charger (discussão de integração de API). Disponível em: https://github.com/TimSoethout/goodwe-sems-home-assistant/discussions/179
- ABVE. ABVE Data — estatísticas de emplacamentos de veículos elétricos no Brasil. Disponível em: https://abve.org.br/abve-data/
- CanalVE. 2025 já é o ano com mais vendas de veículos eletrificados no Brasil / Eletrificados crescem 26% e 2025 tem 224 mil novas vendas de VEs. Disponível em: https://canalve.com.br/2025-ja-ano-mais-vendas-veiculos-eletrificados-brasil/ e https://canalve.com.br/eletrificados-crescem-26-2025-tem-224-mil-novas-vendas-ves/
- Brazil Economy. Mercado de veículos eletrificados acelera no Brasil. Disponível em: https://brazileconomy.com.br/economia/2026/05/mercado-de-veiculos-eletrificados-acelera-no-brasil-e-ja-responde-por-16-das-vendas/
- voltbras. Recargas inteligentes de carros elétricos em condomínios (sobre Zaptec). Disponível em: https://voltbras.com/recargas-inteligentes-de-carros-eletricos-em-condominios/
- WattLogic. Wallbox vs ChargePoint: Which Home Level 2 EV Charger is Better?. Disponível em: https://wattlogic.com/blog/wallbox-vs-chargepoint/
- NuWatt Energy. ChargePoint Home Flex vs Wallbox Pulsar Plus 2026. Disponível em: https://nuwattenergy.com/en/ev-chargers/compare/chargepoint-home-flex-vs-wallbox-pulsar-plus
- NeoCharge. NeoCharge: Home EV Charging (App Store). Disponível em: https://apps.apple.com/us/app/neocharge-home-ev-charging/id6502963694
- bemparana. Copel coloca em operação seu primeiro eletroposto com carregador ultrarrápido. Disponível em: https://www.bemparana.com.br/noticias/parana/copel-coloca-em-operacao-seu-primeiro-eletroposto-com-carregador-ultrarrapido/
- condocash. Carregador de carro elétrico em condomínio: instalação, custos e rateio. Disponível em: https://condocash.com.br/carregador-de-carro-eletrico-em-condominio-instalacao-custos-e-rateio/
- power2go. Cobrança por kWh ou assinatura mensal? O melhor modelo para recarga de carros elétricos. Disponível em: https://www.power2go.com.br/post/melhor-modelo-de-cobran%C3%A7a-para-recarga-de-carros-el%C3%A9tricos

*Todas as fontes acima foram efetivamente consultadas pela equipe durante a pesquisa desta sprint.*
