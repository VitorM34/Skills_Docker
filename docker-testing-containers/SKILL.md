---
name: docker-testing-containers
description: Testar aplicações com containers conforme a documentação oficial - Testcontainers para dependências reais descartáveis em testes e teste da imagem antes do push no CI. Use quando o usuário quiser banco ou serviço descartável para testes de integração ou validar uma imagem antes de publicá-la.
---

# Docker: testes com containers

Fontes (conferido no texto): https://docs.docker.com/testcontainers/ , `build/ci/github-actions/test-before-push/`, `build/ci/`, `compose/how-tos/startup-order/`. A doc do Docker trata Testcontainers de forma resumida e remete ao site do projeto.

## Testcontainers

Bibliotecas open source para subir dependências reais (bancos, filas etc.) em containers para desenvolvimento e testes, para que seus testes usem os **mesmos serviços da produção**, sem mocks nem serviços em memória.

- Docker patrocina as implementações de **Go** e **Java**; as demais são mantidas por comunidade.
- Precisa de um runtime compatível com a API do Docker. Docker no Linux e Docker Desktop (Mac/Windows) são detectados automaticamente; Docker remoto ou alternativas podem exigir configuração e não são testados no fluxo principal.
- Quickstarts: https://golang.testcontainers.org/quickstart/ e https://java.testcontainers.org/quickstart/junit_5_quickstart/ (a API e exemplos ficam lá, não na doc do Docker; **leia antes de escrever código**).

## Testar a imagem antes de publicar (CI)

No GitHub Actions: build com `load: true` e tag de teste, `docker run --rm <tag>` e só então o build com `push: true` (ver `docker-ci-cd`).

## Dependências com Compose

Para testes que sobem um stack Compose, use `healthcheck` + `depends_on: condition: service_healthy` para esperar o banco ficar pronto (ver `docker-healthchecks`).

## Ambiente de build reprodutível

A doc de CI recomenda rodar build e testes dentro de um container definido por Dockerfile.

## O que a doc não diz

- API das bibliotecas Testcontainers (fica na documentação do próprio projeto).
- Estratégia de testes (quantos, cobertura, paralelismo) e como configurar Testcontainers no seu CI.
