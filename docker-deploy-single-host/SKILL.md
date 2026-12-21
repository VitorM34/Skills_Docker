---
name: docker-deploy-single-host
description: Implantar uma aplicação Compose em um único servidor (VPS) conforme a documentação oficial - override compose.production.yaml, restart policy, redeploy com docker compose up --no-deps, controlar o Docker remoto com context/DOCKER_HOST via SSH ou TLS. Use quando o usuário quiser colocar uma app Docker num servidor próprio sem Swarm ou Kubernetes.
---

# Docker: deploy em um servidor

Fontes (conferido no texto): https://docs.docker.com/compose/how-tos/production/ , `compose/how-tos/multiple-compose-files/merge/`, `engine/manage-resources/contexts/`, `engine/security/protect-access/`. Complementa `docker-compose-production`.

## Caminho oficial

"O jeito mais fácil" de implantar é rodar num **único servidor**, como no desenvolvimento; para escalar, a doc aponta Swarm (`docker-swarm-*`).

## Ajustes para produção (doc)

- Remover volumes que montam o código-fonte (o código fica dentro da imagem).
- Mudar as portas publicadas no host.
- Variáveis diferentes (ex.: menos verbosidade de log, serviços externos como e-mail).
- Restart policy (`restart: always`) para evitar indisponibilidade.
- Serviços extras, como agregador de logs.

Coloque isso num arquivo `compose.production.yaml` **apenas com as diferenças**:

```bash
docker compose -f compose.yaml -f compose.production.yaml up -d
```

O Compose funde os arquivos na ordem da linha de comando; os posteriores sobrescrevem ou acrescentam (regras de merge na doc; `compose.override.yaml` é lido automaticamente quando você não usa `-f`).

## Redeploy

```bash
docker compose build web
docker compose up --no-deps -d web
```

Reconstrói e depois **para, destrói e recria** só o `web`; `--no-deps` não recria as dependências. A doc não promete zero downtime nesse comando: espere uma janela enquanto o container é recriado.

## Controlar o servidor remotamente

```bash
docker context create prod --docker host=ssh://usuario@servidor
docker context use prod          # ou: docker --context prod compose up -d
export DOCKER_CONTEXT=prod       # sobrepõe o context use
```

`docker context ls` mostra o ativo (`*`). Contextos podem ser exportados/importados. **Cuidado:** com o contexto remoto ativo, todos os comandos (inclusive `down` e `prune`) vão para o servidor; confira antes de rodar algo destrutivo.

A doc de Compose também cita `DOCKER_HOST`, `DOCKER_TLS_VERIFY` e `DOCKER_CERT_PATH` para host remoto. A doc usa um exemplo de contexto com `tcp://docker:2375` (sem TLS); **não exponha o daemon sem TLS** (ver `docker-security-hardening`): prefira SSH ou TLS na porta 2376.

## Antes de publicar

Healthchecks e ordem de subida (`docker-healthchecks`), rotação de logs (`docker-logging`), limites de recursos (`docker-resource-limits`), segredos (`docker-secrets-management`), backup de volumes (`docker-volumes-storage`).

## O que a doc não diz

- Proxy reverso, HTTPS/Let's Encrypt: a doc do Docker não cobre.
- Deploy com zero downtime (blue/green, rolling) em um único host com Compose.
- Provisionar/endurecer o sistema operacional do VPS.
