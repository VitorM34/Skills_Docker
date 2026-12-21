---
name: docker-logging
description: Ler e configurar logs de containers Docker conforme a documentação oficial - docker logs e docker service logs, drivers de log (json-file, local, syslog, journald, fluentd, gelf, awslogs, gcplogs, splunk, none), rotação (max-size, max-file), configuração em daemon.json e por container, modo non-blocking e dual logging. Use quando os logs não aparecem, o disco enche por logs, ou o usuário quer enviar logs para um backend.
---

# Docker: logs

Fontes (conferido no texto): https://docs.docker.com/engine/logging/ , `logging/configure/`, `logging/drivers/json-file/`, `drivers/local/`, `logging/dual-logging/`, `reference/cli/docker/container/logs/`, `reference/cli/docker/service/logs/`, `reference/compose-file/container-spec/`. O que a doc não diz está marcado.

## Ler logs

```bash
docker logs <container>                       # STDOUT e STDERR do container
docker logs -f --tail 100 -t <container>      # seguir, últimas 100 linhas, com timestamps
docker logs --since 42m <container>           # relativo ou RFC3339; também --until (API 1.35+)
docker logs --details <container>             # inclui atributos de --log-opt (env, labels)
docker service logs <serviço>                 # logs de todos os containers do serviço (Swarm)
```

Em `docker logs`, `--tail` padrão é `all`; valor negativo ou não inteiro vira `all`. `docker service logs` tem ainda `--no-task-ids`, `--no-resolve`, `--no-trunc`, `--raw`.

**Quando `docker logs` não mostra nada útil** (doc): (1) o driver envia logs para arquivo/host externo/banco **e** o dual logging está desativado; (2) o app grava em arquivos em vez de `STDOUT`/`STDERR`. A solução da doc para o segundo caso, vista nas imagens oficiais: o `nginx` cria links simbólicos de `/var/log/nginx/access.log` para `/dev/stdout` e de `error.log` para `/dev/stderr`; o `httpd` escreve em `/proc/self/fd/1` e `/proc/self/fd/2`.

## Drivers

Cada daemon tem um driver padrão, usado por todo container que não definir outro. **O padrão é `json-file`**, que **não faz rotação**: a doc avisa que isso "pode levar à exaustão de disco" e recomenda o driver **`local`** (rotação por padrão, formato mais eficiente). O `json-file` continua padrão por compatibilidade e para uso como runtime do Kubernetes.

| Driver | Destino (doc) |
|---|---|
| `none` | sem logs; `docker logs` não retorna nada |
| `local` | formato próprio de baixo overhead |
| `json-file` | JSON com origem (`stdout`/`stderr`) e hora; padrão |
| `syslog`, `journald` | syslog / journald do host (o daemon precisa estar rodando) |
| `gelf` | endpoint GELF (Graylog, Logstash) |
| `fluentd` | Fluentd (forward input) |
| `awslogs` | Amazon CloudWatch Logs |
| `splunk` | Splunk HTTP Event Collector |
| `gcplogs` | Google Cloud Logging |
| `etwlogs` | ETW (só Windows) |

Também há plugins de driver de log. Cada driver tem suas opções na própria página.

## Configurar

Padrão do daemon (`/etc/docker/daemon.json`; no Docker Desktop, Settings > Docker Engine):

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

Reinicie o Docker (`sudo systemctl restart docker`). A mudança vale **só para containers criados depois**; os existentes mantêm a configuração antiga e precisam ser recriados. Em `daemon.json`, valores de `log-opts` devem ser **strings** (inclusive números e booleanos).

Por container: `docker run --log-driver json-file --log-opt max-size=10m --log-opt max-file=3 ...`. No Compose:

```yaml
logging:
  driver: syslog
  options:
    syslog-address: "tcp://192.168.0.42:123"
```

Ver o driver: `docker info --format '{{.LoggingDriver}}'` (daemon) e `docker inspect -f '{{.HostConfig.LogConfig.Type}}' <container>`.

### Rotação

| Opção | `json-file` | `local` |
|---|---|---|
| `max-size` | padrão `-1` (ilimitado) | padrão `20m` |
| `max-file` | só vale se `max-size` estiver definido | padrão `5` |
| `compress` | padrão `false` | padrão ativo |

O `local` guarda por padrão **100MB por container** (5 arquivos de 20M). Atenção da doc: ler logs rotacionados exige descompressão (uso temporário de disco e CPU); o tamanho máximo dos logs é limitado pela capacidade do disco do diretório de dados do Docker. Os arquivos de `json-file` e `local` são para uso **exclusivo do daemon**; mexer neles com ferramentas externas pode causar comportamento inesperado.

### Entrega: blocking x non-blocking

Padrão: entrega direta e bloqueante. `--log-opt mode=non-blocking --log-opt max-buffer-size=4m` usa um buffer por container (padrão `1m`) para que o app não trave por contrapressão de log. A doc avisa: **com buffer cheio, novas mensagens são descartadas** (a doc diz que perder mensagens costuma ser preferível a bloquear a escrita do app).

### Dual logging

Com driver remoto que não suporta leitura, o Docker mantém um cache com o driver `local` para o `docker logs` funcionar (padrão 5 arquivos de 20MB, antes da compressão, por container). Opções com prefixo `cache-`: `cache-disabled`, `cache-max-size`, `cache-max-file`, `cache-compress`. Desativar (`"cache-disabled": "true"`) economiza disco quando os logs só são lidos no sistema remoto; sem o cache, `docker logs` retorna `configured logging driver does not support reading`.

### Variáveis e labels nos logs

Com `--log-opt labels=...` e `--log-opt env=...` (ou `labels-regex`/`env-regex`), drivers que suportam adicionam esses valores aos logs (`"attrs":{...}` no `json-file`).

## O que a doc não diz

- Qual driver usar em produção para seu caso além da recomendação de `local` contra exaustão de disco.
- Parsing, retenção ou custo em serviços de nuvem (CloudWatch, Splunk etc.): só as opções de cada driver.
- Valores ideais de `max-size`/`max-file`: os exemplos (`10m`, `3`) são ilustrativos.
