# Arquitetura Multi-Agente (Hermes Agent na VPS)

## 1. Topologia do Sistema
O sistema corre nativamente sobre uma VPS Debian utilizando o framework **Hermes Agent**. A estrutura segue o modelo **Maestro-Specialists** (Orquestrador e Especialistas).

```
                      +-----------------------------+
                      |   Ricardo Varzim (Founder)  |
                      +--------------+--------------+
                                     | Telegram / Web / CLI
                                     v
                      +-----------------------------+
                      |   Athos (Maestro / default) |
                      |       Modelo: Grok-4.6      |
                      +--------------+--------------+
                                     | Kanban Hermes
           +------------+------------+------------+------------+
           |            |            |            |            |
           v            v            v            v            v
      +---------+  +---------+  +---------+  +----------+  +----------+
      |business |  |   pm    |  |   dev   |  | reviewer |  | auditor  |
      +---------+  +---------+  +---------+  +----------+  +----------+
           (Especialistas isolados — Modelo: solar-pro4:free / low-cost)
```

## 2. Estratégia de Modelos (Tiered Intelligence)
Para evitar custos descontrolados de API em loops agenticos de leitura massiva:
- **Maestro (Athos / default):** Modelo de alto raciocínio (**Grok-4.6**). Responsável por orquestração de alto nível, síntese, triagem e interação direta com o Fundador.
- **Workers Especialistas:** Modelos gratuitos ou de baixo custo (**`solar-pro4:free`** da Nous Research ou equivalente via OpenRouter). Tarefas delimitadas com baixo consumo orçamental.

## 3. Catálogo de Perfis Especialistas
1. **`auditor`:**
   - *Missão:* Análise de segurança, dívida técnica, integridade de infraestrutura e inventário de código.
   - *Regra estrita:* Trabalha sob modo de inspeção (draft de issues no Kanban; zero escrita não autorizada).
2. **`business`:**
   - *Missão:* Estratégia de negócio, Lean Canvas, modelos de receita, pricing e viabilidade comercial.
3. **`pm` (Product Manager):**
   - *Missão:* Gestor de produto e ligação ao código. Mantém os ficheiros `ROADMAP.md` e gera as Issues no GitHub com critérios de aceitação.
4. **`dev` (Software Engineer):**
   - *Missão:* Implementação de código, resolução de bugs e criação de Pull Requests em branches dedicadas.
5. **`reviewer`:**
   - *Missão:* Arquiteto de software e gatekeeper de qualidade. Revê os PRs do `dev` focando-se em segurança, performance e arquitetura.
6. **`researcher`:**
   - *Missão:* Pesquisa exploratória na web, APIs de terceiros, concorrência e documentação.

## 4. Política de Dupla Identidade GitHub
- **Identidade Padrão (Leitura / Discovery):**
  - Autenticação via `RicardoVarzim` (`GH_TOKEN`).
  - Permite aos agentes ter visão abrangente e leitura irrestrita em todos os repositórios pessoais e da organização `Picado-Systems`.
- **Identidade de Agente (Escrita / Contribuição):**
  - Autenticação via `athoagent-oss` (`AGENT_GH_TOKEN`).
  - Utilizada estritamente em operações de escrita (`git commit`, `git push`, criação de branches, issues e PRs), garantindo rastreabilidade e autoria clara de automação.
