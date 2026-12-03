# Enterprise Challenge - Sprint 1 - Motiva
**Grupo 32**
* **Integrante:** Pedro Fattorelli Carrion (RM 576700)

---

## 1. Contextualização e Problema
A Motiva opera rodovias e sistemas de infraestrutura onde a segurança e a fluidez do tráfego dependem diretamente de equipamentos tecnológicos contínuos, como CFTV, PMV, estações meteorológicas (SCA) e Callboxes. O grande desafio mapeado nesta sprint é unificar a leitura de alarmes e dados operacionais descentralizados em um **Centro Inteligente de Monitoramento de Ativos (CMA)**. Isso evita que falhas ocultas comprometam pontos críticos da rodovia e substitui a manutenção reativa por uma abordagem preditiva e orientada a risco.

---

## 2. Frente 1 — Contexto e Problemática (Opção A Escolhida)
Para compreender a criticidade da operação, analisamos os principais equipamentos tecnológicos utilizados nas rodovias por meio da tabela comparativa abaixo:

### Tabela Comparativa de Ativos Monitorados

| Equipamento | Função Principal | Principais Falhas | Dados Coletados | Impacto da Indisponibilidade |
| :--- | :--- | :--- | :--- | :--- |
| **CFTV** | Monitoramento de tráfego em tempo real | Perda de sinal, travamento de firmware | Status de conexão, FPS, temperatura interna | Pontos cegos e atraso no atendimento a ocorrências |
| **PMV** | Orientação e alertas aos motoristas | Queima de LEDs, falhas de comunicação | Consumo de energia, teste de brilho, perda de pacotes | Motoristas desinformados em trechos de risco e risco de colisões |
| **SAT** | Contagem e classificação de fluxo veicular | Descalibragem de sensores e loops magnéticos | Taxa de erro, oscilação de sinal elétrico | Distorção nas métricas de tráfego e planejamento logístico |

---

## 3. Frente 2 — Base Técnica e Organização dos Dados (Opção C Escolhida)
Para monitorar a saúde dos ativos de forma quantitativa, estruturamos um **Índice de Saúde (IS)** variando de **0 a 100**, calculado a partir das variáveis operacionais:

* **Modelo Matemático Proposto:**
  $$IS = 100 - (0.4 \times P_{alarmes}) - (0.3 \times T_{operacao\_degradado}) - (0.3 \times H_{corretivas})$$
  *(Onde $P_{alarmes}$ é o peso dos alarmes recentes, $T$ é o tempo de operação sob estresse e $H$ é o histórico de manutenções corretivas).*

* **Exemplos de Aplicação Simulados:**
  * *Câmera 01 (Normal):* 0 alarmes, baixa temperatura, sem manutenções pendentes $\rightarrow$ **IS = 95**
  * *PMV 04 (Atenção):* 3 alarmes leves nas últimas 24h $\rightarrow$ **IS = 70**
  * *SAT 02 (Crítico):* Alta taxa de falha de pacotes e travamentos frequentes $\rightarrow$ **IS = 35** (Gera alerta de manutenção prioritária).

---

## 4. Frente 3 — Arquitetura e Inteligência de Decisão (Opção C Escolhida)
A arquitetura do CMA foi dividida em camadas lógicas para garantir a rastreabilidade e a automação das decisões:
1. **Camada de Ingestão:** Coleta os logs, dados de sensores e alarmes vindos dos equipamentos nas rodovias.
2. **Camada de Processamento e Regras:** Varre os dados, calcula o Índice de Saúde e classifica o equipamento (Normal, Atenção ou Crítico).
3. **Camada de Decisão e Recomendação:** Cruzamento entre o estado do ativo, o risco para a operação e a criticidade da rodovia (ex: sugerir inspeção preventiva ou substituição imediata).
4. **Painel Operacional (Dashboard):** Tela unificada para os gestores da Motiva visualizarem o mapa com a localização dos ativos, gráficos de tendência de degradação e alertas de prioridade.

---

## 5. Conclusão e Próximos Passos (Sprint 2)
Na próxima fase, o foco será transformar esta documentação conceitual em código Python executável, estruturando as classes de ativos, simulando o banco de dados de ocorrências e validando os algoritmos de triagem de manutenção.

---

## Referências Bibliográficas

1. **FIAP.** *Enterprise Challenge 2026: Challenge Motiva - Documentação da Sprint 1*. Material de orientação e escopo do projeto da Fase 4. Disponível no portal acadêmico FIAP. Acesso em: Dezembro de 2026.
2. **MOTIVA.** *Apresentação Oficial do Challenge 2026.2 – Motiva*. Diretrizes de infraestrutura rodoviária e operação de Centros de Controle de Ativos (CMA).
3. **PRESSMAN, Roger S.; MAXIM, Bruce R.** *Engenharia de Software: Uma Abordagem Profissional*. 9. ed. Porto Alegre: AMGH Editora, 2021. (Fundamentos de arquitetura de software e estruturação de sistemas centralizados).
4. **MENEZES, Paulo Blauth.** *Matemática Discreta para Computação e Informática*. 3. ed. Porto Alegre: Bookman, 2015. (Referência para modelagem matemática de indicadores e lógica de decisão).
