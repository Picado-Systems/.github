# Contexto de Transição / Handover para Novas Sessões

> **Última atualização:** 25 de dezembro de 2026  
> **Uso:** Copiar e colar o conteúdo deste documento no arranque de qualquer nova conversa de IA (Antigravity, Hermes/Athos ou assistentes externos) para carregar o modelo mental atualizado da empresa em 10 segundos.

```markdown
# Contexto da Empresa & Sistema Multi-Agente (Picado-Systems)

## 1. Identidade & Governação
- **Fundador:** Ricardo Varzim — papel: **Solo Founder & Principal** (visão, risco de negócio, aprovações de custos/deploys e veto final).
- **Missão:** Construir uma empresa de tecnologia sustentável e rentável assente no núcleo fiscal português certificado (**Folio**) e em aplicações verticais de alto valor (Desporto, Comércio/Retalho, Saúde).
- **Organização GitHub:** `Picado-Systems` (governação, `folio`, `folio-docs`, `playbooks`) e conta pessoal `RicardoVarzim` (verticais e portfólio).

## 2. Arquitetura de Agentes (Hermes na VPS Debian + Co-piloto Local)
- **Maestro / Orquestrador (VPS):** `Athos` (Hermes Agent). Gere Kanban (`~/.hermes/kanban.db`), coordena especialistas (`business`, `pm`, `dev`, `reviewer`, `auditor`, `researcher`), reporta ao Fundador via Telegram e Dashboard (`https://athos.ricardovarzim.pt`).
- **Co-piloto Local (Antigravity):** Atua diretamente em `/home/ricardo-varzim/dev` em sintonia com o Fundador e com os planos do Athos.

## 3. Política de Identidade GitHub & Segurança
- **Athos / Hermes (VPS — automatizado):** Escreve estritamente como `athoagent-oss` (`AGENT_GH_TOKEN`).
- **Co-piloto Local:** Pode usar sessão local de `RicardoVarzim`, mas **exige confirmação explícita** do Ricardo antes de qualquer ação pública no GitHub (`git push`, PRs, issues, comentários).
- **Regra do Fundador:** **NUNCA** fazer merge em `main` nem executar deploys/releases em produção sem ordem explícita do Ricardo. Zero custos fixos não autorizados (bootstrapping estrito).

## 4. Matriz de Prioridades (Q1 2027)
- **P0 (Núcleo & Receita Imediata):**
  - **Folio** (`Picado-Systems/folio`, privado na Landing Page até certificação AT) + **Folio Docs**: Fases 1–6 concluídas; foco em **Marco A** (sociedade + certificação AT `n.º X/AT`) e **Sprints Técnicos T1–T4** (RLS+WDT, Catálogo, Arquivo S3+Email, Observabilidade+RateLimit+DLQ Replay).
  - **PadelSync** (`live.wildpadel.pt`): Fechar Fase 5 (*Club OS*) e preparar ligação fiscal futura ao Folio (Fase 7).
  - **Laracha Store** (`laracha.store`, pasta `/dev/Laracha-store`): Operação comercial de drops, Leads CRM e Stripe.
- **P1 (Verticais Ativos & Retorno Próximo):**
  - **RetailIntel**: `v1.2-live` no piloto Mercado do Paço (POS XD Cloud); sprint `v1.3` (Simulador de Promoções, Break-Even e Combos).
  - **SquadLab** (`squadlab.ricardovarzim.pt`): Fechar branch `base.5` analytics/scouting e evoluir Hub de Vídeo.
  - **Portfolio** (`ricardovarzim.pt`): Vitrine pública + Cockpit privado SSG (`/dashboard`) com 12 projetos rastreados.
- **P2 (Evolução Controlada / Validação):**
  - **Aura Trader** (`cripto-bot-2`): `.NET 9 + Angular 19`; validar dry-run concorrente e pipeline CD antes de investir em infra cloud.
  - **Raiz** (`raiz.ricardovarzim.pt`) e **Athlon Core** (`athlon-core`, ex-`athos-core`): Alinhar com o ecossistema Folio.
- **P3 (Manutenção / Hobby):** `jpa` (AguçaAqui), `days-alive`, `open-metropolis`, `stoneage`.

## 5. Gestão de Fluxo (Kanban)
- Buffer de Triage: 5–10 cartões, classificados por Prioridade (P0–P3), Valor e Risco.
- Apenas o Solo Founder promove cartões de Triage para Todo/Ready e arquiva cartões concluídos (*Done fica Done*).
```
