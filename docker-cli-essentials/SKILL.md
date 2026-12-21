---
name: docker-cli-essentials
description: Os comandos do dia a dia do Docker CLI conforme a documentação oficial - listar containers (ps), logs, exec, attach, inspect, cp, stats, top, port, diff, events, start, stop, restart, kill, pause, rename, wait e rm, com as flags e o comportamento de cada um. Use quando o usuário perguntar como ver, inspecionar, entrar, copiar arquivos, medir uso ou controlar o ciclo de vida de containers.
---

# Docker CLI: comandos essenciais

Tudo abaixo foi conferido no texto das páginas de referência. O que a doc não diz está marcado como "a doc não diz".

Fontes (todas em https://docs.docker.com/reference/cli/docker/):
`container/ls/`, `container/logs/`, `container/exec/`, `container/attach/`, `inspect/`, `container/inspect/`, `container/cp/`, `container/stats/`, `container/top/`, `container/port/`, `container/diff/`, `system/events/`, `container/start/`, `container/stop/`, `container/restart/`, `container/kill/`, `container/pause/`, `container/rename/`, `container/wait/`, `container/rm/`, `container/prune/`, `container/create/`

## Ver containers: `docker ps`

`docker ps` é alias de `docker container ls` (também `docker container list` e `docker container ps`). **Por padrão mostra só os que estão rodando.**

| Flag | Descrição na doc |
|---|---|
| `-a`, `--all` | Mostra todos os containers |
| `-q`, `--quiet` | Só os IDs |
| `-s`, `--size` | Tamanho total dos arquivos |
| `-n`, `--last` | Os n últimos criados (inclui todos os estados) |
| `-l`, `--latest` | O último criado (inclui todos os estados) |
| `--no-trunc` | Não trunca a saída |
| `-f`, `--filter` | Filtro `chave=valor` |
| `--format` | `table`, `table TEMPLATE`, `json` ou template Go |

Filtros relevantes: `status` (`created`, `restarting`, `running`, `removing`, `paused`, `exited`, `dead`), `exited=<código>` (só útil com `--all`), `health` (`starting`, `healthy`, `unhealthy`, `none`). Placeholders de `--format`: `.ID`, `.Image`, `.Ports`, `.Status`, `.Names`.

```bash
docker ps -a --filter 'exited=137'
docker ps --filter status=exited -q
```

## Logs: `docker logs`

Alias de `docker container logs`. A doc: busca em lote os logs presentes no momento da execução.

| Flag | Descrição |
|---|---|
| `-f`, `--follow` | Continua transmitindo a saída nova (`STDOUT` e `STDERR`) |
| `-n`, `--tail` | Número de linhas do fim; padrão `all`. Valor negativo ou não inteiro é tratado como `all` |
| `-t`, `--timestamps` | Adiciona timestamp RFC3339Nano a cada linha |
| `--since`, `--until` | Data RFC 3339, timestamp Unix ou duração Go (ex.: `42m`, `1m30s`, `3h`). `--until` exige API 1.35+ |
| `--details` | Atributos extras fornecidos a `--log-opt` na criação |

`--since` pode ser combinado com `--follow` e `--tail`. Drivers de log: ver `docker-logging` e https://docs.docker.com/engine/logging/configure/.

## Executar dentro de um container: `docker exec`

`docker exec [OPTIONS] CONTAINER COMMAND [ARG...]` roda um comando novo **em um container em execução**.

- O comando só roda enquanto o processo principal do container (PID 1) está rodando e não é reiniciado se o container reiniciar.
- Roda no diretório de trabalho padrão do container (`-w` muda).
- O comando precisa ser um executável. Comando encadeado ou entre aspas direto não funciona; use um shell:

```bash
docker exec -it my_container sh -c "echo a && echo b"   # funciona
docker exec -it my_container "echo a && echo b"          # a doc diz que não funciona
```

| Flag | Descrição |
|---|---|
| `-d`, `--detach` | Roda o comando em segundo plano |
| `-i`, `-t` | Mantém STDIN aberto; aloca pseudo-TTY (`-it` para shell interativo) |
| `-e`, `--env` / `--env-file` | Variáveis só para esse processo (API 1.25+) |
| `-u`, `--user` | Usuário (`<nome\|uid>[:<grupo\|gid>]`) |
| `-w`, `--workdir` | Diretório de trabalho (API 1.35+) |
| `--privileged` | Privilégios estendidos para o comando |

Em container **pausado**, falha: `Error response from daemon: Container mycontainer is paused, unpause the container before exec` (código de saída 1).

## `docker attach`: ligar o terminal ao processo principal

Liga STDIN, STDOUT e STDERR do seu terminal a um container em execução. A doc avisa:

- Mostra a saída do processo de `ENTRYPOINT`/`CMD`; pode parecer travado se o processo não escreve nada naquele momento.
- **Ctrl+C** com `--sig-proxy=true` (padrão) envia `SIGINT` ao container. Se o container foi rodado com `-i` e `-t`, `CTRL-p CTRL-q` desanexa e o deixa rodando.
- O processo PID 1 ignora sinais com ação padrão: "doesn't terminate on `SIGINT` or `SIGTERM` unless it's coded to do so".
- Há um buffer de ~1MB; a doc **não recomenda** rodar em primeiro plano, por conexão lenta, aplicações críticas em desempenho que geram muita saída. Use `docker logs`.

## Inspecionar: `docker inspect`

`docker inspect [OPTIONS] NAME|ID [NAME|ID...]` retorna informação de baixo nível sobre objetos Docker, por padrão em um array JSON. `docker container inspect` é a versão só para containers.

| Flag | Descrição |
|---|---|
| `-f`, `--format` | `json` ou template Go |
| `-s`, `--size` | Só para containers; adiciona `SizeRootFs` (tamanho total dos arquivos, em bytes) e `SizeRw` (arquivos criados/alterados em relação à imagem). Funciona em container parado |
| `--type` | Restringe o tipo (`config\|container\|image\|node\|network\|secret\|service\|volume\|task\|plugin`); útil quando um container e um volume têm o mesmo nome |

Exemplos da doc:

```bash
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $INSTANCE_ID
docker inspect --format='{{.LogPath}}' $INSTANCE_ID
docker inspect --format='{{.Config.Image}}' $INSTANCE_ID
docker inspect -f "{{ .RestartCount }}" my-container
docker inspect -f "{{ .State.StartedAt }}" my-container
docker inspect --format='{{.State.Health.Status}}' test
```

## Copiar arquivos: `docker cp`

```bash
docker cp ./some_file CONTAINER:/work        # host -> container
docker cp CONTAINER:/var/logs/ /tmp/app_logs # container -> host
```

- O container pode estar rodando **ou parado**.
- Caminhos dentro do container são relativos à raiz `/` (a barra inicial é opcional).
- Se o destino não existe, `docker cp` **não cria os diretórios pai**. Destino terminado em `/` que não existe é erro.
- Comporta-se como `cp -a`: diretórios copiados recursivamente. Dono: arquivos copiados para o container ficam com `UID:GID` de root; para a máquina local, com o usuário que rodou o comando. `-a` copia o uid/gid da origem.
- `-L` segue links simbólicos da origem. `SRC_PATH` terminado em `/.` copia o **conteúdo** do diretório.
- `-` aceita/produz um tar em STDIN/STDOUT: `docker cp CONTAINER:/var/logs/app.log - | tar x -O | grep "ERROR"`.
- Não é possível copiar certos arquivos de sistema, como o que está em `/proc`, `/sys`, `/dev`, tmpfs e mounts criados pelo usuário no container. A doc diz que dá para copiá-los rodando `tar` manualmente com `docker exec`.

## Uso de recursos: `docker stats`

`docker stats [CONTAINER...]` mostra um fluxo ao vivo de uso de recursos de containers em execução. Containers parados podem ser especificados, mas não retornam dados.

Colunas padrão: `CONTAINER ID`/`NAME`, `CPU %`, `MEM USAGE / LIMIT`, `MEM %`, `NET I/O`, `BLOCK I/O`, `PIDS`.

| Flag | Descrição |
|---|---|
| `-a`, `--all` | Todos os containers (padrão: só os que rodam) |
| `--no-stream` | Desliga o fluxo e mostra só o primeiro resultado |
| `--no-trunc` | Não trunca |
| `--format` | `table`, `table TEMPLATE`, `json` ou template Go (ex.: `"table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"`, `"{{ json . }}"`) |

Notas da doc: no Linux, o CLI informa a memória subtraindo o cache do uso total (a API não faz essa conta). Um valor alto em `PIDS` com poucos processos em `ps`/`top` pode indicar que algo no container cria muitas threads. Para mais detalhe, a doc aponta o endpoint de API `/containers/(id)/stats`.

## Outros comandos de inspeção

| Comando | O que a doc diz |
|---|---|
| `docker top CONTAINER [ps OPTIONS]` | Mostra os processos em execução do container |
| `docker port CONTAINER [PRIVATE_PORT[/PROTO]]` | Lista os mapeamentos de porta, ou um específico. Se a porta não está publicada: `Error: No public port '7890/udp' published for test` |
| `docker diff CONTAINER` | Lista arquivos alterados no sistema de arquivos do container desde que foi criado: `A` adicionado, `D` removido, `C` alterado |
| `docker events` (alias de `docker system events`) | Eventos em tempo real do servidor. Só os últimos 256 eventos são retornados; filtros limitam. Eventos de container incluem `create`, `start`, `die`, `kill`, `oom`, `stop`, `restart`, `pause`, `health_status`, `exec_*` e outros. Opções: `--since`, `--until`, `-f/--filter` (ex.: `--filter container=<id> --filter event=start`) |

## Ciclo de vida

| Comando | O que a doc diz |
|---|---|
| `docker create IMAGE` | Cria o container **sem iniciar** (status `created`); equivale a `docker run -d` sem o início. Compartilha a maioria das opções com `docker run` |
| `docker start CONTAINER` | Inicia containers parados. `-a` anexa STDOUT/STDERR; `-i` anexa STDIN |
| `docker stop CONTAINER` | Envia `SIGTERM` (ou o sinal de `STOPSIGNAL`/`--stop-signal`) e, passado o prazo, `SIGKILL`. `-t` define o prazo em segundos (`-1`: espera indefinidamente). Sem padrão configurado, o daemon usa 10 s (Linux) ou 30 s (Windows) |
| `docker restart CONTAINER` | Reinicia. Mesmas opções `-s` e `-t` e mesmo comportamento de prazo do `stop` |
| `docker kill CONTAINER` | Envia `SIGKILL` ao processo principal, ou o sinal de `--signal` (nome, com ou sem prefixo `SIG`, ou número). Um sinal como `SIGHUP` pode não terminar o container |
| `docker pause CONTAINER` | Suspende todos os processos. No Linux usa o freezer cgroup; o processo não percebe |
| `docker rename CONTAINER NEW_NAME` | Renomeia |
| `docker wait CONTAINER` | Bloqueia até o container parar e imprime o código de saída |
| `docker rm CONTAINER` | Remove containers. `-f` força a remoção de um em execução (`SIGKILL`); `-v` remove os volumes anônimos associados |
| `docker container prune` | Remove **todos** os containers parados; pede confirmação (`-f` desliga); `--filter` (ex.: `until=<timestamp>`) |

Nota do `docker kill`: `ENTRYPOINT` e `CMD` na forma *shell* rodam como filho de `/bin/sh -c`, que não repassa sinais; o executável não é o PID 1 e não recebe sinais Unix.

## Aliases e nomes

A doc identifica um container por UUID longo, UUID curto ou nome. Se você não der `--name`, o daemon gera um nome aleatório.
