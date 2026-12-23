# Skills Docker

Biblioteca de **40 skills de Docker para agentes de código** (Claude Code, e outras ferramentas que leem `SKILL.md`), em português, escrita **a partir da documentação oficial** (https://docs.docker.com). Cobre containers, imagens, Dockerfile, Compose, rede, volumes, otimização, latência, custo, Docker Swarm, segurança, Docker Hub, observabilidade, CI/CD e deploy.

> **Regra do repositório: nada inventado.** Cada skill lista no topo as páginas de `docs.docker.com` que a originam. O que a documentação não diz fica marcado como "a doc não diz" ou "não coberto", e não é afirmado. Onde a própria doc se contradiz, a skill mostra os dois lados.

## Sumário

- [Início rápido](#início-rápido)
- [Como pedir as coisas](#como-pedir-as-coisas)
- [Catálogo de skills](#catálogo-de-skills)
- [Como instalar em cada ferramenta](#como-instalar-em-cada-ferramenta)
- [Como as skills são escritas](#como-as-skills-são-escritas)
- [O que ficou de fora e por quê](#o-que-ficou-de-fora-e-por-quê)
- [Limites e honestidade](#limites-e-honestidade)
- [Contribuir e manter atualizado](#contribuir-e-manter-atualizado)

## Início rápido

```bash
git clone https://github.com/VitorM34/Skills_Docker.git
cd Skills_Docker
./install.sh            # instala para todos os seus projetos (~/.claude/skills)
```

O script cria **symlinks**, não copia nada: um `git pull` no clone atualiza as skills instaladas. Depois, abra o Claude Code e rode `/skills` para conferir.

Para instalar só em um projeto:

```bash
./install.sh /caminho/do/projeto     # -> /caminho/do/projeto/.claude/skills
```

## Como pedir as coisas

Você pode chamar uma skill pelo nome ou deixar o agente escolher pela descrição.

```text
/docker swarm crie um cluster com 3 managers e 2 workers
/docker-dockerfile revise este Dockerfile
/docker-troubleshooting o container sai com código 137
/docker-hub quero tornar as tags de release imutáveis
```

`/docker <assunto> <pedido>` é o **roteador**: ele indica qual skill responde ao assunto. Se você não souber o nome da skill, use `/docker` e descreva o que precisa.

## Catálogo de skills

### Fundamentos e CLI

| Skill | Para quê |
|---|---|
| [`docker`](docker/SKILL.md) | Roteador: `/docker <assunto> <pedido>` leva ao skill certo |
| [`docker-first-steps`](docker-first-steps/SKILL.md) | Qual comando rodar primeiro e em que ordem; Linux sem `sudo` |
| [`docker-cli-essentials`](docker-cli-essentials/SKILL.md) | `ps`, `logs`, `exec`, `attach`, `inspect`, `cp`, `stats`, `events`, ciclo de vida |
| [`docker-run-containers`](docker-run-containers/SKILL.md) | `docker run`: imagem, rede, volumes, env, restart, `--rm`, `--init`, códigos de saída |
| [`docker-troubleshooting`](docker-troubleshooting/SKILL.md) | Daemon que não responde, códigos 125/126/127/137, OOM, restart em loop, DNS |

### Imagens e build

| Skill | Para quê |
|---|---|
| [`docker-dockerfile`](docker-dockerfile/SKILL.md) | Instruções, `CMD` x `ENTRYPOINT`, boas práticas oficiais |
| [`docker-multistage-builds`](docker-multistage-builds/SKILL.md) | Vários `FROM`, `COPY --from`, `--target`, legado x BuildKit |
| [`docker-buildkit-cache`](docker-buildkit-cache/SKILL.md) | Invalidação de cache, cache mounts, `.dockerignore`, `--cache-from`/`--cache-to` |
| [`docker-buildx-multiplatform`](docker-buildx-multiplatform/SKILL.md) | amd64/arm64, QEMU, cross-compilation, drivers de builder |
| [`docker-bake`](docker-bake/SKILL.md) | `docker buildx bake`: `docker-bake.hcl`, targets e groups, herança, variáveis, matrix, overrides, Compose, definição remota |
| [`docker-build-checks`](docker-build-checks/SKILL.md) | Lint do Dockerfile: `docker build --check`, as 21 regras, `check=error=true`, `check=skip` |
| [`docker-base-images`](docker-base-images/SKILL.md) | Escolher a base, `scratch`, criar base com `docker import` |
| [`docker-image-size`](docker-image-size/SKILL.md) | Reduzir tamanho: multi-stage, base mínima, `.dockerignore`, apt |

### Compose, dados e rede

| Skill | Para quê |
|---|---|
| [`docker-compose`](docker-compose/SKILL.md) | `compose.yaml`, `up`/`down`, `depends_on`, variáveis, merge, profiles, secrets, Watch |
| [`docker-compose-production`](docker-compose-production/SKILL.md) | Ajustes para produção, `-f` sobreposto, redeploy, servidor remoto |
| [`docker-volumes-storage`](docker-volumes-storage/SKILL.md) | Volumes, bind mounts, tmpfs, `--mount` x `-v`, drivers, backup e restore |
| [`docker-networking`](docker-networking/SKILL.md) | Bridge x rede do usuário, drivers, publicar portas, redes do Compose, firewall e `ufw` |
| [`docker-resource-limits`](docker-resource-limits/SKILL.md) | Memória, swap, CPU, `docker update`, `deploy.resources`, `docker stats` |

### Desempenho, custo e limpeza

| Skill | Para quê |
|---|---|
| [`docker-latency-tuning`](docker-latency-tuning/SKILL.md) | Só o que a doc afirma: rede host, volumes, tmpfs, logs `local` e non-blocking |
| [`docker-cost-optimization`](docker-cost-optimization/SKILL.md) | Só o que a doc afirma: cache em CI, limites de pull do Hub, imagens menores, disco |
| [`docker-cleanup-prune`](docker-cleanup-prune/SKILL.md) | `system df`, todos os `prune`, filtros, coleta de lixo do cache de build |

### Docker Swarm

| Skill | Para quê |
|---|---|
| [`docker-swarm-setup`](docker-swarm-setup/SKILL.md) | Conceitos, portas, `swarm init`, join, tokens |
| [`docker-swarm-services`](docker-swarm-services/SKILL.md) | `service create`/`update`/`scale`, placement, rolling update, rollback |
| [`docker-swarm-stacks`](docker-swarm-stacks/SKILL.md) | `docker stack deploy`, Compose v3 legado, registry |
| [`docker-swarm-secrets-configs`](docker-swarm-secrets-configs/SKILL.md) | `docker secret` e `docker config`, rotação |
| [`docker-swarm-networking`](docker-swarm-networking/SKILL.md) | Overlay, ingress, routing mesh, DNSRR |
| [`docker-swarm-operations`](docker-swarm-operations/SKILL.md) | Quórum, drain, backup, recuperação, autolock |

### Segurança e cadeia de suprimentos

| Skill | Para quê |
|---|---|
| [`docker-security-hardening`](docker-security-hardening/SKILL.md) | Daemon, TLS/SSH, rootless, userns, capabilities, seccomp, `--privileged` |
| [`docker-secrets-management`](docker-secrets-management/SKILL.md) | Build secrets, SSH mounts, secrets de runtime |
| [`docker-supply-chain`](docker-supply-chain/SKILL.md) | Imagens confiáveis, digest, SBOM, provenance, Scout, assinatura com Cosign, estado do DCT |
| [`docker-hardened-images`](docker-hardened-images/SKILL.md) | DHI: `dhi.io`, tipos de imagem, migração, atestados, scan, políticas, `docker dhi` |

### Registry e Docker Hub

| Skill | Para quê |
|---|---|
| [`docker-images-registry`](docker-images-registry/SKILL.md) | Referência de imagem, `pull`, `tag`, `push`, `login`, `rmi`, `save`, `load`, digest |
| [`docker-hub`](docker-hub/SKILL.md) | Repositórios, tags imutáveis, acesso, webhooks, limites, espelho do Hub, fim dos Automated Builds |

### Observabilidade

| Skill | Para quê |
|---|---|
| [`docker-logging`](docker-logging/SKILL.md) | `docker logs`, drivers de log, rotação, non-blocking, dual logging |
| [`docker-healthchecks`](docker-healthchecks/SKILL.md) | `HEALTHCHECK`, `healthcheck` e `depends_on` no Compose, restart policies |
| [`docker-monitoring`](docker-monitoring/SKILL.md) | `docker stats`, `docker events`, métricas Prometheus do daemon |

### CI/CD, deploy, desenvolvimento e testes

| Skill | Para quê |
|---|---|
| [`docker-ci-cd`](docker-ci-cd/SKILL.md) | GitHub Actions, cache, tags semver, teste antes do push, atestados |
| [`docker-deploy-single-host`](docker-deploy-single-host/SKILL.md) | Compose em um servidor, redeploy, controle remoto por context/SSH |
| [`docker-dev-environments`](docker-dev-environments/SKILL.md) | `compose watch`, Synchronized file shares |
| [`docker-testing-containers`](docker-testing-containers/SKILL.md) | Testcontainers, teste da imagem no CI |

## Como instalar em cada ferramenta

Cada skill é uma pasta com um `SKILL.md`. O que muda entre as ferramentas é **onde** essa pasta precisa estar.

### Claude Code (terminal)

Segundo a doc do Claude Code, skills pessoais ficam em `~/.claude/skills/<skill>/SKILL.md` (valem em todos os projetos) e skills de projeto em `.claude/skills/<skill>/SKILL.md` (valem só naquele repositório). A entrada pode ser um symlink para uma pasta em outro lugar do disco, que é o que o `install.sh` faz.

- `./install.sh` instala em `~/.claude/skills`; `./install.sh /caminho/do/projeto` instala em `.claude/skills` do projeto.
- O script **pula** qualquer pasta que já exista no destino e não seja symlink, e não apaga nada.
- Depois: `/skills` lista as skills; `/docker <assunto> <pedido>` chama o roteador; qualquer skill pode ser chamada pelo nome (por exemplo `/docker-swarm-setup`); o Claude também aciona uma skill sozinho quando o pedido combina com a descrição.
- A doc diz que o Claude Code detecta skills novas na sessão atual. Se uma não aparecer, rode `/reload-skills`.

### VS Code

A extensão oficial é a **Claude Code** (`anthropic.claude-code`): procure "Claude Code" na aba Extensions. A doc diz que ela traz sua própria cópia do Claude Code e que permissões, hooks e variáveis de ambiente são configurações compartilhadas com a CLI (`~/.claude/settings.json`).

O que a documentação **diz** sobre skills na extensão:

- Digitar `/` na caixa de prompt abre o menu de comandos, com a entrada `/skills`, descrita como "mudar a visibilidade de uma skill" (a partir da v2.1.280).
- Plugins, que também trazem skills, são instalados com `/plugins`.

O que a documentação **não diz**: de quais pastas a extensão carrega skills. O caminho esperado é rodar `./install.sh` como acima e verificar no próprio VS Code, digitando `/` e procurando as skills `docker-*`. Outros assistentes no VS Code (que não o da Anthropic) não são cobertos pela documentação consultada.

### Cursor

1. **Extensão Claude Code no Cursor.** A página da extensão tem o botão "Install for Cursor" (`cursor:extension/anthropic.claude-code`). Depois vale o mesmo do item de VS Code, incluindo o que a doc não confirma.
2. **Skills nativas do Cursor.** A página de skills do Cursor lista estes locais: projeto em `.agents/skills/` ou `.cursor/skills/`; usuário em `~/.agents/skills/` ou `~/.cursor/skills/`. A mesma página diz que, por compatibilidade, o Cursor também carrega `.claude/skills/` e `~/.claude/skills/`, então o `./install.sh` já serve. Para usar a pasta do Cursor, faça os links à mão:

   ```bash
   mkdir -p ~/.cursor/skills
   for d in */; do [ -f "$d/SKILL.md" ] && ln -sfn "$PWD/${d%/}" ~/.cursor/skills/"${d%/}"; done
   ```

   Para chamar uma skill, digite `/` no chat do Agent e busque pelo nome; o Agent também escolhe skills pelo contexto.

> Na data da consulta, a página de skills do Cursor usa o nome "Grok Build" no texto. Os caminhos acima são os que ela lista; se a sua versão do Cursor não carregar as skills, confira essa página.

### Versionar as skills junto com um projeto

Rode `./install.sh /caminho/do/projeto` (ou copie as pastas para `.claude/skills/`) e faça commit. Quem clonar o projeto recebe as skills. Num projeto, prefira **copiar** em vez de symlink, para o repositório não depender do seu clone local.

### Remover

Apague o symlink, por exemplo `rm ~/.claude/skills/docker-swarm-setup`. A doc diz que o Claude Code tira a skill da lista na sessão atual.

## Como as skills são escritas

Cada pasta tem um `SKILL.md` com frontmatter (`name` igual ao nome da pasta, e `description`) e um corpo com o mesmo padrão:

1. **Fontes** no topo: as páginas de `docs.docker.com` que foram lidas.
2. Conteúdo em seções curtas, com comandos prontos e os padrões e avisos que a doc traz.
3. Seção final **"O que a doc não diz"** (ou "não coberto"): o que ficou de fora e por quê.

Detalhes que valem saber:

- **Requisitos de assinatura** (Pro, Team, Business, Select, Enterprise) são anotados nas skills. Eles aparecem na versão HTML das páginas e a versão `.md` os omite, por isso foram conferidos no HTML.
- Quando duas páginas da doc divergem (por exemplo o padrão de `--update-monitor` no Swarm), a skill mostra as duas.
- Os **tutoriais do Docker Learn** (https://docs.docker.com/learn/) também são documentação oficial; `docker-supply-chain` usa os de Cosign e de entrega confiável.

## O que ficou de fora e por quê

Skills que o plano original previa e que **não foram escritas**, porque a documentação oficial consultada não dá base:

| Tema | Motivo |
|---|---|
| Deploy em nuvem (`docker-deploy-cloud`) | A doc diz que as integrações com ECS e ACI foram descontinuadas e não cobre DigitalOcean nem Cloud Run |
| Proxy reverso e TLS | A doc do Docker não cobre |
| Tempo de subida do container | Nenhuma página consultada trata disso |
| Swarm x Kubernetes | A doc não traz essa comparação |
| Dockerfile por linguagem (`docker-dockerfile-recipes`) | A doc acessível não traz guias por linguagem. Existe um guia de Node.js no Docker Learn, já apontado em `docker-dockerfile` |

Há ainda páginas do sitemap oficial **sem skill própria**, como configuração avançada do daemon, drivers de storage, Docker Desktop, Model Runner, MCP Toolkit, extensões e Sandboxes. Elas estão na fila de trabalho, não descartadas.

## Limites e honestidade

- **Nada foi executado num ambiente real.** As skills são a transcrição conferida da documentação, não o resultado de testes num cluster ou num Docker Hub.
- A documentação do Docker muda. Preços, limites de pull e prazos de descontinuação (por exemplo o fim dos Automated Builds do Hub, em 1º de abril de 2027) devem ser conferidos na página de origem antes de decisões importantes.
- Exemplos de tag de imagem (como `python:3.13` ou as tags DHI) são os que a doc usa e mudam com o tempo.
- Onde uma skill diz "a doc não diz", isso é um aviso deliberado, e não uma lacuna esquecida.

## Contribuir e manter atualizado

Regras para alterar ou criar uma skill:

1. **Leia a página oficial antes de escrever.** `curl -sL https://docs.docker.com/<caminho>.md` devolve o markdown de qualquer página; o sitemap está em `https://docs.docker.com/sitemap.xml`.
2. Confira também o **HTML** das páginas de funcionalidades pagas, porque o `.md` omite o aviso de assinatura.
3. Cite as páginas em **Fontes** e marque o que não foi lido ou não existe como "a doc não diz".
4. O nome da pasta deve ser igual ao `name` do frontmatter; mantenha o bloco de código balanceado e os links funcionando.
5. Atualize a tabela deste README e a linha correspondente no roteador (`docker/SKILL.md`).

## Relacionado

Complementa o plugin `docker-skills` (build-strategies, compose-patterns, guardrails, sandboxes), sem duplicar.

Fontes de instalação: https://code.claude.com/docs/en/skills, https://code.claude.com/docs/en/vs-code, https://code.claude.com/docs/en/vs-code-settings e https://cursor.com/docs/context/skills.
