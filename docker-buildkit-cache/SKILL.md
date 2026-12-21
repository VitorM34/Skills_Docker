---
name: docker-buildkit-cache
description: Cache de build do Docker conforme a documentação oficial - como o cache de camadas funciona e é invalidado, ordenar camadas, .dockerignore, bind mounts e cache mounts (RUN --mount), segredos de build, cache externo com --cache-from/--cache-to (registry, inline, local, gha), modo min/max, e docker builder prune. Use quando o usuário quiser builds mais rápidos, entender por que o cache invalidou ou configurar cache em CI.
---

# Docker: cache de build (BuildKit)

Fontes (conferido no texto): https://docs.docker.com/build/cache/ , `cache/invalidation/`, `cache/optimize/`, `cache/backends/` (+ `registry`, `inline`, `local`, `gha`), `build/concepts/context/`, `build/building/secrets/`. O que a doc não diz está marcado.

## Como funciona

Cada instrução vira uma camada. Se uma camada muda, **todas as seguintes** também precisam ser refeitas, mesmo que não produzam nada diferente.

## Regras de invalidação

- O builder compara cada instrução com as camadas em cache; sem correspondência exata, o cache é invalidado dali em diante.
- `ADD`, `COPY` e `RUN --mount=type=bind`: o checksum vem dos **metadados dos arquivos**. O `mtime` **não** conta; se só o `mtime` mudou, o cache não é invalidado.
- Fora `ADD`/`COPY`, o cache de `RUN` olha só a **string do comando**, não os arquivos do container (ex.: `RUN apt-get -y update`).
- O cache de `RUN` não é invalidado sozinho: rebuild uma semana depois traz os mesmos pacotes. Para forçar: mudar uma camada anterior, `docker builder prune`, ou `--no-cache` / `--no-cache-filter <estágio>`.
- `SOURCE_DATE_EPOCH` muda o cache de `WORKDIR` e das instruções seguintes; para builds reproduzíveis sem invalidar a cada commit, use valor fixo (`--build-arg SOURCE_DATE_EPOCH=0`).
- Segredos de build **não** entram no cache: mudar o valor não invalida. Para forçar, passe um `ARG` (ex.: `CACHEBUST`) que você muda junto. ID e caminho de montagem do segredo participam do checksum.
- `ARG`: miss ocorre no **primeiro uso**, não na declaração; todo `RUN` depois de um `ARG` o usa implicitamente. Proxy ARGs predefinidos (`HTTP_PROXY` etc.) ficam fora do cache e do `docker history`, a menos que haja `ARG` correspondente no Dockerfile.

## Técnicas de otimização (página oficial)

1. **Ordene as camadas**: passos caros e estáveis no início; o que muda sempre no fim. Exemplo: copie `package.json`/`yarn.lock`, instale dependências, **depois** `COPY . .`.
2. **Contexto pequeno** com `.dockerignore`.
3. **Bind mounts** em vez de `COPY` para arquivos usados só num `RUN`: o conteúdo não vira camada nem entra no cache. São somente leitura por padrão (`rw` permite escrever, mas nada persiste); a saída do build deve ir **fora** do ponto de montagem; se o destino não estiver vazio, seu conteúdo fica escondido durante o `RUN`.
4. **Cache mounts** para cache de gerenciador de pacotes: persistente e cumulativo entre builds; mesmo refazendo a camada, só baixa pacotes novos.
5. **Cache externo** (`--cache-to`/`--cache-from`), útil em CI com builders efêmeros.

Exemplos de cache mount da doc:

```dockerfile
RUN --mount=type=cache,target=/root/.npm npm install

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -o /app/hello

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt update && apt-get --no-install-recommends install -y gcc

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
```

Opções do cache mount: `id`, `target`, `sharing` (`shared`/`private`/`locked`; padrão `shared`), `from`, `source`, `mode`, `uid`, `gid`. O apt precisa de acesso exclusivo, por isso `sharing=locked`. Leia a doc da ferramenta para usar o caminho correto. Cache mounts **não** são exportados por `--cache-to` nem restaurados por `--cache-from`; "só devem ser usados para melhorar desempenho".

## `.dockerignore`

- Fica na raiz do contexto; remove arquivos do contexto **antes** de enviá-lo ao builder. Para vários Dockerfiles: `<nome>.Dockerfile.dockerignore` ao lado do Dockerfile (tem precedência sobre o da raiz).
- Sintaxe: linhas com globs; `#` na coluna 1 é comentário; `**` casa qualquer número de diretórios; `!` abre exceção; a **última** linha que casa decide.
- Exemplo oficial: `node_modules` e `tmp*`.
- Pode excluir `Dockerfile` e `.dockerignore`: ainda são enviados ao builder, mas não podem ser copiados para a imagem.

## Cache externo (backends)

O cache interno do BuildKit é sempre ligado; os demais precisam de `--cache-to` (exportar) e `--cache-from` (importar) explícitos. Cada builder tem seu cache; ao trocar de builder o cache não é compartilhado.

| Backend | O que faz | Observação da doc |
|---|---|---|
| `inline` | embute o cache na própria imagem (`--cache-to type=inline` ou `--build-arg BUILDKIT_INLINE_CACHE=1`) | não escala bem com multi-stage; sem separação entre imagem e cache; só com exportador `image`; não aceita `mode` |
| `registry` | cache em imagem separada no registry | suporta `mode=max` (cacheia estágios intermediários); `ref` não pode ser o mesmo destino da imagem |
| `local` | diretório local (`dest=`/`src=`) | bom para testes ou storage compartilhado auto-gerenciado |
| `gha` | cache do GitHub Actions | recomendado em workflows do GitHub Actions, dentro dos limites do GitHub (beta) |
| `s3`, `azblob` | AWS S3 / Azure Blob | experimentais |

O driver `docker` padrão só suporta `inline`, `local`, `registry` e `gha` com o containerd image store habilitado; senão, use outro driver (`docker-buildx-multiplatform`).

```bash
docker buildx build --push -t <registry>/<image> \
  --cache-to type=registry,ref=<registry>/<cache-image>,mode=max \
  --cache-from type=registry,ref=<registry>/<cache-image> .
```

- **Modo**: `min` (padrão) cacheia só camadas da imagem final; `max` cacheia todas (mais acertos, cache maior).
- Se o destino de `--cache-from` não existir, a importação falha mas o build continua.
- Um local de cache escrito duas vezes sobrescreve o anterior; para caches por branch use locais diferentes. Vários `--cache-from` são permitidos (ex.: branch atual e `main`).
- Compressão (`gzip` padrão, `estargz`, `zstd`) vale para `local`, `registry`, `s3` e só em `--cache-to`.
- `gha`: `scope` padrão é `buildkit`; vários builds sobrescrevem o cache uns dos outros, então use `scope` por imagem.

## Limpar o cache

`docker builder prune`: `-a` remove todo cache não usado (não só dangling), `--filter until=24h`, `-f`, `--keep-storage`.

## O que a doc não diz

- Ganhos de tempo esperados em números.
- Tamanho limite recomendado para o cache em CI (só remete aos limites do GitHub para `gha`).
