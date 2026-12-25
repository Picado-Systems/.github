# Plano Geral de Desenvolvimento & Prioridades — Q1 2027 (`Picado-Systems`)

> **Data de aprovação:** 25 de dezembro de 2026  
> **Decisor:** Ricardo Varzim (Solo Founder & Principal)  
> **Âmbito:** Alinhamento estratégico entre todos os repositórios ativos em `/home/ricardo-varzim/dev`, o [Portfolio Cockpit](file:///home/ricardo-varzim/dev/portfolio) e a operação multi-agente (Athos + Co-piloto local).

---

## 1. Tese Estratégica Central

O ecossistema deixa de ser uma coleção dispersa de projetos isolados e passa a organizar-se em torno de uma **arquitetura de plataforma + verticais**:

1. **Núcleo Fiscal Certificado (`Folio`):** infraestrutura fiscal API-first em Portugal (`.NET 10`, PostgreSQL 17, SAF-T, ATCUD, WSE/WFA/WDT, CIUS-PT, PAdES) mantida **privada na vitrine pública até conclusão da certificação AT (`n.º X/AT`)**.
2. **Verticais 1st-Party Geradores de Receita & Dogfooding:** `PadelSync` (Desporto/Clubes), `Laracha Store` (E-Commerce/Drops), `RetailIntel` (Retalho físico), `SquadLab` (Futebol analytics), `Raiz` (Comércio local) e `Athlon Core` (Clínicas/Saúde).
3. **Efeito Composto:** cada vertical valida mercado e gera receita imediata hoje, e passa a consumir a API `/v1` do **Folio** assim que o Marco A/B fechar (eliminando dependências de terceiros como Moloni e provando o modelo B2B2B em produção real).

---

## 2. Matriz de Prioridades (P0 – P3)

| Tier | Projeto | Repositório | Visibilidade Pública | Próximos Entregáveis Concretos |
| :---: | :--- | :--- | :---: | :--- |
| **P0** | **Folio** | `Picado-Systems/folio` | Privado *(Cockpit)* | **Marco A** (sociedade + cerimónia RSA + submissão AT + Sandbox mTLS) em paralelo com **Sprints T1–T4** (RLS+WDT, Catálogo, S3+Email, Observabilidade+RateLimit+DLQ Replay). |
| **P0** | **Folio Docs** | `Picado-Systems/folio-docs` | Privado *(Cockpit)* | Manter sincronizado com OpenAPI `/v1`; abrir repositório público e lançar `docs.folio.pt` (Cloudflare Pages) no **Marco C** pós-certificação. |
| **P0** | **PadelSync** | `RicardoVarzim/padelsync` | Público (`live.wildpadel.pt`) | Rever/fechar `feat/phase-5-club-os-court-booking` (*Club OS*), validar reservas em clube piloto e preparar Fase 7 (*FinTech & Faturação*) ligada ao Folio. |
| **P0** | **Laracha Store** | `RicardoVarzim/Laracha-store` | Público (`laracha.store`) | Operação comercial de drops, conversão via Leads CRM + referrals, acompanhamento de encomendas Stripe e consolidação da pasta duplicada `laracha-store`. |
| **P1** | **RetailIntel** | `RicardoVarzim/RetailIntel` | Público | Entregar **v1.3** (Simulador de Elasticidade/Break-Even, Markup Reverso e Motor de Combos) no piloto Mercado do Paço; seguido de **v1.4** (Prevenção de Perdas). |
| **P1** | **SquadLab** | `RicardoVarzim/squadlab` | Público (`squadlab.ricardovarzim.pt`) | Rever/fechar `feat/team-analytics-match-preview-base5` e avançar Milestone 3 (*Hub de Vídeo & Lances-Chave*). |
| **P1** | **Portfolio** | `RicardoVarzim/portfolio` | Público (`ricardovarzim.pt`) | Manter SSG sincronizado (12 projetos rastreados), Landing Page atualizada com PadelSync/Laracha/SquadLab e avaliar BFF SQLite apenas se necessário. |
| **P2** | **Aura Trader** | `RicardoVarzim/cripto-bot-2` | Público | Rever/fechar `feat/vps-cd-pipeline`, correr janela controlada de dry-run multi-estratégia e só escalar infra (Fase 4) mediante evidência estatística positiva. |
| **P2** | **Raiz** | `RicardoVarzim/raiz` | Público (`raiz.ricardovarzim.pt`) | Rever `feat/modern-catalog-ui` e decidir posicionamento (vertical sobre Folio vs. convergência com Laracha). |
| **P2** | **Athlon Core** | `RicardoVarzim/athlon-core` | Público | Fechar PR `rebrand/athlon-core` e atualizar Fase 2 do roadmap para substituir Moloni pelo **Folio**. |
| **P3** | **AguçaAqui / Days Alive** | `agucaaqui`, `days-alive` | Público | Manutenção pontual apenas (0 esforço de roadmap ativo em Q1 2027). |
| **P3** | **Open Metropolis / Stoneage** | `open-metropolis`, `stoneage` | Oculto *(Inventário)* | Projetos experimentais/hobby; organizar/commitar alterações locais em `open-metropolis` sem impactar prioridades P0/P1. |

---

## 3. Cadência de Execução Sugerida (Primeiras 6 Semanas — Q1 2027)

1. **Semanas 1–2 — Higiene, Alinhamento & Arranque T1:**
   * Publicar PRs de alinhamento do `portfolio`, `picado-docs` e roadmaps SSG (`folio`, `folio-docs`, `cripto-bot-2`).
   * Fechar/rever branches maduras já prontas (`folio` doc 16 + PR #17, `padelsync` Fase 5, `squadlab` base.5, `athlon-core` rebrand, `cripto-bot-2` CD).
   * Arrancar **Folio Sprint T1** (PostgreSQL RLS + WDT E2E) + preparar passos administrativos do **Marco A**.
2. **Semanas 3–4 — Entregas P0 & Tração P1:**
   * Executar **Folio Sprint T2** (Catálogo partilhado de Clientes & Artigos).
   * Operar campanhas/drops da **Laracha Store** e recolher feedback real de clientes no **PadelSync Club OS**.
   * Implementar **RetailIntel v1.3** (Simulador de Promoções & Break-Even) para uso direto no Mercado do Paço.
3. **Semanas 5–6 — Robustez Operacional & Preparação Piloto:**
   * Executar **Folio Sprints T3 & T4** (Arquivo S3 RustFS + Email SMTP Outbox + OpenTelemetry + Rate-Limiting + Dead-Letter Replay).
   * Preparar submissão formal AT (Marco A) assim que a entidade legal estiver constituída.
   * Reavaliar métricas de paper-trading do **Aura Trader** e progresso do **SquadLab**.

---

## 4. Higiene de Repositórios Pendente (Para Revisão do Founder)

| Repositório | Branch / Estado Local | Ação Recomendada |
| :--- | :--- | :--- |
| `folio` | `docs/business-strategy-and-marketplace` (1 doc modificado + novo `ROADMAP.md`) | Rever e abrir/atualizar PR + fazer merge de `docs/roadmap-melhorias-tecnicas` (PR #17). |
| `folio-docs` | `main` (novo `ROADMAP.md`) | Manter privado até Marco C; commitar `ROADMAP.md` quando oportuno. |
| `padelsync` | `feat/phase-5-club-os-court-booking` | Validar testes e abrir PR para revisão do Founder. |
| `squadlab` | `feat/team-analytics-match-preview-base5` (+ 1 imagem untracked) | Rever e abrir PR para `main`. |
| `cripto-bot-2` | `feat/vps-cd-pipeline` (+ `docs/ROADMAP.md` atualizado) | Rever e abrir PR para `main`. |
| `raiz` | `feat/modern-catalog-ui` | Rever UI e decidir merge ou arquivo. |
| `athlon-core` | `rebrand/athlon-core` | Fechar rebrand em `main` e atualizar Fase 2 para Folio. |
| `laracha-store` vs `Laracha-store` | Duas clones locais do mesmo remote | Manter apenas `Laracha-store` (dezembro 2026) e remover clone antiga `laracha-store` após confirmação. |
| `open-metropolis` | `main` com 84 ficheiros locais por commitar | Guardar num branch WIP (`wip/airports-and-hud`) para não perder trabalho. |
| `playbooks` | `feat/athos-onboarding-v2` (6 ficheiros alterados) | Sincronizar `waves.json` com a nova matriz Q1 2027 antes de fechar PR. |
