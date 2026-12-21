---
name: docker-swarm-stacks
description: Implantar uma aplicação inteira no Docker Swarm com docker stack deploy a partir de um arquivo Compose, conforme a documentação oficial - registry obrigatório, formato Compose versão 3 legado, flags (-c, --prune, --with-registry-auth, --resolve-image), stack services/rm e diferença para docker compose up. Use quando o usuário quiser levar um compose.yaml para o swarm.
---

# Docker Swarm: stacks (`docker stack deploy`)

Fontes (conferido no texto): https://docs.docker.com/engine/swarm/stack-deploy/ , `reference/cli/docker/stack/deploy/`, `swarm/services/`. Rode em um **manager**.

## Pontos de atenção (doc)

- `docker stack deploy` aceita uma descrição de stack em arquivo Compose, mas a doc avisa que ele usa o **formato legado da versão 3** (o do Compose V1); o formato mais recente da Compose Specification **não é compatível** com `docker stack deploy`. A referência da CLI diz que o comando suporta Compose file versão `3.0` ou superior.
- Como o swarm tem vários Engines, é preciso um **registry** para distribuir as imagens. Sem ele, os outros nós não conseguem puxar a imagem construída localmente.
- `docker compose up` (mesmo com o Engine em swarm mode) **não** distribui entre nós: a doc diz que o Compose não usa swarm mode e agenda tudo no nó atual.
- `build:` não é usado pelo `stack deploy`: o comando imprime `Ignoring unsupported options: build`. Construa e envie a imagem antes (`docker compose build`/`push` ou `docker build` + `docker push`).

## Fluxo (do tutorial oficial)

```bash
# 1. registry (no tutorial, um serviço descartável)
docker service create --name registry --publish published=5000,target=5000 registry:2

# 2. compose.yaml com image apontando para o registry (ex.: 127.0.0.1:5000/stackdemo) e build: .
docker compose push

# 3. implantar
docker stack deploy --compose-file compose.yaml stackdemo
docker stack services stackdemo     # espere REPLICAS 1/1
docker stack rm stackdemo           # derrubar
```

O último argumento é o **nome da stack**; a doc diz que cada rede, volume e serviço recebe esse nome como prefixo (`stackdemo_web`).

## Flags do `docker stack deploy`

| Flag | Padrão | Função |
|---|---|---|
| `-c`, `--compose-file` | | caminho do Compose, ou `-` para stdin; pode repetir para sobrepor (`-c base.yml -c prod.yml`) |
| `-d`, `--detach` | `true` | sai sem esperar a convergência |
| `--prune` | | remove serviços que não estão mais no arquivo |
| `-q`, `--quiet` | | sem saída de progresso |
| `--resolve-image` | `always` | consulta o registry p/ digest e plataformas (`always`, `changed`, `never`) |
| `--with-registry-auth` | | envia credenciais do registry aos agentes do swarm |

Para registry privado: `docker login` e depois `docker stack deploy --with-registry-auth ...`.

## Atualizar

Edite o Compose e rode o mesmo `docker stack deploy -c <arquivo> <stack>` de novo; a doc de configs confirma esse fluxo. Segredos e configs vão nas chaves `secrets` e `configs` do arquivo (ver `docker-swarm-secrets-configs`); a chave `configs` **não** é suportada pelo `docker compose`, só pelo `docker stack`.

## Comandos de apoio

`docker stack ls`, `docker stack services <stack>`, `docker stack ps <stack>`, `docker stack rm <stack>`. `docker stack rm` também remove as configs criadas pelo `deploy` com esse nome de stack.

## O que a doc não diz

- Quais chaves do Compose ficam sob `deploy:` no formato v3 legado: essa lista está na referência de Compose legada, não nas páginas de Swarm lidas aqui. Consulte https://docs.docker.com/reference/compose-file/legacy-versions/ antes de afirmar uma chave específica.
- Como converter um `compose.yaml` moderno para o formato aceito: a doc só avisa da incompatibilidade.
