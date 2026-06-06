# State

**Last Updated:** 2026-06-06T21:30:00Z
**Current Work:** nenhum — yaml-lint mergeada (F9 atualizada no ROADMAP). Próxima sessão: SAST pipeline ou observabilidade Ghost/Nginx.

---

## Recent Decisions (Last 60 days)

### AD-001: Ghost em vez de WordPress (2026-06-04)

**Decision:** Usar Ghost (Node.js) como plataforma de blog
**Reason:** Desafio indica preferência explícita por Ghost; stack mais moderna e leve
**Trade-off:** WordPress tem ecossistema maior e documentação mais vasta para Docker
**Impact:** Imagem `ghost:latest` (Alpine-based), porta interna 2368, necessita MySQL 8.x

### AD-002: MySQL 8.x como banco de dados (2026-06-04)

**Decision:** MySQL 8.x (não MariaDB)
**Reason:** Ghost tem compatibilidade nativa e testada com MySQL; MariaDB pode ter divergências em versões recentes
**Trade-off:** MariaDB tem licença mais permissiva e é ligeiramente mais leve
**Impact:** Imagem `mysql:8.0`, variável `database__client=mysql` no Ghost

### AD-003: Certificado autoassinado (não Let's Encrypt) (2026-06-04)

**Decision:** Usar certificado autoassinado gerado via openssl para HTTPS
**Reason:** Let's Encrypt requer domínio público real e acesso externo; ambiente local de desafio não possui isso
**Trade-off:** Navegador exibirá aviso de segurança (aceitável, documentado no README)
**Impact:** Comandos openssl documentados; curl nos testes usará `-k` (insecure)

### AD-004: Imagem custom baseada em Nginx oficial (2026-06-04)

**Decision:** Criar Dockerfile para Nginx com configuração embutida, publicar no Docker Hub
**Reason:** Desafio exige imagem própria em registro público; Nginx é o componente mais customizado
**Trade-off:** Ghost e MySQL usam imagens oficiais (adequado, sem customização necessária)
**Impact:** Dockerfile em `nginx/Dockerfile`, config em `nginx/nginx.conf`, publicado como `<dockerhub-user>/bsatech-nginx`

### AD-005: Secrets via .env + .gitignore (2026-06-04)

**Decision:** Usar arquivo `.env` com `.env.example` no repositório; `.env` no `.gitignore`
**Reason:** Docker secrets requer Docker Swarm mode; para Compose standalone, `.env` é o padrão e mais simples para o avaliador reproduzir
**Trade-off:** Docker secrets seria mais robusto para produção real, mas adiciona complexidade desnecessária
**Impact:** `cp .env.example .env` como único passo manual pré `docker compose up`

### AD-007: Certificado SSL gerado via entrypoint do container (2026-06-04)

**Decision:** O `nginx/docker-entrypoint.sh` gera o certificado autoassinado na primeira subida se `cert.pem` não existir; certs gitignored.
**Reason:** Garantir `git clone + docker compose up` sem nenhum pré-requisito manual; certs não são segredos mas são material criptográfico gerado por ambiente.
**Trade-off:** Arquivos gerados em bind-mount ficam owned por `root` no host (quirk do Docker); aceitável para o desafio. Volume sem `:ro` para permitir escrita na primeira run.
**Impact:** `nginx/Dockerfile` inclui `apk add openssl` + entrypoint customizado; `docker-compose.yml` monta `./nginx/certs` sem `:ro`.

### AD-006: AlertManager para alertas Prometheus (2026-06-04)

**Decision:** Usar Prometheus + AlertManager para alertas, não Grafana Alerting
**Reason:** Prometheus AlertManager é o padrão da indústria; Grafana Alerting requer backend externo para funcionar de forma confiável
**Trade-off:** Mais um container (alertmanager), mas arquitetura mais idiomática
**Impact:** `docker-compose.yml` inclui `alertmanager` service; regras em `monitoring/alerts/`

---

## Active Blockers

_(Nenhum no momento)_

---

## Lessons Learned

_(Vazio — projeto recém iniciado)_

---

## Quick Tasks Completed

| # | Description | Date | Commit | Status |
|---|---|---|---|---|
| — | — | — | — | — |

---

## Deferred Ideas

- [ ] Log aggregation com Loki + Promtail — Capturado durante: especificação inicial
- [ ] Renovação automática de certificado com cron interno — Capturado durante: especificação inicial
- [ ] Notificação de alerta via webhook (Slack/Discord) — Capturado durante: especificação inicial
- [ ] Healthcheck endpoint customizado no Ghost — Capturado durante: especificação inicial
- [ ] Observabilidade de Ghost e Nginx — Capturado durante: T12 (trigger-alerts). Ghost e Nginx não são scrape targets do Prometheus; parar esses serviços não dispara alerta nenhum. Pontos a debater: (1) nginx-prometheus-exporter para métricas de requests/latência/status codes; (2) blackbox-exporter para healthcheck HTTP externo do Ghost (simula o usuário, não o processo); (3) alertas baseados em disponibilidade HTTP em vez de métricas de processo.
- [ ] YAML Lint no pipeline de PR — Capturado durante: T15 (README). O workflow `pr-title-check.yml` valida apenas o título do PR; não há validação de sintaxe dos arquivos `.yml` do projeto (docker-compose, prometheus, grafana, alertmanager, workflows). Candidatos: `yamllint` com config customizada (tolerância a line-length nos arquivos de dashboard JSON) ou `action-yamllint` no marketplace. Ponto de atenção: dashboards Grafana baixados do grafana.com podem ter linhas longas — regra `line-length` precisará de exceção para `monitoring/grafana/dashboards/`.
- [ ] Pipeline de segurança SAST — Capturado durante: T15 (README). Não há nenhuma análise estática de segurança no CI. Pontos a debater: (1) **Trivy** para scan de imagens Docker (vulnerabilidades em pacotes da imagem nginx:alpine) e IaC scan dos arquivos Terraform em `infra/`; (2) **Checkov** como alternativa para IaC + Docker Compose (verifica boas práticas de segurança no compose, ex: containers privilegiados, bind mounts sensíveis); (3) **GitHub Advanced Security / CodeQL** se o repositório for elegível. Trigger sugerido: push em `master` ou PR — bloquear merge se severity CRITICAL.

---

## Todos

- [x] Confirmar versão do Ghost → `ghost:5-alpine`
- [x] Porta do Grafana → porta dedicada `3000`
- [x] Docker Hub → `devpolatto/devops-challenge-nginx`
- [x] Descomissar serviços de monitoramento no `docker-compose.yml` (estão comentados — aguardando T07-T09)
- [x] Criar configs de monitoramento antes de descomentar os serviços no compose

---

## Preferences

**Model Guidance Shown:** never
