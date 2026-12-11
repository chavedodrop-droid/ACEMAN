# Agente WhatsApp CRM 24/7 (UAZAPI + OpenRouter + Supabase)

CRM de atendimento/vendas com IA no WhatsApp. O **Flask** recebe mensagens via webhook da
**UAZAPI** (gateway WhatsApp), responde com LLM servido pela **OpenRouter** e permite que
operadores humanos assumam o atendimento por uma **SPA React**. Dados ficam no **Supabase**
(Postgres + Auth Google).

## Sumário

- [Arquitetura](#arquitetura)
- [Requisitos](#requisitos)
- [Setup](#setup)
- [Desenvolvimento](#desenvolvimento)
- [Produção 24/7 (Windows)](#produção-247-windows)
- [Docker](#docker)
- [Webhook e segredo](#webhook-e-segredo)
- [Papéis e segurança](#papéis-e-segurança)
- [Function calling (tools)](#function-calling-tools)
- [Testes](#testes)
- [Trocar de modelo](#trocar-de-modelo)
- [Roadmap / futuro](#roadmap--futuro)

## Arquitetura

```
WhatsApp ──► UAZAPI ──webhook──► Flask (app.py)
                                     │  buffer de debounce (8s) + lock por conversa
                                     ▼
                              OpenRouter (llm.py, tools + JSON estruturado)
                                     │
                              Supabase (mensagens, perfis, knowledge, config)
                                     ▲
Operador humano ──► React SPA ──REST /api──┘
```

Principais módulos do backend:

| Arquivo | Responsabilidade |
|---|---|
| `app.py` | Webhook, debounce, turno da IA (`handle_flush`), envio com digitação simulada |
| `crm_api.py` | Toda a REST API (`/api/*`): conversas, config, knowledge, instâncias |
| `auth.py` | JWT do Supabase, allowlist de e-mails, papéis `admin`/`operator` |
| `llm.py` | Cliente OpenRouter, prompt da empresa, tools e loop de function calling |
| `db.py` | Cliente PostgREST do Supabase (service role) |
| `uazapi.py` | Wrapper REST da UAZAPI (texto, presença, reação, instâncias, webhook) |
| `buffer.py` / `memory.py` | Debounce por conversa / histórico em RAM + persistência |
| `runtime_config.py` | Config singleton (`agent_config`) com cache de 5s |
| `ops_monitor.py` | Métricas: webhooks, mensagens processadas, erros, probes |
| `watchdog_runner.py` | Supervisão 24/7 do servidor com healthcheck e backoff |

Frontend (`frontend/`): React 19 + TypeScript + Vite + Tailwind 4 + React Router 7 +
`@supabase/supabase-js`. Telas: Login (Google), Inbox (lista + chat + perfil), Configurações
(empresa/guardrails/prompt/knowledge), Conexões (QR multi-instância) e Monitor 24/7.

## Requisitos

- Python 3.12
- Node.js 20+ (build do frontend)
- Projeto Supabase
- Instância UAZAPI (https://uazapi.com)
- Chave OpenRouter (https://openrouter.ai/keys)

## Setup

### 1. Banco de dados (Supabase)

No **SQL Editor** do Supabase, execute o conteúdo de [`schema.sql`](schema.sql). Cria:

- `messages`, `client_profiles`, `knowledge_base`
- `crm_users`, `whatsapp_instances`, `agent_config`, `conversations`
- RLS com policies para `is_crm_user()` (o backend usa service role)

### 2. Variáveis de ambiente

```bash
cp .env.example .env
```

Preencha no `.env`:

| Variável | Descrição |
|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Projeto Supabase |
| `SUPABASE_JWT_SECRET` | (opcional) validação local ultra-rápida de JWT |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | LLM (modelos `:free` em openrouter.ai/models) |
| `UAZAPI_BASE_URL`, `UAZAPI_INSTANCE_TOKEN` | Instância UAZAPI padrão |
| `UAZAPI_ADMIN_TOKEN` | (opcional) provisionar instâncias pelo CRM |
| `PUBLIC_BASE_URL` | URL pública HTTPS p/ auto-configurar webhooks |
| `ALLOWED_CRM_EMAILS` | Allowlist de e-mails Google (recomendado em produção) |
| `ALLOW_OPEN_GOOGLE_SIGNUP` | `false` em produção (default `false`) |
| `WEBHOOK_SECRET` | (opcional) exige segredo nos webhooks da UAZAPI |
| `PORT`, `BUFFER_SECONDS`, `MAX_HISTORY`, `SYSTEM_PROMPT` | Operação do agente |
| `CRM_THREADS`, `CRM_SERVER_RUNTIME` | (opcional) tuning/telemetria do WSGI |

### 3. Dependências Python

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

## Desenvolvimento

```bash
# Terminal 1 — backend (porta 5000)
python app.py

# Terminal 2 — frontend (porta 5173, com proxy /api → :5000)
cd frontend
npm install
npm run dev
```

Abra http://localhost:5173 e entre com Google.

## Produção 24/7 (Windows)

```powershell
.\start_24x7.ps1
```

O script ativa o `.venv`, builda o frontend (se `frontend/dist` não existir) e inicia o
`watchdog_runner.py`, que superviciona `server.py` (Waitress, 16 threads) e reinicia após
3 healthchecks consecutivos com backoff (`2s, 5s, 10s, 30s`). Logs rotativos em `logs/`.

## Docker

```bash
docker compose up -d --build
```

Build multi-stage (Node → Python), `HEALTHCHECK` no `/api/health`, `restart: unless-stopped`
e publicação da porta `${PORT:-5000}`. O container escuta na 5000 internamente (independente
de `PORT` no `.env`).

## Webhook e segredo

Aponte o webhook da instância UAZAPI para `{PUBLIC_BASE_URL}/webhook/{instance_id}`.
O CRM configura isso automaticamente ao conectar (rota `POST /api/instances/<id>/webhook`).

Se `WEBHOOK_SECRET` estiver definido no `.env`:

- A URL configurada passa a incluir `?secret=...`
- O backend valida `?secret=` **ou** o header `x-webhook-secret` (comparação constant-time)
- Requisições sem/segredo errado recebem `401 WEBHOOK_SECRET_INVALID`

> Troque o segredo exige reconfigurar o webhook nas instâncias (botão "Configurar Webhook").

## Papéis e segurança

- **Login**: Google OAuth via Supabase Auth (PKCE); sessão em `localStorage`
- **Allowlist**: `ALLOWED_CRM_EMAILS` bloqueia e-mails não liberados (`403 EMAIL_NOT_ALLOWED`)
- **Cadastro aberto**: controlado por `ALLOW_OPEN_GOOGLE_SIGNUP` (default `false`)
- **Papéis**:
  - `admin` — tudo (primeiro usuário e allowlist viram admin)
  - `operator` — inbox, envio manual, atribuição, knowledge; **não** pode gerenciar
    instâncias nem alterar `PUT /api/agent-config` (`403 ADMIN_REQUIRED`)
- **Segredos**: `instance_token` sempre mascarado na API; `whatsapp_instances` sem policy
  RLS (só o backend service role acessa); service-role/OpenRouter key nunca saem na API
- **Webhook**: ver `WEBHOOK_SECRET` acima

## Function calling (tools)

O `llm.py` expõe `TOOLS` (formato OpenAI) e executa um loop de até **3 rodadas** de
`tool_calls` antes de pedir o JSON final. Tools atuais (somente leitura):

- `search_knowledge(query, business_area?)` — busca na base de conhecimento
- `get_client_profile()` — perfil comercial completo do cliente da conversa

Para adicionar uma tool:

1. Descreva no schema em `llm.TOOLS` (`llm.py`)
2. Trate o nome em `_execute_tool()` (retorne JSON string)
3. Se a tool falhar, o erro vira `{"error": ...}` para o modelo — nunca quebre a resposta

Se o modelo não suportar tools, o loop cai automaticamente para uma chamada simples.

## Testes

```bash
pip install -r requirements-dev.txt
python -m pytest
```

Cobertura: debounce do buffer, extração JSON/loop de tools, auth (allowlist, papéis,
signup), webhook (segredo, persistência com bot pausado, filtro de grupos) e endpoints
(403 admin-only, atribuição, máscara de tokens).

## Trocar de modelo

Altere `OPENROUTER_MODEL` no `.env` (lista em https://openrouter.ai/models) ou use a tela
**Prompt & Motor LLM** do CRM (que grava em `agent_config` no banco) — sem tocar no código.

## Roadmap / futuro

Ideias documentadas, ainda **não implementadas**:

- Receber/baixar mídia (`/send/download-media`, `/send/image`, `/send/audio`)
- Menus e botões interativos (`/send/menu`)
- Suporte a grupos (hoje o filtro `isGroup` descarta)
- Webhook com verificação de assinatura nativa da UAZAPI (além do segredo na URL)
