# Docker Skills for AI Agents

Skills para o Claude Code trabalhar com **Docker**: containers, imagens, Dockerfile, Compose, rede, otimização, latência, custo, Swarm, segurança e deploy. O conteúdo vem da documentação oficial (https://docs.docker.com) e cada skill cita a página de origem.

Complementa o plugin `docker-skills` (build-strategies, compose-patterns, guardrails, sandboxes), sem duplicar.

## Skills

| Skill | Para quê | Fonte | Status |
|---|---|---|---|
| `docker` | Roteador: `/docker <assunto> <pedido>` | este conjunto | pronta |
| `docker-first-steps` | Qual comando rodar primeiro e em que ordem; Linux sem sudo | Engine install, CLI reference | pronta |
| `docker-cli-essentials` | `ps`, `logs`, `exec`, `attach`, `inspect`, `cp`, `stats`, `events`, ciclo de vida | CLI reference | pronta |
| `docker-run-containers` | `docker run`: imagem, rede, volumes, env, restart, `--rm`, `--init`, códigos de saída | Running containers, CLI reference | pronta |
| `docker-images-registry` | Referência de imagem, `pull`, `tag`, `push`, `login`, `rmi`, `save`, `load`, digest | CLI reference | pronta |
| `docker-troubleshooting` | Daemon, códigos 125/126/127/137, OOM, restart em loop, DNS | Troubleshoot the daemon, CLI reference | pronta |
| `docker-dockerfile` | Instruções, CMD x ENTRYPOINT, boas práticas oficiais | Dockerfile reference, Best practices | pronta |
| `docker-multistage-builds` | Vários `FROM`, `COPY --from`, `--target`, legado x BuildKit | Multi-stage builds | pronta |
| `docker-buildkit-cache` | Invalidação, cache mounts, `.dockerignore`, `--cache-from/--cache-to` | Build cache, Cache backends, Build context | pronta |
| `docker-buildx-multiplatform` | amd64/arm64, QEMU, cross-compilation, drivers de builder | Multi-platform builds, Build drivers | pronta |
| `docker-base-images` | Escolher base, `scratch`, criar base com `docker import` | Base images, Best practices | pronta |
| `docker-compose` | `compose.yaml`, `up`/`down`, `depends_on`, env, merge, profiles, secrets, Watch | Compose docs, Compose file reference | pronta |
| `docker-compose-production` | Ajustes para produção, `-f` sobreposto, redeploy, servidor remoto | Use Compose in production | pronta |
| `docker-volumes-storage` | Volumes, bind mounts, tmpfs, `--mount` x `-v`, drivers, persistência | Storage, Compose volumes | pronta |
| `docker-networking` | bridge x rede do usuário, drivers, publicar portas, Compose networks, firewall/ufw | Networking, Port publishing, Packet filtering | pronta |
| `docker-resource-limits` | Memória, swap, CPU, `docker update`, `deploy.resources`, `docker stats` | Resource constraints, Runtime metrics | pronta |
| `docker-latency-tuning` | Só o que a doc afirma: rede host, volumes, tmpfs, logs `local`/non-blocking | Network drivers, Storage, Logging | pronta |
| `docker-image-size` | Multi-stage, base mínima, `.dockerignore`, apt, bind mount | Best practices, Multi-stage | pronta |
| `docker-cleanup-prune` | `system df`, todos os `prune`, filtros, GC do cache de build | Prune, CLI reference, Build GC | pronta |
| `docker-cost-optimization` | Só o que a doc afirma: cache em CI, limites de pull do Hub, imagens menores, disco | Cache, Build Cloud, Docker Hub pulls | pronta |
| `docker-swarm-setup` | Conceitos, portas, `swarm init`, join, tokens | Swarm overview, tutorial, join-nodes | pronta |
| `docker-swarm-services` | `service create/update/scale`, placement, rolling update, rollback | Swarm services, CLI reference | pronta |
| `docker-swarm-stacks` | `docker stack deploy`, Compose v3 legado, registry | Swarm stack-deploy | pronta |
| `docker-swarm-secrets-configs` | `docker secret` e `docker config`, rotação | Swarm secrets, configs | pronta |
| `docker-swarm-networking` | overlay, ingress, routing mesh, DNSRR | Swarm networking, ingress | pronta |
| `docker-swarm-operations` | quórum, drain, backup, recuperação, autolock | Swarm admin guide, manage-nodes | pronta |
| `docker-security-hardening` | Daemon, TLS/SSH, rootless, userns, capabilities, seccomp, `--privileged` | Engine security, rootless, userns-remap | pronta |
| `docker-secrets-management` | Build secrets, SSH mounts, secrets de runtime | Build secrets, Swarm secrets | pronta |
| `docker-supply-chain` | Imagens confiáveis, digest, SBOM, provenance, Scout, estado do DCT | Attestations, Scout, Trusted content | pronta |
| `docker-logging` | `docker logs`, drivers de log, rotação, non-blocking, dual logging | Logging, CLI reference | pronta |
| `docker-healthchecks` | `HEALTHCHECK`, Compose `healthcheck`/`depends_on`, restart policies | Dockerfile reference, Compose, restart policies | pronta |
| `docker-monitoring` | `docker stats`, `docker events`, métricas Prometheus do daemon | Runtime metrics, Prometheus, CLI | pronta |
| `docker-ci-cd` | GitHub Actions, cache, tags semver, teste antes do push, atestados | CI, GitHub Actions, Scout | pronta |
| `docker-deploy-single-host` | Compose em um servidor, redeploy, controle remoto por context/SSH | Compose production, contexts | pronta |
| `docker-dev-environments` | `compose watch`, Synchronized file shares | File watch, Desktop | pronta |
| `docker-testing-containers` | Testcontainers, teste da imagem no CI | Testcontainers, test-before-push | pronta |

Catálogo completo planejado (41 skills): fundamentos, build, Compose/dados/rede, otimização e latência, custo, Swarm, segurança, observabilidade e CI/CD/deploy. `docker-reverse-proxy-tls` ficou de fora: a documentação do Docker não cobre proxy reverso/TLS. `docker-startup-time` ficou de fora: nenhuma página consultada trata de tempo de subida. `docker-swarm-vs-kubernetes` ficou de fora: a documentação não traz essa comparação. `docker-deploy-cloud` ficou de fora: a doc diz que as integrações com ECS e ACI foram descontinuadas e não cobre DigitalOcean nem Cloud Run. Os 10 grupos (0 a 9) do catálogo foram percorridos. `docker-dockerfile-recipes` (Dockerfile por linguagem) ficou de fora por ora: a documentação oficial acessível não traz guias por linguagem.

Os tutoriais do Docker Learn (https://docs.docker.com/learn/) também são documentação oficial; `docker-supply-chain` usa um deles.

**Regra deste repositório:** cada skill cita as páginas de `docs.docker.com` que a originam. O que a doc não diz fica marcado como "a doc não diz" ou "não coberto", e não é afirmado.

## Instalação

```bash
./install.sh                      # todos os projetos (~/.claude/skills)
./install.sh /caminho/do/projeto  # um projeto só
```
