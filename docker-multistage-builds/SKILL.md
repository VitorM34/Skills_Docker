---
name: docker-multistage-builds
description: Multi-stage builds no Docker conforme a documentação oficial - vários FROM no mesmo Dockerfile, nomear estágios com AS, COPY --from, parar em um estágio com --target, usar imagem externa como estágio, reaproveitar estágio anterior e diferenças entre builder legado e BuildKit. Use quando o usuário quiser reduzir o tamanho da imagem final, separar build de runtime ou depurar um estágio.
---

# Docker: multi-stage builds

Fonte: https://docs.docker.com/build/building/multi-stage/ (conferido no texto da página). O que a doc não diz está marcado.

## Ideia

Vários `FROM` no mesmo Dockerfile; cada `FROM` começa um novo estágio, com base própria. Você copia só os artefatos necessários de um estágio para outro, deixando para trás o resto. Resultado: imagem final só com o necessário, sem as ferramentas de build. Um único Dockerfile, sem script separado; basta `docker build`.

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.26 AS build
WORKDIR /src
COPY <<EOF /src/main.go
package main
import "fmt"
func main() {
  fmt.Println("hello, world")
}
EOF
RUN go build -o /bin/hello ./main.go

FROM scratch
COPY --from=build /bin/hello /bin/hello
CMD ["/bin/hello"]
```

## Nomear estágios

Sem nome, os estágios são numerados a partir de 0 (`COPY --from=0`). Com `AS <nome>` a referência não quebra se a ordem do Dockerfile mudar.

## Parar em um estágio: `--target`

```bash
docker build --target build -t hello .
```

Cenários citados pela doc: depurar um estágio específico; ter um estágio `debug` com ferramentas e um `production` enxuto; ter um estágio `testing` com dados de teste e construir produção por outro estágio.

`TARGETSTAGE`: declare `ARG TARGETSTAGE` no estágio para saber o nome do estágio alvo pedido (sem `--target`, é o nome do último estágio, ou `default` se não tiver nome).

## Imagem externa como estágio

```dockerfile
COPY --from=nginx:latest /etc/nginx/nginx.conf /nginx.conf
```

Aceita nome de imagem local, tag local ou em registry, ou ID de tag; o cliente baixa a imagem se necessário.

## Continuar de um estágio anterior

```dockerfile
FROM alpine:latest AS builder
RUN apk --no-cache add build-base

FROM builder AS build1
COPY source1.cpp source.cpp
RUN g++ -o /binary source.cpp

FROM builder AS build2
COPY source2.cpp source.cpp
RUN g++ -o /binary source.cpp
```

Estágio base comum (boas práticas, "Create reusable stages"): o Docker constrói o estágio comum uma vez; as derivadas usam memória do host com mais eficiência e carregam mais rápido.

## Builder legado x BuildKit

- Legado: processa **todos** os estágios até o `--target`, mesmo os dos quais o alvo não depende.
- BuildKit: constrói **só** os estágios de que o alvo depende. Ex.: com `--target stage2` e `stage1` independente, `stage1` é pulado.

## O que a doc não diz (nesta página)

- Números de tamanho "antes/depois" para linguagens específicas.
- Qual imagem final escolher além do exemplo `scratch` (ver `docker-base-images`: `scratch` só serve se o binário não tiver dependências de runtime).
