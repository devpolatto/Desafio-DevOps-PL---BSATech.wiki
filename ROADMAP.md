# Roadmap

**Current Milestone:** M5 — Security Baseline
**Status:** In Progress

---

## M5 — Security Baseline ⚡ CURRENT

**Goal:** Corrigir vulnerabilidades identificadas na análise estática da stack Nginx antes de qualquer merge adicional
**Priority:** CRITICAL — bloqueia merge de novas features enquanto SEC-001 (chave privada no git) não for resolvido

### Features

**F10: Nginx Security Hardening** — IN PROGRESS (branch: `security_nginx`)

- SEC-001: Remover certs versionados + .gitignore (CRÍTICO)
- SEC-002: Fixar imagem nginx com digest SHA (ALTO)
- SEC-003: `server_tokens off` (ALTO)
- SEC-004: Corrigir X-Forwarded-For forjável (ALTO)
- SEC-005: Content-Security-Policy para Ghost (ALTO)
- SEC-006: Remover X-XSS-Protection deprecated (ALTO)
- SEC-007–013: Hardening MÉDIO (bonus nesta branch)
- Spec: `.specs/features/security-nginx/spec.md`
- Tasks: `.specs/features/security-nginx/tasks.md`

---

## M1 — Core Infrastructure

**Goal:** `git clone + docker compose up` sobe Ghost + MySQL + Nginx com HTTPS funcionando
**Target:** Primeira entrega funcional — base para todo o resto

### Features

**F1: Docker Compose Base** — PLANNED

- Compose v2 com Ghost + MySQL
- Health checks e `depends_on` com condition `service_healthy`
- Volumes nomeados para persistência de dados (ghost_data, mysql_data)
- Rede interna isolada (`blog_network`)

**F2: Nginx com HTTPS** — PLANNED

- Certificado autoassinado via openssl (comandos documentados)
- Redirect HTTP (80) → HTTPS (443)
- Security headers: HSTS, X-Frame-Options, X-Content-Type-Options, CSP, Referrer-Policy
- Bloqueio de acesso a `.env`, `.git`, arquivos de config sensíveis
- Proxy reverso para o Ghost na porta interna

**F3: Gestão de Segredos** — PLANNED

- `.env.example` com todas as variáveis necessárias (sem valores reais)
- `.env` no `.gitignore`
- Documentação de como configurar antes do `docker compose up`

---

## M2 — Imagem Custom + Automação de Banco

**Goal:** Imagem própria no Docker Hub; backup e restore automatizados e testáveis

### Features

**F4: Imagem Docker Custom** — PLANNED

- `Dockerfile` para Nginx com configuração embutida
- Build, tag e push para Docker Hub documentados
- `docker-compose.yml` consome a imagem do registry público

**F5: Backup e Restore** — PLANNED

- `scripts/backup.sh` — dump MySQL com timestamp, compactado, salvo em `./backups/`
- `scripts/restore.sh` — restaura a partir de arquivo informado como argumento
- Documentação passo a passo do restore no README
- Teste reproduzível: criar post → backup → dropar dados → restore → verificar post

---

## M3 — Observabilidade e Alertas

**Goal:** Prometheus + Grafana operacionais com alertas disparáveis por automação

### Features

**F6: Monitoramento** — PLANNED

- Prometheus coletando métricas: mysqld-exporter, node-exporter, cadvisor, nginx-exporter
- Grafana com datasource Prometheus pré-configurado (provisioning via arquivos)
- Dashboard importado para MySQL, Node e containers
- Acesso Grafana em `https://localhost/grafana` ou porta dedicada

**F7: Alertas** — PLANNED

- AlertManager configurado com regras: serviço down, disco > 80%, memória > 85%, volume cheio
- `scripts/trigger-alerts.sh` — script que força condições de alerta (ex: preenche volume com `dd`)
- Documentação de como validar os alertas disparados

---

## M4 — Testes e CI/CD

**Goal:** Ambiente validável automaticamente; pipeline CI funcionando no GitHub

### Features

**F8: Smoke Tests** — PLANNED

- `scripts/test-environment.sh` — assertions via `curl` e `docker inspect`
- Verifica: Ghost responde 200, Nginx redireciona HTTP→HTTPS, Grafana acessível, MySQL responde ao healthcheck
- Saída colorida com PASS/FAIL por verificação

**F9: CI Pipeline** — DONE

- GitHub Actions: `.github/workflows/pr-checks.yml`
- Valida título do PR contra padrão Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `ci:`, `refactor:`
- YAML lint em todos os arquivos `.yml` do projeto (`ibiqlik/action-yamllint@v3`, config `.yamllint.yml`)
- Dois jobs paralelos no mesmo trigger de PR: `validate-title` + `yaml-lint`

---

## Future Considerations

- Let's Encrypt com certbot quando houver domínio real
- Notificações de alerta via Slack/PagerDuty
- Log aggregation (Loki + Promtail)
- Renovação automática de certificado
