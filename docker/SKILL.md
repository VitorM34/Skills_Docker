---
name: docker
description: Ponto de entrada das skills de Docker. Recebe o assunto como argumento (ex.: /docker swarm crie um cluster com 3 managers, /docker build reduza minha imagem) e carrega as skills certas - primeiros comandos, containers, imagens, Dockerfile, Compose, rede, volumes, otimização, latência, custo, Swarm, segurança e deploy. Use quando o usuário chamar /docker ou pedir qualquer coisa que envolva Docker.
---

# Docker: roteador

Esta skill **não tem regras próprias de comando**. Ela decide quais skills aplicar. Toda regra vem da documentação oficial (https://docs.docker.com); cada skill cita a página de origem.

**Regra de fidelidade:** se uma flag, saída ou comportamento não está na documentação oficial, não afirme. Diga que não confirmou, ou consulte `docker <comando> --help` e a página do comando em https://docs.docker.com/reference/cli/docker/.

## Passo 1: descobrir o contexto antes de agir

1. `docker info`: a doc de troubleshooting o chama de forma independente de sistema operacional para checar se o Docker está rodando. (ver `docker-first-steps`)
2. Olhe o projeto: `Dockerfile`, `compose.yaml` / `docker-compose.yml`, `.dockerignore`, `.github/workflows`. **O que já existe no projeto vem primeiro.**
3. Se o pedido mexe em dados ou no cluster (remover, `prune`, `compose down -v`, `swarm leave`), diga ao usuário o que será removido antes de rodar.

## Passo 2: escolher a skill pelo assunto

| Quando o pedido é… | Skill |
|---|---|
| "por onde começo", instalar, primeiros comandos, ordem dos comandos | `docker-first-steps` |
| comandos do dia a dia (`ps`, `logs`, `exec`, `inspect`) | `docker-cli-essentials` |
| criar e rodar container, `docker run`, portas, env, restart | `docker-run-containers` |
| imagens, tags, push, registry | `docker-images-registry` |
| container não sobe, cai, OOM, erro | `docker-troubleshooting` |
| escrever ou revisar Dockerfile, multi-stage, cache, multi-plataforma | `docker-dockerfile`, `docker-multistage-builds`, `docker-buildkit-cache`, `docker-buildx-multiplatform`, `docker-base-images` |
| Compose | `docker-compose`, `docker-compose-production` |
| volumes, persistência, rede, portas, firewall | `docker-volumes-storage`, `docker-networking` (proxy reverso/TLS: a doc do Docker não cobre; diga isso ao usuário) |
| limites de CPU/memória, desempenho, latência, tamanho de imagem | `docker-resource-limits`, `docker-latency-tuning` (só o que a doc afirma; não há guia oficial de latência), `docker-image-size` (tempo de subida: a doc não cobre; diga isso) |
| custo, limpeza de disco, `prune` | `docker-cleanup-prune`, `docker-cost-optimization` (a doc não tem guia de custo de nuvem; diga isso) |
| Swarm: criar cluster, nós, tokens | `docker-swarm-setup` |
| Swarm: serviços, rolling update, rollback | `docker-swarm-services` |
| Swarm: `stack deploy` | `docker-swarm-stacks` |
| Swarm: secrets e configs | `docker-swarm-secrets-configs` |
| Swarm: rede, overlay, routing mesh, portas | `docker-swarm-networking` |
| Swarm: quórum, drain, backup, recuperação | `docker-swarm-operations` (Swarm vs. Kubernetes: a doc não compara; diga isso) |
| segurança, rootless, capabilities, TLS do daemon | `docker-security-hardening` |
| segredos de build e runtime | `docker-secrets-management` |
| scan, SBOM, imagens confiáveis, Scout | `docker-supply-chain` (DCT está sendo aposentado; ver a skill) |
| Bake, `docker-bake.hcl`, vários builds de uma vez, matrix de builds | `docker-bake` |
| lint do Dockerfile, `docker build --check`, regras de build checks | `docker-build-checks` |
| Docker Hub: repositório, tags imutáveis, webhooks, acesso, limites, espelho do Hub | `docker-hub` |
| Docker Hardened Images, `dhi.io`, imagem hardened, distroless, `docker dhi` | `docker-hardened-images` |
| logs, rotação de logs | `docker-logging` |
| healthcheck, restart policy, ordem de subida | `docker-healthchecks` |
| métricas, stats, eventos, Prometheus | `docker-monitoring` (a doc não cobre dashboards nem alertas; diga isso) |
| CI/CD, GitHub Actions | `docker-ci-cd` |
| deploy em um servidor, context remoto | `docker-deploy-single-host` |
| deploy em nuvem (ECS, App Platform, Cloud Run) | sem skill: a doc diz que as integrações ECS/ACI foram descontinuadas; diga isso e use ferramentas da nuvem (ex.: skills de Terraform) |
| hot reload, `compose watch` | `docker-dev-environments` |
| testes, Testcontainers | `docker-testing-containers` |

Se não houver skill para o assunto, **diga isso ao usuário** e siga com a documentação oficial.

Para criar a infraestrutura em nuvem que vai rodar os containers (servidores, rede, load balancer), use `/devops` e `/terraform` do repositório `skills-terraform`.

## Comandos que removem coisas: avise o usuário antes de rodar

O que cada um faz, conforme a página do comando:

| Comando | O que a doc diz |
|---|---|
| `docker system prune` | Remove containers parados, redes sem uso, imagens dangling e **build cache** sem uso. Pede confirmação (`[y/N]`); `-f` desliga o pedido. Por padrão **não** remove volumes, "to prevent important data from being deleted" |
| `docker system prune -a` | Além do acima, remove **todas** as imagens sem uso, não só as dangling |
| `docker system prune --volumes` | Inclui também os volumes **anônimos** sem uso |
| `docker volume prune` | Remove volumes locais sem uso; por padrão só os anônimos. Com `-a`, também os nomeados |
| `docker compose down` | Por padrão remove só: containers dos serviços, redes declaradas em `networks` e a rede default. Volumes anônimos não são removidos. Redes e volumes `external` nunca são removidos |
| `docker compose down -v` | Remove também os volumes nomeados declarados em `volumes` e os volumes anônimos dos containers |
| `docker rm -f` | Força a remoção de um container em execução; o processo principal recebe `SIGKILL` |
| `docker swarm leave --force` | Faz o nó sair ignorando avisos. Em um manager, **não reconfigura o swarm para manter quórum**. A forma segura: rebaixar o manager a worker e sair sem `--force`. Use `--force` só quando o swarm não será mais usado, como num swarm de um nó |

## Regras de escrita de código (cada uma vem da doc)

- **Segredo não vai em build arg nem em variável de ambiente.** A doc de build secrets: "Build arguments and environment variables are inappropriate for passing secrets to your build, because they persist in the final image." Use secret mounts ou SSH mounts.
- **Fixe a versão da imagem base.** A doc de best practices explica que tags são mutáveis (o publicador pode apontá-las para outra imagem) e que, para integridade total da cadeia de suprimentos, dá para fixar por **digest** (`FROM alpine:3.21@sha256:...`). O custo, segundo a doc: você abre mão de correções de segurança automáticas; ela sugere o Dependabot para atualizar tags e digests.
- **Porta publicada fica pública.** A doc de port publishing: publicar portas é "insecure by default"; a porta fica disponível ao mundo externo, não só ao host. Com `127.0.0.1` na flag (`-p 127.0.0.1:8080:80`), só o próprio host acessa.

Fontes:
- https://docs.docker.com/reference/cli/docker/system/prune/
- https://docs.docker.com/reference/cli/docker/volume/prune/
- https://docs.docker.com/reference/cli/docker/compose/down/
- https://docs.docker.com/reference/cli/docker/container/rm/
- https://docs.docker.com/reference/cli/docker/swarm/leave/
- https://docs.docker.com/build/building/secrets/
- https://docs.docker.com/build/building/best-practices/
- https://docs.docker.com/engine/network/port-publishing/
- https://docs.docker.com/engine/daemon/troubleshoot/
