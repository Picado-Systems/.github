# Picado-Systems — Visão & Estratégia de Negócio

> **Última atualização:** 25 de dezembro de 2026

## 1. Identidade & Governação
- **Fundador & Decisor Principal:** Ricardo Varzim (**Solo Founder & Principal**)
  - Detentor da visão executiva, responsável pelo risco financeiro/operacional e titular do poder de veto final em todas as entregas técnicas ou de negócio.
- **Modelo Organizacional:** Empresa de tecnologia *bootstrapped* com base em agentes de inteligência artificial autónomos coordenados por um Maestro (**Athos**) e co-pilotos locais sob supervisão humana.

## 2. Missão & Princípios
- **Missão:** Construir, validar e operar produtos e plataformas de software fiáveis, sustentáveis e rentáveis — assentes num núcleo fiscal português certificado (**Folio**) e em aplicações verticais focadas por setor.
- **Princípios Fundamentais:**
  1. **Evidência de Mercado > Opinião:** Validação ágil e experimentação prática antes de investimentos pesados de infraestrutura (Lean Startup & bootstrapping estrito).
  2. **Qualidade, Conformidade & Confiança:** Zero tolerância para perda de dados em produção, imutabilidade fiscal rigorosa e boas práticas de segurança.
  3. **Disciplinamento de Processo:** Negócio (Estratégia/Lean Canvas) → Produto (`ROADMAP.md`) → Tarefas (Kanban / Issues) → Implementação (Dev) → Auditoria (Reviewer).
  4. **Come for the Tool, Stay for the Ecosystem:** Validar o **Folio** primeiro com faturação real e aplicações verticais próprias (1st-party via API `/v1`), antes de abrir um marketplace de terceiros.

## 3. Catálogo de Produtos & Matriz de Prioridades (Q1 2027)

### P0 — Núcleo Estratégico & Receita Imediata
- **Folio (`Picado-Systems/folio`) + Folio Docs (`Picado-Systems/folio-docs`)** *(Privado até Certificação AT)*:
  - *Descrição:* Motor fiscal API-first certificado AT em Portugal (`.NET 10` + `PostgreSQL 17` + PWA/Tauri/Capacitor) e fundação multi-tenant para aplicações verticais B2B2B.
  - *Estado Atual:* Fases 1–6 de engenharia concluídas e validadas ponta-a-ponta; pronto para **Marco A** (constituição da sociedade + certificação AT `n.º X/AT`) e **Sprints Técnicos T1–T4** em paralelo.
- **PadelSync (`RicardoVarzim/padelsync`)**:
  - *Descrição:* Plataforma de gestão profissional de clubes de padel (*Club OS*), torneios, matchmaking social e ranking ELO (`live.wildpadel.pt`).
  - *Estado Atual:* Fase 4 fechada em produção; Fase 5 (*Club OS — Campos & Reservas*) em fecho; candidato natural para integração fiscal 1st-party com o **Folio** na Fase 7.
- **Laracha Store (`RicardoVarzim/Laracha-store`)**:
  - *Descrição:* Loja online monomarca para camisolas poveiras certificadas e drops de autor (`laracha.store`), com Stripe, stock atómico e Leads CRM.
  - *Estado Atual:* Online em produção; foco em operação comercial de drops e validação de receita real.

### P1 — Verticais Ativos & Retorno Próximo
- **RetailIntel (`RicardoVarzim/RetailIntel`)**:
  - *Descrição:* Copiloto analítico para retalho de proximidade integrado com POS XD Cloud (`v1.2-live` no piloto Mercado do Paço).
  - *Estado Atual:* Próximo sprint `v1.3` focado em simulador de promoções, break-even e proteção de margem.
- **SquadLab (`RicardoVarzim/squadlab`)**:
  - *Descrição:* Laboratório de dados, timeline de jogo e scouting para equipas técnicas de futebol (`squadlab.ricardovarzim.pt`).
  - *Estado Atual:* Em evolução ativa (`base.5` analytics & pre-match scouting); próximo marco no Hub de Vídeo.
- **Portfolio & Backoffice (`RicardoVarzim/portfolio`)**:
  - *Descrição:* Landing page comercial (`ricardovarzim.pt`) + Cockpit privado (`/dashboard`) sincronizado via SSG com os roadmaps dos repositórios.
  - *Estado Atual:* Produção ativa na VPS; `Folio` e `Folio Docs` rastreados no Cockpit privado e ocultos da vitrine pública até conclusão do Marco A.

### P2 — Evolução Controlada / Validação
- **Aura Trader (`RicardoVarzim/cripto-bot-2`)**: Motor modular `.NET 9 + Angular 19` com backtesting, dry-run concorrente multi-estratégia e gestão de risco. Foco em validação estatística sem custos cloud prematuros.
- **Raiz (`RicardoVarzim/raiz`)**: MVP de comércio local e artesãos (`raiz.ricardovarzim.pt`); avaliar convergência com Laracha ou integração sobre Folio.
- **Athlon Core (`RicardoVarzim/athlon-core`)**: Plataforma clínica e de medicina desportiva (ex-`athos-core`); fechar rebrand e alinhar faturação da Fase 2 com o **Folio**.

### P3 — Manutenção & Experimentais
- **AguçaAqui (`jpa`)** e **Days Alive (`days-alive`)**: Manutenção mínima.
- **Open Metropolis** e **Stoneage**: Projetos pessoais/experimentais fora do caminho crítico comercial.

> Para o sequenciamento detalhado de execução, higiene de branches e próximos passos, consultar [MASTER_PLAN_Q1_2027.md](./MASTER_PLAN_Q1_2027.md).
