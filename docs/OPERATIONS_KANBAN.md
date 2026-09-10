# Operações & Governação do Kanban

## 1. Ciclo de Trabalho & Estados
O trabalho é gerido através do Kanban integrado do Hermes (`hermes kanban`) e sincronizado com os GitHub Projects da organização.

### Colunas / Estados
- **`Triage`:** Área de estacionamento para ideias e propostas proativas dos agentes.
  - *Regra Dura:* O Maestro e os Workers estão **estritamente proibidos** de promover cartões de Triage sozinhos. Apenas o Solo Founder pode promover uma tarefa para execução.
- **`Todo` / `Ready`:** Tarefas aprovadas pelo Fundador prontas para serem atribuídas a um especialista.
- **`Scheduled`:** Tarefas temporais ou rotinas agendadas para execução diferida (evita execução prematura).
- **`Running`:** Tarefas ativamente em execução por um perfil.
- **`Blocked`:** Tarefas pausadas por dependências externas, bloqueio de segurança ou à espera de input do Fundador.
- **`Done`:** Trabalho auditado, entregue e validado com evidências no cartão.

## 2. Cadência Diária de Proatividade
Para manter a empresa ativa sem intervenção constante, existem dois ciclos automáticos de triagem:
1. **Ciclo 1 (Manhã — 06:00 UTC):** Job `c0f4ca14bece`. Analisa os repositórios e prepara o dia antes do Morning Briefing das 07:00 UTC.
2. **Ciclo 2 (Tarde — 13:30 UTC):** Job `d415ef0c5d5f`. Checkpoint pós-almoço para recolher tarefas concluídas e propor o bloco de trabalho da tarde.

## 3. Regra do Buffer Dinâmico (Triage)
- **Limite Mínimo:** 5 cartões. Se `triage < 5`, o ciclo do cron reabastece a coluna com novas propostas qualificadas.
- **Limite Máximo (WIP Limit):** 10 cartões. Teto estrito para evitar poluição do board e desperdício de contexto. Se `triage >= 10`, nenhuma tarefa nova pode ser criada.

## 4. Matriz de Classificação de Cartões
Todo o cartão proposto em `Triage` tem de conter no corpo:
- **[Prioridade]:** `P0` (Emergência/Segurança), `P1` (Alta), `P2` (Média), `P3` (Melhoria).
- **[Valor]:** `Alto` / `Médio` / `Baixo` com 1 linha de justificação de impacto comercial/estratégico.
- **[Risco]:** `Baixo` / `Médio` / `Alto` avaliando complexidade técnica e raio de impacto.
- **[Projeto]:** Identificação clara do repositório ou área de governança.
