---
name: docker-healthchecks
description: Definir e usar healthchecks e políticas de reinício no Docker conforme a documentação oficial - HEALTHCHECK no Dockerfile, flags --health-* do docker run, healthcheck e depends_on condition service_healthy no Compose, estados starting/healthy/unhealthy, e restart policies (no, on-failure, always, unless-stopped). Use quando o usuário quiser saber se um container está realmente saudável, ordenar a subida de serviços, ou reiniciar containers automaticamente.
---

# Docker: healthchecks e reinício automático

Fontes (conferido no texto): https://docs.docker.com/reference/dockerfile/#healthcheck , `reference/cli/docker/container/run/`, `reference/compose-file/workload-spec/` (`healthcheck`, `depends_on`), `compose/how-tos/startup-order/`, `engine/containers/start-containers-automatically/`, `reference/compose-file/services/` (`restart`), `reference/cli/docker/system/events/`.

## HEALTHCHECK (Dockerfile)

Testa se o container **continua funcionando**, por exemplo um servidor web preso em loop infinito e sem aceitar conexões, mesmo com o processo ativo.

```dockerfile
HEALTHCHECK --interval=5m --timeout=3s \
  CMD curl -f http://localhost/ || exit 1
```

Formas: `HEALTHCHECK [OPTIONS] CMD comando` ou `HEALTHCHECK NONE` (desativa o herdado da imagem base). Só vale **um** por Dockerfile (o último).

| Opção | Padrão |
|---|---|
| `--interval` | `30s` |
| `--timeout` | `30s` |
| `--start-period` | `0s` |
| `--start-interval` | `5s` (exige Docker Engine 25.0+) |
| `--retries` | `3` |

Estados: começa `starting`; vira `healthy` quando uma verificação passa; vira `unhealthy` após `retries` falhas consecutivas. Falhas durante o `start-period` não contam, a menos que uma verificação tenha sucesso (aí o container é considerado iniciado). Se uma execução passa de `timeout`, conta como falha e o processo recebe `SIGKILL`.

Código de saída do comando: `0` = saudável, `1` = não saudável, `2` = **reservado, não use**.

A saída (stdout/stderr, UTF-8) fica no status de saúde e pode ser vista com `docker inspect`; fica só **4096 bytes**. Mudanças de estado geram o evento `health_status`.

## Pelo `docker run` e Compose

Flags do `docker run`: `--health-cmd`, `--health-interval`, `--health-timeout`, `--health-retries`, `--health-start-period`, `--health-start-interval` (API 1.44+), `--no-healthcheck`.

Compose (mesmos padrões do Dockerfile; pode sobrescrever o da imagem):

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost"]
  interval: 1m30s
  timeout: 10s
  retries: 3
  start_period: 40s
  start_interval: 5s
```

`test` é lista (primeiro item `NONE`, `CMD` ou `CMD-SHELL`) ou string (equivale a `CMD-SHELL`).

## Ordem de subida no Compose

O Compose, por padrão, espera o container estar **rodando**, não "pronto". Para esperar a prontidão use `condition` em `depends_on`: `service_started`, `service_healthy` (precisa de `healthcheck` na dependência) ou `service_completed_successfully`.

```yaml
services:
  web:
    build: .
    depends_on:
      db:
        condition: service_healthy
        restart: true
  db:
    image: postgres:18
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      retries: 5
      start_period: 30s
      timeout: 10s
```

`restart: true` reinicia o `web` quando o `db` é reiniciado por uma operação explícita do Compose.

## Restart policies

`docker run --restart <política>` (ou `restart:` no Compose):

| Política | Efeito (doc) |
|---|---|
| `no` (padrão) | não reinicia |
| `on-failure[:max]` | reinicia se sair com código diferente de zero; pode limitar tentativas |
| `always` | reinicia sempre; se parado manualmente, só volta quando o daemon reinicia ou você reinicia o container |
| `unless-stopped` | como `always`, mas não volta após reinício do daemon se foi parado |

Alterar em container existente: `docker update --restart unless-stopped <container>`. Detalhes da doc: a política só vale **depois que o container sobe com sucesso** (rodou ao menos **10 segundos**), evitando loop de reinício; parar manualmente ignora a política; ela **não se aplica a serviços Swarm** (use as flags `--restart-*` do `service create`). A doc recomenda usar restart policies e **evitar gerenciadores de processo** para subir containers. Não confunda com `--live-restore` do `dockerd`, que mantém containers rodando durante upgrade do Docker.

**Importante:** a doc de restart policies não diz que um container `unhealthy` seja reiniciado automaticamente; ela descreve o reinício pelo código de saída. No Swarm é diferente: se o container falha no health check, o orquestrador cria uma nova task para substituí-lo (https://docs.docker.com/engine/swarm/how-swarm-mode-works/services/).

## O que a doc não diz

- Valores de `interval`/`timeout` recomendados para seu app.
- Que o Docker Engine reinicie sozinho um container só por estar `unhealthy` (fora do Swarm): não consta nas páginas lidas.
- Imagens que já trazem `curl` ou outra ferramenta para o teste: a doc só mostra exemplos.
