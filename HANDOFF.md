# Handoff

**Date:** 2026-06-06T21:30:00Z
**Feature:** nenhuma ativa
**Status:** três features mergeadas na sessão de hoje; projeto sem blocker

---

## Completed ✓ (sessão atual)

- **security-nginx** (branch `security_nginx` → `master`)
  - SEC-001: `nginx/certs/` confirmado fora do git (`.gitignore` já cobria)
  - SEC-002: `nginx/Dockerfile` — imagem fixada com digest SHA256 (`nginx:1.27-alpine@sha256:656...`)
  - SEC-003: `server_tokens off` — versão nginx não exposta
  - SEC-004: `X-Forwarded-For $remote_addr` — forja de IP de origem bloqueada
  - SEC-005: `Content-Security-Policy` compatível com Ghost admin
  - SEC-006: `X-XSS-Protection "0"` — header deprecated removido
  - SEC-007: `server_name localhost` — catch-all eliminado
  - SEC-008: rate limiting `limit_req_zone` em `location /ghost/`
  - SEC-009: `location ~/\.` genérico substitui blocklist parcial de dotfiles
  - SEC-010: cert reduzido de 3650 → 365 dias; `2>/dev/null` removido do openssl
  - SEC-011: geração de `dhparam.pem` 2048 bits no entrypoint; `ssl_dhparam` na config
  - SEC-012: `proxy_hide_header X-Powered-By/Server` nos location blocks
  - SEC-013: `security_opt: no-new-privileges:true` no service nginx do compose
  - Gate: 10/10 smoke tests PASS

- **yaml-lint** (branch → `master`)
  - `.yamllint.yml` na raiz — line-length 120 (warning), truthy sem aspas, document-start desabilitado
  - `pr-title-check.yml` renomeado e consolidado em `.github/workflows/pr-checks.yml`
  - Dois jobs paralelos no mesmo trigger de PR: `validate-title` + `yaml-lint`
  - Lint local limpo (1 warning de line-length em `rules.yml`, não bloqueia)

---

## Pending (Deferred Ideas restantes)

| Ideia | Notas |
|---|---|
| **Pipeline SAST** | Trivy (imagens Docker) + Checkov (IaC/Compose); bloquear merge em CRITICAL |
| **Observabilidade Ghost/Nginx** | `nginx-prometheus-exporter` + `blackbox-exporter`; alertas por disponibilidade HTTP |
| **Log aggregation (Loki + Promtail)** | Capturado na especificação inicial |
| **Renovação automática de certificado** | Cron interno no entrypoint |
| **Notificação de alerta via webhook** | Slack/Discord no AlertManager |
| **Healthcheck endpoint customizado no Ghost** | Endpoint dedicado em vez de raiz |

---

## Blockers

Nenhum.

---

## Context

- Branch ativa: nenhuma (`master` é a base)
- Docker Hub: `devpolatto/devops-challenge-nginx` — `docker-publish.yml` cuida do build/push por path filter em `nginx/`
- Imagem nginx: rebuildar e republicar após mudanças de Dockerfile/nginx.conf/entrypoint
- Decisões arquiteturais: `.specs/project/STATE.md` (AD-001 a AD-007)
- `.env` não existe no repo — gerado pelo `scripts/setup-env.sh`
- `nginx/certs/` não versionado — gerado pelo entrypoint na primeira subida (cert + dhparam)
