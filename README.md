# Enterprise Challenge - Sprint 1 - Motiva
**Grupo 32**
* **Integrante:** Pedro Fattorelli Carrion (RM / E-mail cadastrado)

---

## 1. Contextualização e Problema
A Motiva opera rodovias e sistemas de infraestrutura onde a segurança e a fluidez do tráfego dependem diretamente de equipamentos tecnológicos contínuos, como CFTV, PMV, estações meteorológicas (SCA) e Callboxes. O grande desafio mapeado nesta sprint é unificar a leitura de alarmes e dados operacionais descentralizados em um **Centro Inteligente de Monitoramento de Ativos (CMA)**. Isso evita que falhas ocultas comprometam pontos críticos da rodovia e substitui a manutenção reativa por uma abordagem preditiva e orientada a risco.

---

## 2. Frente 1 — Contexto e Problemática (Opção A Escolhida)
Analisamos três equipamentos rodoviários essenciais:
1. **Câmeras de Monitoramento (CFTV):**
   * *Função:* Monitorar o fluxo de tráfego e detectar incidentes em tempo real.
   * *Principais falhas:* Perda de transmissão de vídeo, travamento do firmware ou falha na fonte de alimentação.
   * *Dados monitorados:* Status de conexão, quadros por segundo (FPS) e temperatura interna do equipamento.
   * *Impacto da falha:* Ponto cego na operação, atraso no socorro a acidentes e perda de visibilidade da pista.

2. **Painéis de Mensagens Variáveis (PMV):**
   * *Função:* Orientar motoristas sobre desvios, limites de velocidade e alertas de perigo na via.
   * *Principais falhas:* Queima de pixels de LED, falha de comunicação com a central ou travamento do painel.
   * *Dados monitorados:* Consumo de energia, teste de brilho dos LEDs e pacotes de rede perdidos.
   * *Impacto da falha:* Motoristas desinformados em trechos de risco, aumentando a probabilidade de congestionamentos e colisões secundárias.

3. **Sistemas de Análise de Tráfego (SAT):**
   * *Função:* Contar e classificar o volume de veículos para métricas de fluxo.
   * *Principais falhas:* Descalibragem dos sensores de piso ou falha nos loops magnéticos.
   * *Dados monitorados:* Taxa de erro na contagem e oscilação nos sinais elétricos.
   * *Impacto da falha:* Dados distorcidos de tráfego, prejudicando o planejamento logístico da concessionária.

---

## 3. Frente 2 — Base Técnica e Organização dos Dados (Opção C Escolhida)
Para monitorar a saúde dos ativos, estruturamos um **Índice de Saúde (IS)** variando de **0 a 100**, calculado a partir de variáveis operacionais:

* **Fórmula Proposta:** 
  $IS = 100 - (0.4 \times P_{alarmes}) - (0.3 \times T_{operacao\_degradado}) - (0.3 \times H_{corretivas})$
  *(Onde $P_{alarmes}$ é o peso dos alarmes recentes, $T$ é o tempo de operação sob estresse e $H$ é o histórico de manutenções corretivas).*

* **Exemplos Simulados:**
  * *Câmera 01 (Normal):* 0 alarmes, baixa temperatura, sem manutenções pendentes $\rightarrow$ **IS = 95**
  * *PMV 04 (Atenção):* 3 alarmes leves nas últimas 24h $\rightarrow$ **IS = 70**
  * *SAT 02 (Crítico):* Alta taxa de falha de pacotes e travamentos frequentes $\rightarrow$ **IS = 35** (Gera alerta de manutenção prioritária).

---

## 4. Frente 3 — Arquitetura e Inteligência de Decisão (Opção C Escolhida)
A arquitetura do CMA foi dividida em camadas lógicas para garantir a rastreabilidade:
1. **Camada de Ingestão:** Coleta os logs, dados de sensores e alarmes vindos dos equipamentos nas rodovias.
2. **Camada de Processamento e Regras:** Varre os dados, calcula o Índice de Saúde e classifica o equipamento (Normal, Atenção ou Crítico).
3. **Camada de Decisão e Recomendação:** Cruzamento entre o estado do ativo, o risco para a operação e a criticidade da rodovia (ex: sugerir inspeção preventiva ou substituição imediata).
4. **Painel Operacional (Dashboard):** Tela unificada para os gestores da Motiva visualizarem o mapa com a localização dos ativos, gráficos de tendência de degradação e alertas de prioridade.

---

## 5. Conclusão e Próximos Passos (Sprint 2)
Na próxima fase, o foco será transformar esta documentação conceitual em código Python executável, estruturando as classes de ativos, simulando o banco de dados de ocorrências e validando os algoritmos de triagem de manutenção.
