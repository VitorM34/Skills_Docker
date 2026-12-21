---
name: docker-base-images
description: Escolha e criação de imagens base no Docker conforme a documentação oficial - o que é imagem base, Docker Official Images e Verified Publisher, FROM scratch, binários sem dependências, criar imagem completa a partir de tar com docker import, e a recomendação de imagem mínima e de fixar por digest. Use quando o usuário perguntar qual imagem base usar, o que é scratch ou como criar a própria base.
---

# Docker: imagens base

Fontes (conferido no texto): https://docs.docker.com/build/building/base-images/ e https://docs.docker.com/build/building/best-practices/ (seções "Choose the right base image" e "FROM"). O que a doc não diz está marcado.

## O que é

A base é a imagem que a sua estende: o conteúdo do `FROM`. Na maioria dos casos você não precisa criar a sua; o Docker Hub tem uma grande biblioteca. **Docker Official Images** têm documentação clara, promovem boas práticas e são atualizadas regularmente; **Verified Publisher** são de parceiros verificados pelo Docker; também há **Docker-Sponsored Open Source**. Procure os selos no Docker Hub.

## Como escolher (boas práticas)

- Confiável e **pequena**: imagem menor dá portabilidade, download rápido, tamanho menor e menos vulnerabilidades por dependências.
- Considere duas bases: uma para build/testes unitários e outra, geralmente mais enxuta, para produção (sem compiladores/ferramentas de debug), o que reduz a superfície de ataque.
- A doc recomenda a imagem Alpine ("controlada e pequena, menos de 6 MB, ainda assim uma distribuição Linux completa") na seção `FROM`.
- Tags são mutáveis; para garantir a mesma imagem sempre, fixe por digest (`FROM alpine:3.21@sha256:...`). Contrapartida: você abre mão de correções automáticas (ver `docker-dockerfile`).

## `FROM scratch`

- Imagem reservada e mínima; sinaliza que o próximo comando é a primeira camada do sistema de arquivos.
- Aparece no Docker Hub, mas **não dá para** fazer pull, executar nem marcar uma imagem com o nome `scratch`; só referenciar no Dockerfile.

```dockerfile
# syntax=docker/dockerfile:1
FROM scratch
ADD hello /
CMD ["/hello"]
```

- Só funciona se o binário **não tiver dependências de runtime**. A doc cita como dependências comuns: runtimes de linguagem, bibliotecas C dinamicamente ligadas e certificados de CA. Por isso `FROM scratch` é "difícil para qualquer coisa além de programas pequenos e simples"; ao mesmo tempo, incluir só o necessário reduz tamanho e superfície de ataque.

## Criar uma imagem completa a partir de tar

Exemplo da doc (Ubuntu 24.04, codinome `noble`):

```bash
sudo debootstrap noble noble > /dev/null
sudo tar -C noble -c . | docker import - noble
docker run noble cat /etc/lsb-release
```

O processo depende da distribuição; há scripts de exemplo em `contrib` do repositório Moby.

## O que a doc não diz (nestas páginas)

- Comparação entre Alpine, slim e distroless; a doc consultada não cita `distroless` nem imagens `-slim` como recomendação.
- Quando preferir uma base a outra por linguagem.
- Imagens Docker Hardened (existem páginas próprias na doc, não lidas para esta skill).
