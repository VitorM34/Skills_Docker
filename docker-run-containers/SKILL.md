---
name: docker-run-containers
description: Como criar e rodar containers com docker run conforme a documentação oficial - forma geral, referência de imagem (tag e digest), primeiro e segundo plano, nome, rede, volumes e bind mounts, variáveis de ambiente, restart policy, --rm, --init, sinais de parada, usuário, workdir, entrypoint, healthcheck e códigos de saída 125, 126 e 127. Use quando o usuário quiser criar, rodar ou configurar um container.
---

# Docker: criar e rodar containers

Tudo abaixo foi conferido no texto das páginas. O que a doc não diz está marcado como "a doc não diz".

Fontes:
- https://docs.docker.com/engine/containers/run/
- https://docs.docker.com/reference/cli/docker/container/run/
- https://docs.docker.com/reference/cli/docker/container/create/
- https://docs.docker.com/engine/network/port-publishing/

## Forma geral

```bash
docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
```

O `docker run` baixa a imagem se ela não existir localmente (política `--pull`, abaixo), cria o container e o inicia. A doc: um container é um processo que roda em um host, isolado, com seu próprio sistema de arquivos, rede e árvore de processos.

### Referência de imagem

- Sem tag, a tag padrão é `latest`.
- Imagens no formato v2+ têm um **digest**, identificador endereçável por conteúdo: `docker run alpine@sha256:<digest> date`.

### `--pull`

| Valor | Descrição na doc |
|---|---|
| `missing` (padrão) | Baixa só se a imagem não está no cache local. Permite rodar imagens que só existem localmente e reduz tráfego de rede |
| `always` | Sempre faz pull antes de criar o container. Garante imagem atualizada, mas o pull sobrescreve a imagem local no cache |
| `never` | Nunca baixa; se a imagem não está no cache, dá erro (`No such image: hello-world:latest`) |

## Primeiro plano e segundo plano

- Por padrão o container roda em **primeiro plano**.
- `-d`/`--detach`: segundo plano, imprime o ID do container. Depois use `docker logs` para ver a saída e `docker attach` para trazê-lo ao primeiro plano.
- **Em modo `-d`, o container sai quando o processo raiz sai**, a menos que `--rm` também seja dado; com `-d --rm`, é removido quando sair ou quando o daemon sair, o que ocorrer primeiro.
- A doc manda **não** passar `service x start` a um container detached (o processo retorna e o container para). Use o processo em primeiro plano:

```bash
docker run -d -p 80:80 my_image nginx -g 'daemon off;'
```

- Para entrada e saída com um container detached, use conexões de rede ou volumes compartilhados.
- `-i` mantém STDIN aberto; `-t` aloca um pseudo-TTY. Juntos (`-it`) dão uma sessão interativa: `docker run -it debian`. Sozinho, `-i` permite compor com pipes: `echo hello | docker run --rm -i busybox cat`.

## Identificação

Três formas: UUID longo, UUID curto ou nome. O daemon gera um nome aleatório; `--name` define um. Em uma **rede definida pelo usuário**, o nome serve para outros containers se referirem a ele (primeiro plano ou segundo plano).

```bash
docker run --name test -d nginx:alpine
docker stop test
docker rm test
```

## Rede

- Containers têm rede ativada por padrão e podem fazer conexões de saída.
- A rede **bridge padrão** só permite comunicação entre containers por IP interno. **Redes bridge criadas pelo usuário** dão resolução DNS entre containers pelo nome.

```bash
docker network create my-net
docker run -d --name web --network my-net nginx:alpine
docker run --rm -it --network my-net busybox      # dentro: ping web
```

- `docker network connect` adiciona um container que já roda a uma rede; `docker network disconnect` remove.
- `--ip` e `--ip6` escolhem o IP em rede definida pelo usuário; para IP estático é preciso definir a sub-rede da rede.

### Portas

- Por padrão, **nenhuma porta do container é exposta ao host**. Para acessar, publique.
- `-p`/`--publish`: mapeia uma porta (ou faixa) do container para o host. A porta de dentro não precisa ser igual à de fora.
- `-P`/`--publish-all`: publica todas as portas **expostas** (`EXPOSE` no Dockerfile ou `--expose`) em portas aleatórias do host.
- **Sem IP, `-p 80:80` publica em `0.0.0.0` (todas as interfaces) e fica acessível externamente.** A doc de port publishing: publicar portas é "insecure by default". Com `127.0.0.1`, só o host acessa: `-p 127.0.0.1:8080:80`.
- `docker port CONTAINER` mostra o mapeamento real.

## Armazenamento

Por padrão, os dados do container ficam na camada gravável efêmera: **remover o container remove os dados**. Para persistir:

```bash
# volume nomeado
docker run --mount source=my_volume,target=/foo busybox
# bind mount
docker run -it --mount type=bind,source=.,target=/foo busybox
```

- `--mount` volume: `source` é o nome do volume, `target` é o caminho **absoluto** no container. Nomes de volume começam com alfanumérico, seguido de `a-z0-9`, `_`, `.` ou `-`.
- `--mount type=bind`: por padrão o `source` **precisa existir** no host, senão dá erro; a opção `bind-create-src` o cria. Bind mounts são leitura e escrita por padrão.
- **`-v` se comporta diferente:** se o diretório do host de um bind mount não existe, o Docker o cria automaticamente. Desde o Engine 23, `-v ./content:/content` aceita caminho relativo.
- `--read-only` monta a raiz do container como somente leitura; combine com volumes para controlar onde ele grava. `--tmpfs /run:rw,noexec,nosuid,size=65536k` cria um mount tmpfs.

## Variáveis de ambiente

```bash
docker run --env VAR1=value1 --env VAR2=value2 ubuntu env
docker run -e MYVAR1 --env-file ./env.list ubuntu env
```

- `-e NOME` (sem valor) pega o valor da variável no ambiente local do cliente; se não estiver exportada, a variável fica **indefinida** no container.
- `--env-file`: linhas `variavel=valor` ou `variavel` (valor do ambiente local); linhas que começam com `#` são comentários, e `#` em outro lugar da linha faz parte do valor.
- `-e` pode sobrescrever variáveis do `ENV` do Dockerfile.
- **Segredos:** a doc de build secrets diz que build args e variáveis de ambiente são inadequados para segredos *de build*, porque persistem na imagem final. Ver `docker-secrets-management`.

## Restart policy

`--restart` (padrão `no`):

| Valor | Descrição na doc |
|---|---|
| `no` | Não reinicia automaticamente |
| `on-failure[:max-retries]` | Reinicia se sair com código diferente de zero; `:max-retries` limita as tentativas. **Não** reinicia se o daemon reiniciar. Por padrão o Docker nunca para de tentar |
| `always` | Reinicia sempre que parar. Se foi parado manualmente, só reinicia quando o daemon reiniciar ou o container for reiniciado manualmente |
| `unless-stopped` | Como `always`, mas se for parado (manualmente ou não), **não** reinicia nem após o daemon reiniciar |

- Há um atraso crescente entre reinícios: começa em 100 ms e dobra (100, 200, 400, 800, 1600 ms...) até o limite do `on-failure` ou o máximo de 1 minuto. Se o container reinicia com sucesso e roda por pelo menos 10 segundos, o atraso volta a 100 ms.
- **Combinar `--restart` com `--rm` dá erro.**
- Ver reinícios: `docker inspect -f "{{ .RestartCount }}" my-container`; `docker events` também ajuda.

## Limpeza: `--rm`

Por padrão o sistema de arquivos do container persiste depois que ele sai (facilita depurar). `--rm` remove o container **e seus volumes anônimos** ao sair; volumes nomeados não são removidos (`docker run --rm -v /foo -v awesome:/bar busybox top` remove `/foo`, não `/bar`).

## `--init`

Usa um processo init como PID 1, que cuida de responsabilidades de init, como colher processos zumbis. O padrão é o primeiro executável `docker-init` no path do daemon, baseado no tini. (`Run an init inside the container that forwards signals and reaps processes`, API 1.25+.)

## Parar: sinal e prazo

- `--stop-signal`: sinal enviado para sair; o padrão vem de `STOPSIGNAL` na imagem, ou `SIGTERM` se não houver.
- `--stop-timeout`: segundos até o `SIGKILL`; `-1` espera indefinidamente. O padrão do daemon é 10 s (Linux) e 30 s (Windows).

## Sobrescrever padrões da imagem

| Item | Como a doc descreve |
|---|---|
| Comando | `COMMAND` posicional sobrescreve o `CMD` da imagem. Se a imagem tem `ENTRYPOINT`, `CMD`/`COMMAND` são anexados como argumentos |
| `--entrypoint` | Sobrescreve o `ENTRYPOINT`; passar `--entrypoint` apaga o `CMD` padrão da imagem. `--entrypoint=""` zera o entrypoint |
| `-u`, `--user` | Padrão é `root` (uid 0). Formatos: `user`, `user:group`, `uid`, `uid:gid`... UID numérico de 0 a 2147483647; nome precisa existir no container |
| `-w`, `--workdir` | O diretório padrão é `/`, salvo `WORKDIR` na imagem |
| Healthcheck | `--health-cmd`, `--health-interval`, `--health-retries`, `--health-timeout`, `--health-start-period`, `--health-start-interval`, `--no-healthcheck` |

Exemplo de healthcheck da doc:

```bash
docker run --name=test -d --health-cmd='stat /etc/passwd || exit 1' --health-interval=2s busybox sleep 1d
docker inspect --format='{{.State.Health.Status}}' test
```

O status de saúde também aparece em `docker ps`.

## Limites de recursos

`-m`/`--memory` (mínimo 6M; unidades `b`, `k`, `m`, `g`), `--memory-swap`, `--cpus` e outros ficam na skill `docker-resource-limits`; fonte: https://docs.docker.com/engine/containers/resource_constraints/. A doc de run lista também `--oom-kill-disable` e `--oom-score-adj`.

## Código de saída do `docker run`

| Código | Significado na doc |
|---|---|
| `125` | O erro é do próprio daemon do Docker (ex.: flag inexistente) |
| `126` | O comando do container foi encontrado mas **não pode ser invocado** |
| `127` | O comando do container **não foi encontrado** |
| outro | É o código de saída do comando do próprio container |

## `docker create`

Cria o container sem iniciá-lo (status `created`); use `docker start` depois. Compartilha a maioria das opções com `docker run`.
