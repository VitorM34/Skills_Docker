---
name: docker-swarm-secrets-configs
description: Gerenciar dados sensíveis e configuração em serviços Docker Swarm com docker secret e docker config conforme a documentação oficial - criação, onde são montados no container (/run/secrets), limites, rotação, uso em Compose/stack e *_FILE nas imagens. Use quando o usuário precisar passar senhas, chaves, certificados ou arquivos de configuração a serviços do swarm.
---

# Docker Swarm: secrets e configs

Fontes (conferido no texto): https://docs.docker.com/engine/swarm/secrets/ , `swarm/configs/`, `reference/cli/docker/secret/create/`, `reference/cli/docker/config/create/`, `swarm/swarm_manager_locking/`. Comandos rodam em um **manager**.

## Regras (doc)

- Secrets e configs existem **só para serviços do swarm**, não para containers avulsos. A doc sugere rodar o container como serviço com escala 1.
- Valor: texto ou binário **até 500 kb**.
- **Secret**: dado sensível (senha, chave SSH, certificado TLS). É enviado ao manager por TLS mútuo, guardado no log Raft **criptografado**, e montado decifrado em um **sistema de arquivos em memória** em `/run/secrets/<nome>` (Linux), só nas tasks que receberam acesso. Quando a task para, o secret é desmontado e apagado da memória do nó.
- **Config**: dado **não sensível** (arquivos de configuração). Funciona como secret, mas **não é criptografado em repouso** segundo a página de configs (que também diz que ele fica no log Raft, que é criptografado: a doc não concilia os dois trechos) e é montado direto no sistema de arquivos do container, sem RAM disk. Local padrão: `/<nome-da-config>`.
- Secrets/configs são imutáveis: você não atualiza nem renomeia; cria um novo. Não dá para remover um que um serviço em execução usa.
- Padrão de `uid`/`gid`: usuário do processo; modo padrão de configs `0444`.
- Docker **não** cria variáveis de ambiente a partir de secrets (decisão consciente, pois variáveis podem vazar, ex. com `--link`).

## Uso básico

```bash
printf "my-secret" | docker secret create my_secret -      # '-' lê do stdin
docker secret create my_secret ./secret.json                # ou de arquivo
docker secret ls
docker service create --name redis --secret my_secret redis:alpine
docker service create --secret source=my_secret,target=other_name ...   # nome do arquivo no container
docker config create my_config ./config.json
docker service create --config source=my_config,target=/etc/app/config.json ...
```

Flags de `secret create`: `--label`, `--driver`, `--template-driver`; de `config create`: `--label`, `--template-driver`. Em serviços existentes: `--secret-add`, `--secret-rm`, `--config-add`, `--config-rm`.

Configs podem usar template (`--template-driver golang`), renderizado quando o container é criado (ex.: `{{ env "HELLO" }}`, `{{ .Service.Name }}`).

## Imagens que leem de arquivo

Se sua imagem recebe credenciais por variável de ambiente, a doc recomenda aceitar também a variante `*_FILE`, como as imagens oficiais (`WORDPRESS_DB_PASSWORD_FILE=/run/secrets/db_password`), preservando compatibilidade.

## Compose / stack

```yaml
services:
  api:
    image: my-web-app
    secrets:
      - some_secret
secrets:
  some_secret:
    external: true      # criado antes com docker secret create
```

`docker stack deploy` aceita `secrets` e `configs` no arquivo. Os secrets do Compose podem ser `file:` (ex.: `db_password.txt`) ou `external: true`. A chave `configs` **não** é suportada pelo `docker compose`.

## Rotação de secret (doc, resumo do exemplo)

Como secrets são imutáveis e um secret em uso não pode ser removido:
1. `openssl rand -base64 20 | docker secret create mysql_password_v2 -`
2. `docker service update --secret-rm ... ` e `--secret-add source=mysql_password,target=old_mysql_password --secret-add source=mysql_password_v2,target=mysql_password <serviço>`
3. Troque a senha dentro do serviço (no exemplo, `mysqladmin`), depois atualize o serviço consumidor.
4. Remova o acesso ao antigo e `docker secret rm`.

A doc avisa que rotacionar uma senha pode exigir passos **fora do Docker** (no exemplo, mudar a senha dentro do MySQL). Dica oficial: coloque versão ou data no nome (`mysql_password_v2`).

## Proteção da chave do swarm

O log Raft é criptografado em disco, mas a chave fica na memória/disco dos managers; a doc oferece **autolock** (ver `docker-swarm-operations`) para exigir uma chave de desbloqueio após reiniciar o manager.

## Windows

Existem diferenças (secrets ficam em texto claro no disco do container e são removidos ao parar; sem UID/GID/modo). A doc recomenda BitLocker no volume do Docker root.

## O que a doc não diz

- Guia de integração com cofres externos (Vault, gerenciadores de nuvem): a referência de `docker secret create` cita `--driver` (secret driver), mas não há passo a passo nas páginas lidas.
- Rotação automática de secrets: a doc só mostra o procedimento manual acima.
