# Picado-Systems — Visão & Estratégia de Negócio

## 1. Identidade & Governação
- **Fundador & Decisor Principal:** Ricardo Varzim (**Solo Founder & Principal**)
  - Detentor da visão executiva, responsável pelo risco financeiro/operacional e titular do poder de veto final em todas as entregas técnicas ou de negócio.
- **Modelo Organizacional:** Empresa de tecnologia com base em agentes de inteligência artificial autónomos coordenados por um Maestro (Athos) sob supervisão humana.

## 2. Missão & Princípios
- **Missão:** Construir, validar e operar produtos e serviços de software fiáveis, sustentáveis e rentáveis.
- **Princípios Fundamentais:**
  1. **Evidência de Mercado > Opinião:** Validação ágil e experimentação prática antes de investimentos pesados de engenharia (Lean Startup).
  2. **Qualidade & Confiança:** Zero tolerância para perda de dados em produção e compromisso com boas práticas de segurança.
  3. **Disciplinamento de Processo:** O ciclo de trabalho obedece sempre à cadeia: Negócio (Lean Canvas) → Produto (ROADMAP.md) → Tarefas (GitHub Issues / Kanban) → Implementação (Dev) → Auditoria (Reviewer).

## 3. Catálogo de Produtos & Iniciativas
- **Padelsync:**
  - *Descrição:* Plataforma para ecossistema de padel (gestão, reservas e sincronização).
  - *Estado Atual:* Lean Canvas v1 formulado; transição do pipeline de base de dados para migrações versionadas (`prisma migrate deploy`).
- **Portfolio & Backoffice (`portfolio`):**
  - *Descrição:* Landing page comercial voltada para captação de clientes/projetos de engenharia aliada a um Dashboard privado de monitorização de estado e métricas.
  - *Estado Atual:* Produção ativa na VPS; automação SSG reformulada para sincronização local determinística via Hermes.
- **Athos Core (`athos-core`):**
  - *Descrição:* Biblioteca e motor central de automação e integração de agentes.
  - *Estado Atual:* Em fase de estruturação de pipelines de integração contínua (CI/CD).
