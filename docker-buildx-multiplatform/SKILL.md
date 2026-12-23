---
name: docker-buildx-multiplatform
description: Builds multi-plataforma e builders com Docker Buildx conforme a documentação oficial - imagem para linux/amd64 e linux/arm64, estratégias (QEMU, nós nativos, cross-compilation com BUILDPLATFORM/TARGETARCH), drivers de builder (docker, docker-container, cloud, kubernetes, remote), --load e --push, e flags principais do buildx build. Use quando o usuário quiser gerar imagem para ARM e x86, criar um builder ou entender por que a imagem não aparece em docker image ls.
---

# Docker: Buildx, drivers e multi-plataforma

Fontes (conferido no texto): https://docs.docker.com/build/building/multi-platform/ , `build/builders/drivers/`, `reference/cli/docker/buildx/build/`, `buildx/create/`, `reference/dockerfile/` (platform ARGs). O que a doc não diz está marcado.

## Multi-plataforma

Um build que mira várias combinações de SO/arquitetura. A imagem multi-plataforma tem uma **manifest list** apontando para vários manifests; ao fazer pull, o Docker escolhe a variante do host.

```bash
docker buildx build --platform linux/amd64,linux/arm64 .
```

**Pré-requisito**: um image store que suporte manifest lists. Docker Desktop e Docker Engine 29.0+ usam o containerd image store por padrão (nada a configurar). Em Engine mais antigo: habilite o containerd image store no daemon.json **ou** crie um builder com driver `docker-container`:

```bash
docker buildx create --name container-builder --driver docker-container --bootstrap --use
```

Builds com `docker-container` **não** são carregados automaticamente no image store; envie direto ao registry com `--push`.

## Três estratégias

1. **QEMU (emulação)**: mais fácil, não exige mudar o Dockerfile. Doc: "pode ser muito mais lento" que build nativo, sobretudo compilação e (des)compressão. No Docker Desktop vem configurado; no Engine standalone os releases oficiais do BuildKit já trazem emuladores QEMU. Se falhar: `docker run --privileged --rm tonistiigi/binfmt --install all` (requisitos: kernel 4.8+, `binfmt-support` 2.1.7+, binários estáticos registrados com `fix_binary`).
2. **Vários nós nativos**: melhor desempenho e suporta casos que o QEMU não cobre; custo de gerenciar o cluster de builders.
   ```bash
   docker buildx create --use --name mybuild node-amd64
   docker buildx create --append --name mybuild node-arm64
   docker buildx build --platform linux/amd64,linux/arm64 .
   ```
   Alternativa citada: Docker Build Cloud (builders multi-nó gerenciados; `docker buildx create --driver cloud <ORG>/<BUILDER_NAME>`; página: https://docs.docker.com/build-cloud/).
3. **Cross-compilation** com multi-stage: o estágio de build roda na plataforma nativa do builder.

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:alpine AS build
ARG TARGETOS
ARG TARGETARCH
WORKDIR /app
ADD https://github.com/dvdksn/buildme.git#eb6279e0ad8a10003718656c6867539bd9426ad8 .
RUN GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -o server .

FROM alpine
COPY --from=build /app/server /server
ENTRYPOINT ["/server"]
```

### ARGs automáticos de plataforma (só BuildKit)

`TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT`, `BUILDPLATFORM`, `BUILDOS`, `BUILDARCH`, `BUILDVARIANT`. Estão no escopo global; para usar dentro de um estágio, redeclare sem valor (`ARG TARGETARCH`).

## Drivers de builder

| Driver | Descrição |
|---|---|
| `docker` | BuildKit embutido no daemon; padrão; simples; sem configuração; suporte limitado a cache/formatos de saída |
| `docker-container` | container BuildKit dedicado |
| `cloud` | builder gerenciado no Docker Build Cloud |
| `kubernetes` | pods BuildKit em um cluster |
| `remote` | daemon BuildKit gerenciado manualmente |

Tabela da doc: carrega imagem automaticamente só no `docker` (no `cloud`, condicional); saída tarball, multi-arch e configuração do BuildKit **não** existem no `docker`; cache export no `docker` é parcial.

**Imagem não aparece em `docker image ls`?** Com drivers que não carregam automaticamente, use `--load` (atalho de `--output=type=docker`) ou `--push`. Opcional: `docker buildx create --driver-opt default-load=true`. Se usar `--output` de outro formato, só carrega se também pedir `type=docker` ou `--load`.

## Flags principais do `docker buildx build`

`--platform`, `--push`, `--load`, `--target`, `--pull`, `--no-cache`, `--no-cache-filter`, `--build-arg`, `--cache-from`, `--cache-to`, `--secret`, `--ssh`, `--progress` (`auto`, `plain`, `tty`, `quiet`, `none`, `rawjson`), `--provenance`, `--sbom`, `--check`. Criar builder: `docker buildx create` com `--name`, `--driver`, `--driver-opt`, `--platform`, `--append`, `--bootstrap`, `--use`.

## Veja também

Para declarar builds multi-plataforma em arquivo (`platforms`, matrix, `bin-cross`), skill `docker-bake`.

## O que a doc não diz

- Quanto mais lento o QEMU fica em números.
- Preços ou limites do Docker Build Cloud (a página https://docs.docker.com/build-cloud/ não foi lida para esta skill).
