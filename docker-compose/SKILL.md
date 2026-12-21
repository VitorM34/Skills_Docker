---
name: docker-compose
description: Docker Compose conforme a documentação oficial - compose.yaml, modelo de aplicação (services, networks, volumes, configs, secrets), docker compose up/down/logs/ps, depends_on com healthcheck, variáveis de ambiente (environment, env_file, precedência), múltiplos arquivos e merge, profiles, secrets, Compose Watch e ports. Use quando o usuário pedir para criar, ler, depurar ou organizar um compose.yaml ou usar docker compose.
---

# Docker Compose

Tudo abaixo foi conferido no texto das páginas oficiais. O que a doc não diz está marcado como "a doc não diz".

Fontes (https://docs.docker.com/): `compose/intro/compose-application-model/`, `compose/how-tos/` (`startup-order`, `environment-variables/set-environment-variables`, `environment-variables/envvars-precedence`, `multiple-compose-files/merge`, `profiles`, `use-secrets`, `file-watch`, `networking`), `reference/compose-file/` (`workload-spec`, `volumes`, `networks`), `reference/cli/docker/compose/up`, `down`.

## Modelo

Um arquivo YAML (Compose file) define a aplicação; um comando cria e inicia tudo. Elementos: **services** (container(s) da mesma imagem), **networks**, **volumes**, **configs**, **secrets** (e jobs). O **projeto** é uma implantação da aplicação; o nome vem do atributo `name` ou do diretório, e prefixa os recursos. Dá para implantar o mesmo arquivo duas vezes com nomes de projeto diferentes.

Arquivo padrão: `compose.yaml` (preferido) ou `compose.yml` no diretório atual; `docker-compose.yaml/.yml` seguem aceitos por compatibilidade. Se existirem os dois, o `compose.yaml` ganha.

## Comandos principais

```bash
docker compose up        # cria e inicia tudo
docker compose up -d     # em segundo plano
docker compose ps        # lista serviços e status
docker compose logs      # logs
docker compose down      # para e remove
```

### `up` (da referência)

- Constrói, (re)cria, inicia e anexa; ao sair (Ctrl+C), os containers param. `-d` deixa rodando; `--wait` espera ficarem running/healthy.
- Se a configuração ou a imagem mudou, `up` **recria** o container preservando volumes montados. `--no-recreate` evita; `--force-recreate` força tudo.
- Opções úteis: `--build`, `--pull always|missing|never`, `--no-deps`, `--remove-orphans`, `--scale SERVICE=NUM`, `-V/--renew-anon-volumes`, `--abort-on-container-exit`, `--exit-code-from`, `-w/--watch`.

### `down`

Por padrão remove **só**: containers dos serviços, redes definidas em `networks` e a rede default. Redes e volumes `external` **nunca** são removidos. **Volumes anônimos não são removidos por padrão** e, sem nome estável, não são remontados no `up` seguinte: para dados que devem persistir use bind mounts ou volumes nomeados. `-v/--volumes` remove volumes nomeados declarados em `volumes` e anônimos; `--rmi local|all` remove imagens; `--remove-orphans`.

## `depends_on` e ordem de inicialização

Compose sempre inicia e remove em ordem de dependência (via `depends_on`, `links`, `volumes_from`, `network_mode: "service:..."`). **Por padrão só espera o container estar "running", não "pronto".** Para esperar prontidão use a sintaxe longa:

```yaml
services:
  web:
    build: .
    depends_on:
      db:
        condition: service_healthy
        restart: true
      redis:
        condition: service_started
  redis:
    image: redis
  db:
    image: postgres:18
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      retries: 5
      start_period: 30s
      timeout: 10s
```

Condições: `service_started`, `service_healthy`, `service_completed_successfully`. `restart: true` reinicia o dependente quando a dependência é atualizada/reiniciada por operação explícita do Compose (não por reinício automático do runtime). `required: false` só avisa se a dependência não estiver disponível.

`healthcheck`: `test` pode ser string (equivale a `CMD-SHELL`) ou lista começando por `NONE`, `CMD` ou `CMD-SHELL`; `disable: true` desativa o da imagem; mesmos padrões do `HEALTHCHECK` do Dockerfile.

## Portas

`ports` (sintaxe curta `[HOST:]CONTAINER[/PROTOCOL]`). **Sem IP, vincula a todas as interfaces (`0.0.0.0`), ignorando regras de firewall do host** (aviso da doc). Para restringir: `"127.0.0.1:8001:8001"`. Escreva `HOST:CONTAINER` entre aspas (conflito com float base-60 do YAML). `expose` só abre a porta interna para outros serviços, sem publicar. `ports` não pode ser usado com `network_mode: host`.

## Variáveis de ambiente

- `environment` (lista ou mapa) e `env_file` (um ou vários; relativos ao `compose.yaml`; os posteriores sobrescrevem; `required: false` a partir do Compose 2.24.0).
- `- DEBUG` sem valor puxa o valor do shell (como `docker run -e DEBUG`).
- `docker compose run -e VAR=valor` define na hora.
- **Não use variáveis de ambiente para senhas**; use secrets (doc).
- **Precedência (maior → menor)**: 1) `docker compose run -e`; 2) `environment`/`env_file` com valor interpolado do shell ou de `.env`; 3) só `environment`; 4) `env_file`; 5) `ENV` da imagem. `ARG`/`ENV` do Dockerfile só valem se não houver entrada no Compose.
- Interpolação em arquivos `.env` é recurso do Compose CLI; **não** funciona em `docker run --env-file`.

## Vários arquivos e merge

Por padrão lê `compose.yaml` e, opcionalmente, `compose.override.yaml`. Com `-f a.yaml -f b.yaml` (ou `COMPOSE_FILE`) mescla na ordem. Regras: valores simples (`image`, `command`, `mem_limit`) são substituídos; `ports`, `expose`, `external_links`, `dns`, `dns_search`, `tmpfs` são concatenados; `environment`, `labels`, `volumes`, `devices` são mesclados (o local tem precedência; `volumes`/`devices` pelo caminho no container). **Caminhos são relativos ao primeiro arquivo (base).** Use `docker compose config` para ver o resultado mesclado. `include` reaproveita outros arquivos; `extends` compartilha configuração (não suportado em `docker stack deploy`).

## Profiles

`profiles: [debug]` num serviço só o liga quando o perfil está ativo (`--profile debug` ou `COMPOSE_PROFILES=debug`; vários separados por vírgula; `--profile "*"` liga todos). Serviços sem `profiles` sempre sobem. Se você nomeia um serviço com perfil na linha de comando (`docker compose run db-migrations`), ele roda sem ativar o perfil. Nome do perfil: `[a-zA-Z0-9][a-zA-Z0-9_.-]+`. A doc recomenda não atribuir perfis aos serviços principais.

## Secrets

Montados como arquivo em `/run/secrets/<nome>` (só containers Linux). Defina em `secrets:` no topo e conceda por serviço:

```yaml
services:
  myapp:
    image: myapp:latest
    secrets:
      - my_secret
secrets:
  my_secret:
    file: ./my_secret.txt
```

As variáveis `*_FILE` (ex.: `MYSQL_PASSWORD_FILE`) são convenção de algumas imagens, como as oficiais mysql e postgres.

## Compose Watch (desenvolvimento)

`develop.watch` com `path` e `action`: `sync` (copia mudanças para o container), `rebuild` (equivale a `up --build <svc>`), `sync+restart`, `sync+exec` (ver `docker-dev-environments`). Inicie com `docker compose up --watch`. Caminhos relativos ao diretório do projeto, diretórios recursivos, **sem glob**; regras do `.dockerignore` valem; `.git` é ignorado. Só para serviços com `build`; a imagem precisa de `stat`, `mkdir`, `rmdir`; o `USER` do container precisa poder escrever (use `COPY --chown`).

## Quando o estado não é o esperado

- Mudou o arquivo e o container não mudou? `docker compose up -d` recria se a configuração mudou (ver `up`).
- Rede e DNS entre serviços: ver `docker-networking`. Dados: ver `docker-volumes-storage`. Produção: ver `docker-compose-production`.

## O que a doc não diz (nestas páginas)

- Um modelo de compose.yaml "padrão" para cada tipo de aplicação (as skills não inventam).
- Limites de recursos em Compose: os atributos de `deploy` não foram lidos para esta skill.
