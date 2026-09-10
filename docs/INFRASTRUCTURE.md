# Infraestrutura & Serviços da VPS

## 1. Ambiente do Servidor
- **Sistema Operativo:** Debian Linux (VPS dedicada).
- **Diretório Base de Desenvolvimento:** `/home/ricardovarzim/dev`.
- **Configuração Hermes:** `~/.hermes` (perfis isolados em `~/.hermes/profiles/`).

## 2. Web Dashboard & Acesso Remoto
- **URL Pública:** `https://athos.ricardovarzim.pt`
- **Porto Local:** `127.0.0.1:9119` (Hermes Dashboard nativo).
- **Segurança da Camada Web:**
  - **Reverse Proxy:** Nginx com terminação SSL automática via Let's Encrypt (Certbot).
  - **Autenticação:** HTTP Basic Auth (`/etc/nginx/.htpasswd`) com credencial de acesso restrita.
  - **WebSockets:** Configuração com reescrita de cabeçalho `Origin: http://127.0.0.1:9119` e timeouts de 86400s para manter sessões interativas e terminais web estáveis.
- **Gestor de Processo (Systemd):**
  - Serviço: `hermes-dashboard.service` (`/etc/systemd/system/hermes-dashboard.service`).
  - Ativo no arranque (`enabled`) com reinício automático em caso de falha (`Restart=always`).

## 3. Automação Determinística (Briefing Matinal)
- **Script:** `~/.hermes/scripts/morning-briefing.py`
- **Gatilho:** Cronjob Hermes às **07:00 UTC** (dias úteis).
- **Execução:** Modo `--no-agent` (0 consumo de tokens LLM, execução direta em Python).
- **Canal de Entrega:** Mensagem formatada enviada diretamente para o chat do Telegram do Fundador, apresentando métricas do Kanban, cartões bloqueados que requerem decisão e resumo das atividades das últimas 24h.
