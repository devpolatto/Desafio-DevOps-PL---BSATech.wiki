# BSATech DevOps Challenge — Overview

**Vision:** Ambiente de produção containerizado para um blog Ghost, demonstrando domínio de práticas DevOps: orquestração de containers, segurança, observabilidade, backup e CI/CD.
**For:** Avaliadores técnicos da BSATech validando competência em DevOps Pleno.
**Solves:** Demonstrar que o candidato consegue entregar um ambiente production-ready completo — do `git clone` ao ambiente funcional — com segurança, monitoramento, automação e documentação.

## Goals

- [ ] Ambiente completo sobe com `git clone + docker compose up` sem etapas manuais ocultas
- [ ] Nenhuma credencial exposta no repositório (segredos via Docker secrets ou `.env` fora do git)
- [ ] Todos os serviços possuem health checks e ordem de inicialização correta
- [ ] Nginx serve HTTPS com certificado funcional e headers de segurança
- [ ] Monitoramento com alertas disparáveis de forma automatizada e comprovável
- [ ] Backup e restore do banco testáveis e documentados
- [ ] Pipeline de CI valida títulos de PR com commits semânticos
- [ ] README explica todas as decisões técnicas e comandos relevantes

## Tech Stack

**Core:**

- Blog: Ghost (Node.js) — preferência explicitada no desafio
- Database: MySQL 8.x (compatibilidade nativa com Ghost)
- Reverse Proxy: Nginx (latest stable)
- Container Orchestration: Docker Compose v2 (sintaxe `services:`, sem `version:`)
- Monitoring: Prometheus + Grafana
- Exporter: mysqld-exporter, node-exporter, cadvisor

**Key dependencies:**

- `docker-compose` v2 (plugin nativo do Docker CLI)
- `openssl` — geração de certificado autoassinado
- `bash` — scripts de backup/restore
- `GitHub Actions` — pipeline CI
- `Docker Hub` — registro público para imagem custom

## Scope

**v1 includes:**

- Docker Compose completo: Ghost + MySQL + Nginx + Prometheus + Grafana + exporters
- Nginx: HTTPS, redirect HTTP→HTTPS, cert autoassinado, security headers, bloqueio de arquivos sensíveis
- Imagem Docker custom publicada no Docker Hub (Nginx com config embutida)
- Gestão de segredos via `.env.example` + `.env` no `.gitignore` ou Docker secrets
- Scripts shell: `backup.sh` e `restore.sh` com documentação e teste
- Alertas Prometheus: disco, volume, serviço down, memória — com script para forçar condição
- Testes de smoke pós-subida (curl + healthcheck assertions)
- GitHub Actions: validação de PR titles via commit semântico

**Explicitly out of scope:**

| Feature | Reason |
|---|---|
| Let's Encrypt (certbot) em produção | Requer domínio real; autoassinado suficiente para o desafio com documentação dos comandos |
| Kubernetes / Helm | Desafio especifica docker-compose |
| Multi-environment (staging/prod) | Fora do escopo do desafio |
| CDN / Load Balancer externo | Complexidade além do solicitado |
| Autenticação MFA no Ghost admin | Funcionalidade de produto, não infraestrutura |

## Constraints

- Timeline: Entrega como desafio técnico (prazo a definir pelo candidato)
- Technical: Ambiente deve funcionar em máquina com Docker + Docker Compose v2 instalados; certificado autoassinado (navegador mostrará aviso — documentado)
- Resources: Sem custo de infraestrutura externa; tudo local via containers
