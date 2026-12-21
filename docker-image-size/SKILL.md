---
name: docker-image-size
description: Reduzir o tamanho de imagens Docker conforme a documentação oficial - multi-stage, imagem base mínima, .dockerignore, não instalar pacotes desnecessários, limpar cache do apt, bind mount em vez de COPY, camadas e docker image ls/history/prune para medir e limpar. Use quando o usuário disser que a imagem está grande ou lenta para baixar.
---

# Docker: tamanho de imagem

Esta skill consolida o que a doc oficial diz sobre imagem menor; os detalhes estão em `docker-dockerfile`, `docker-multistage-builds`, `docker-base-images` e `docker-buildkit-cache`. Fontes (conferido no texto): https://docs.docker.com/build/building/best-practices/ , `build/building/multi-stage/`, `build/building/base-images/`, `build/cache/optimize/`, `build/concepts/context/`.

## Medir primeiro

```bash
docker image ls                 # tamanho por imagem
docker image history <imagem>   # camadas e o que cada uma adiciona
docker system df                # uso de disco
```

(Comandos de referência CLI; ver `docker-images-registry` e `docker-cli-essentials`.)

## O que a doc recomenda

1. **Multi-stage**: reduz a imagem final separando build do runtime, de modo que o resultado tenha só os arquivos necessários para rodar a aplicação. Exemplo oficial: estágio com compilador Go e estágio final `scratch` só com o binário.
2. **Imagem base mínima**: a doc diz que uma base menor oferece portabilidade e download rápido, **reduz o tamanho da imagem** e minimiza o número de vulnerabilidades. Use uma imagem para build/teste e outra, mais enxuta, para produção (sem compiladores e ferramentas de debug). A doc recomenda Alpine (menos de 6 MB). `scratch` só se o binário não tiver dependências de runtime (bibliotecas C dinâmicas, certificados de CA, runtimes).
3. **Não instale pacotes desnecessários** ("não precisa de editor de texto numa imagem de banco").
4. **`apt-get`**: `update && install --no-install-recommends` no mesmo `RUN`, e limpe `/var/lib/apt/lists` na mesma camada (a doc diz que isso reduz o tamanho). Imagens oficiais Debian/Ubuntu já rodam `apt-get clean`.
5. **`.dockerignore`** exclui o que não importa ao build (menos dados enviados ao builder, menos chance de invalidar cache).
6. **Bind mount em vez de `COPY`** para arquivos usados só durante um `RUN`: não entram numa camada nem no cache.
7. **Camadas guardam o que foi escrito nelas**: a doc mostra que um `unset` de `ENV` em camada posterior não remove o valor da camada anterior; para valor temporário de build, faça `export`/uso/`unset` no mesmo `RUN`. (A doc trata isso como boa prática de camadas, não como medida de tamanho.)
8. **Segredos** (não é sobre tamanho): `ARG`/`ENV` não servem, pois aparecem em `docker history`; use `RUN --mount=type=secret`.
9. **Reaproveitar estágio base comum** em várias imagens (Docker constrói uma vez).
10. **Multi-label/multi-linha**: combinar `LABEL` não reduz mais camadas desde o Docker 1.10 (a doc diz que isso não é mais necessário para tamanho).

## Limpar o que sobrou no host

`docker image prune` (dangling), `docker builder prune` (cache de build; `-a` todo não usado), `docker system prune` (ver o roteador `docker` para o que cada um remove).

## O que a doc não diz

- Tamanho esperado de imagens por linguagem ou framework.
- Que `-slim` ou `distroless` sejam melhores que Alpine: a doc consultada não compara.
- Ferramentas de análise de camadas além de `docker image history`.
