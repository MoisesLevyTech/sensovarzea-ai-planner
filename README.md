# SensoVárzea — Planner de PD&I e Habilidades de IA

Assistente inteligente de planejamento e gestão de projetos de PD&I na Amazônia.

> **Aviso de Estudo de Caso e Simulação:** O **SensoVárzea** é um estudo de caso fictício para demonstrar a organização de um fluxo de PD&I. As datas (dezembro de 2026), os valores de progresso (35, 60 e 85), os registros de acompanhamento e os resultados apresentados são simulações ilustrativas.

## 1. O Problema
Projetos de PD&I em ambientes de várzea e condições ambientais exigentes enfrentam desafios como alta umidade e condensação em bancadas e sensores, instabilidade energética e de conectividade, bem como o risco de leituras inconsistentes ou falsos alertas em condições extremas. Sem integração entre tarefas, rotina, riscos e acompanhamento, falhas e desvios tendem a ser identificados tardiamente.

## 2. O Diferencial da Solução
A solução une uma estrutura relacional no Notion — centrada na base Plano de Ação e ligada a Rotina, Obstáculos e Acompanhamento — com um conjunto de habilidades modulares de IA na pasta habilidades/ para apoiar cada etapa do ciclo de PD&I.

## 3. Estrutura das Quatro Bases do Notion
- **Plano de Ação (Base Central):** tarefas, fases, prazos, prioridades e status.
- **Rotina:** planejamento semanal de atividades e relação com as tarefas do Plano de Ação.
- **Obstáculos:** mapeamento de riscos, categoria, severidade, status ("Monitorar", "Em mitigação"), plano de ação mitigadora e relação com Plano de Ação.
- **Acompanhamento:** ciclos simulados ("Ciclo 1", "Ciclo 2", "Ciclo 3"), datas de dezembro de 2026, progresso numérico (35, 60 e 85), principais avanços, desvios/gargalos, ajustes de rota e relação com Plano de Ação.

## 4. As Seis Habilidades de IA Desenvolvidas
1. **Definir Objetivo (`habilidades/01-definir-objetivo.md`):** estrutura e esclarece os objetivos do projeto.
2. **Plano de Ação (`habilidades/02-plano-de-acao.md`):** transforma objetivos em ações e etapas executáveis.
3. **Organizar Rotina (`habilidades/03-organizar-rotina.md`):** estrutura a rotina e o ritmo de execução.
4. **Antecipar Obstáculos (`habilidades/04-antecipar-obstaculos.md`):** identifica riscos e barreiras potenciais antes ou durante a execução.
5. **Revisar Progresso (`habilidades/05-revisar-progresso.md`):** acompanha o avanço, desvios e ajustes de rota.
6. **Análise de Viabilidade (`habilidades/06-analise-viabilidade.md`):** apoia a análise de viabilidade e priorização.

## 5. Testes Práticos e Resultados
- **Habilidade 01 — Definir e Esclarecer Objetivo (`01-definir-objetivo.md`)**

**Teste realizado:** aplicação a uma proposta de sistema de baixo custo para monitoramento ambiental e antecipação de riscos de alagamento em plantações ribeirinhas da Amazônia.

**Resultado:** a IA reformulou o objetivo, identificou critérios de sucesso, delimitou o escopo inicial, apresentou premissas e restrições, identificou informações ainda necessárias e indicou a elaboração do Plano de Ação como próxima etapa.

**Avaliação:** resultado satisfatório. A habilidade demonstrou capacidade de estruturar uma ideia inicial sem presumir metas quantitativas ainda não definidas e sem confundir monitoramento com previsão efetiva de alagamentos.

**Habilidade 02 — Elaborar Plano de Ação (`02-plano-de-acao.md`)**

**Teste realizado:** elaboração do plano de ação a partir do objetivo estruturado pela Habilidade 01, considerando o desenvolvimento de um sistema IoT de baixo custo para monitoramento ambiental e antecipação de riscos de alagamento em plantações ribeirinhas da Amazônia.

**Resultado:** a IA organizou o projeto em oito etapas, especificando atividades, entregáveis, dependências e critérios de conclusão. Também apresentou indicadores de desempenho, premissas, restrições, riscos de execução e delimitação entre a versão inicial e as evoluções futuras.

**Avaliação:** resultado satisfatório. A habilidade demonstrou capacidade de converter um objetivo em um plano de execução estruturado, respeitando a orientação de não presumir orçamento, prazos ou recursos não informados.

### Habilidade 03 — Adaptar à Rotina (`03-adaptar-rotina.md`)

**Teste realizado:** adaptação do Plano de Ação do projeto SensoVárzea a uma disponibilidade fictícia de oito horas semanais, distribuídas em três períodos durante a semana e um período aos sábados.

**Resultado:** a IA organizou a rotina em quatro sessões de duas horas, definindo atividades, prioridades e resultados esperados. Também adaptou a distribuição do trabalho às oito etapas do projeto, respeitando as dependências técnicas e incluindo mecanismos de registro, acompanhamento e revisão semanal.

**Avaliação:** resultado satisfatório. A habilidade demonstrou capacidade de converter um plano de ação em uma rotina semanal executável, preservando a sequência das atividades, a disponibilidade de tempo e os critérios de progressão do projeto.

### Habilidade 04 — Antecipar Obstáculos (`04-antecipar-obstaculos.md`)

**Teste realizado:** identificação preventiva dos principais obstáculos técnicos, ambientais, operacionais e de execução do projeto SensoVárzea, considerando o plano de ação em oito etapas e a rotina semanal de oito horas.

**Resultado:** a IA estruturou um registro de riscos com identificação, impactos potenciais, medidas preventivas ou de mitigação e gatilhos de atenção. Também apresentou uma matriz qualitativa de priorização, integrou verificações de riscos às quatro sessões semanais e propôs alternativas de continuidade para situações de bloqueio.

**Avaliação:** resultado satisfatório. A habilidade demonstrou capacidade de antecipar obstáculos e relacioná-los às etapas e à rotina de execução do projeto, sem presumir orçamento, recursos ou prazos não informados. As prioridades foram tratadas como preliminares, considerando a ausência de dados reais de campo.

### Habilidade 05 — Acompanhar e Revisar Progresso (`05-acompanhar-progresso.md`)

**Teste realizado:** revisão do progresso do projeto SensoVárzea a partir de um cenário fictício de execução, considerando o plano de ação em oito etapas, a rotina semanal de oito horas e a análise preventiva de riscos.

**Resultado:** a IA classificou as atividades em concluídas, em andamento, pendentes e bloqueadas, identificou desvios e gargalos, especialmente a indisponibilidade de sensores físicos, e propôs ajustes na distribuição das quatro sessões semanais. Também estabeleceu prioridades, condições para passagem entre etapas e próximos entregáveis.

**Avaliação:** resultado satisfatório. A habilidade demonstrou capacidade de analisar o estado do projeto, identificar restrições, preservar as dependências técnicas e propor ajustes de rota sem inventar prazos, orçamento ou recursos. A revisão manteve o planejamento original e direcionou a execução para atividades que podem avançar mesmo diante das limitações atuais.

### Habilidade 06 — Identificar Recursos e Monitorar Indicadores (`06-recursos-e-monitoramento.md`)

**Teste realizado:** análise do histórico do projeto SensoVárzea, considerando o plano de ação em oito etapas, a rotina semanal de oito horas, os riscos identificados e a revisão de progresso.

**Resultado:** a habilidade organizou os recursos humanos, tecnológicos, materiais e de campo, distinguindo itens disponíveis, em definição e ainda não confirmados. Avaliou a viabilidade das entregas, separou o MVP das evoluções futuras, propôs indicadores de acompanhamento e estabeleceu critérios de decisão para as etapas do projeto.

**Avaliação:** resultado satisfatório. A resposta respeitou as limitações conhecidas, não inventou orçamento, prazos ou métricas e diferenciou planejamento documental, demonstração funcional e validação em campo. Também preservou a distinção entre monitoramento, identificação de riscos e previsão baseada em dados históricos.

## 6. Capturas de Tela

### Estrutura do Planner no Notion
- ![Estrutura do SensoVárzea — Planner de PD&I no Notion](evidenciasplanner-notion.png)

### Testes Práticos das Habilidades (01 a 06)
- ![Teste da Habilidade 01 — Definir e Esclarecer Objetivo](evidenciashabilidade-01..png)
- ![Teste da Habilidade 02 — Elaborar Plano de Ação](evidenciashabilidade-02..png)
- ![Teste da Habilidade 03 — Adaptar à Rotina](evidenciashabilidade-03..png)
- ![Teste da Habilidade 04 — Antecipar Obstáculos](evidenciashabilidade-04..png)
- ![Teste da Habilidade 05 — Revisar Progresso](evidenciashabilidade-05..png)
- ![Teste da Habilidade 06 — Análise de Viabilidade](evidenciashabilidade-06..png)

## 7. Link Público do Notion
- **SensoVárzea – Planner de PD&I:** https://app.notion.com/p/SensoV-rzea-Planner-de-PD-I-4245717702ec8065b5b6edca3b6cc038
