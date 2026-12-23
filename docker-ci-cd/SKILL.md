---
name: docker-ci-cd
description: Construir, testar e publicar imagens Docker em CI/CD conforme a documentação oficial - GitHub Builder (workflow reutilizável), actions docker/build-push-action, login-action, metadata-action, cache type=gha, tags semver, teste antes do push, multi-plataforma, SBOM/provenance e Docker Scout. Use quando o usuário quiser um pipeline de GitHub Actions (ou outro CI) para imagens Docker.
---

# Docker: CI/CD

Fontes (conferido no texto): https://docs.docker.com/build/ci/ , `build/ci/github-actions/` e subpáginas `test-before-push`, `manage-tags-labels`, `cache`, `multi-platform`, `attestations`, `secrets`; `scout/integrations/ci/gha/`. As versões das actions abaixo são as da doc no momento da leitura; confira antes de usar.

## Docker no CI

A doc cita dois usos: **o container como ambiente de build** (reprodutível; atualizar runtime vira trocar tag/digest no Dockerfile) e publicar imagens. "Docker in Docker" (imagem oficial `docker`) também é um caminho. A doc tem guias detalhados para **GitHub Actions**; para GitLab, CircleCI e Render, só aponta para a documentação deles.

## GitHub Actions: duas formas

**1. Docker GitHub Builder** (workflows reutilizáveis mantidos pela Docker; a doc diz para começar por ele nos builds suportados). Cuida de Buildx, plataformas, metadados e assinatura:

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
jobs:
  build:
    uses: docker/github-builder/.github/workflows/build.yml@v1
    permissions:
      contents: read
      id-token: write          # assinatura via OIDC
    with:
      output: image
      push: ${{ github.event_name != 'pull_request' }}
      set-meta-labels: true
      meta-images: ${{ vars.DOCKERHUB_USERNAME }}/my-image
    secrets:
      registry-auths: |
        - registry: docker.io
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
```

Pontos: é chamado com `uses` no nível do job; **não roda testes da aplicação**; não carrega imagem no store do runner; com `push: false` não faz login nem assina, então PRs de forks funcionam sem segredos; arquivos alterados em outro job não entram no build (usa a referência Git que disparou).

**2. Actions individuais** (quando precisa de passos no mesmo runner):

```yaml
      - uses: docker/metadata-action@v6
        id: meta
        with:
          images: ${{ vars.DOCKERHUB_USERNAME }}/my-image
      - uses: docker/login-action@v4
        if: github.event_name != 'pull_request'
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - uses: docker/setup-buildx-action@v4
      - uses: docker/build-push-action@v7
        with:
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

Por padrão a `build-push-action` usa o **contexto Git** (não precisa de checkout e não vê mudanças de passos anteriores; para isso, faça checkout e use contexto de caminho).

Credenciais: Docker Hub com **personal access token** como secret `DOCKERHUB_TOKEN` e usuário como variável `DOCKERHUB_USERNAME`.

## Testar antes do push (exemplo da doc)

1. `build-push-action` com `load: true` e uma tag de teste.
2. `docker run --rm <tag-de-teste>`.
3. `build-push-action` com `push: true` (multi-plataforma). A camada `linux/amd64` é reaproveitada do cache interno; só `arm64` é construída de novo.

## Tags semver

Na `metadata-action` (ou `meta-tags` do Builder): `type=ref,event=branch`, `type=ref,event=pr`, `type=semver,pattern={{version}}`, `{{major}}.{{minor}}`, `{{major}}`, `type=sha`, `type=schedule`; gatilho `tags: ["v*.*.*"]`. Para GHCR, permissão `packages: write` e login com `GITHUB_TOKEN`.

## Cache

- Actions individuais: `cache-from: type=gha` e `cache-to: type=gha,mode=max`. O backend `gha` só funciona dentro de um workflow do GitHub.
- Builder: cache **desligado** por padrão; `cache: true`, `cache-mode: max`, `cache-scope` por imagem.
- Só a API v2 do cache do GitHub é suportada (Buildx >= 0.21.0, BuildKit >= 0.20.0).
- Outros backends: ver `docker-buildkit-cache`.

## Multi-plataforma

Builder: `platforms: linux/amd64,linux/arm64` distribui cada plataforma num runner nativo (`distribute: true` padrão). Actions individuais: `setup-qemu-action` + `platforms`. Ver `docker-buildx-multiplatform`.

## Atestados e segredos

- `build-push-action`: provenance automática (`mode=max` em repo público, `min` em privado); com `load: true` **não há atestados** (exigem push direto ao registry).
- **Atenção:** provenance `max` expõe valores de build args. Use secret mounts (`docker-secrets-management`); se vazou, rotacione o segredo.
- Builder: `sbom: true`; provenance `max` em repo público e `min` em privado, sem opção para mudar.

## Scan no pull request

`docker/scout-action` com `command: compare`, `to-env: production`, `only-severities: critical,high` e `ignore-unchanged: true` comenta no PR o que mudou em relação à imagem de produção (requer Scout habilitado no repositório e o ambiente `production` configurado). Ver `docker-supply-chain`.

## Assinatura

Para um pipeline completo com SBOM, gate do Scout e assinatura Cosign keyless, há o tutorial https://docs.docker.com/learn/content/build-a-trusted-delivery-pipeline/ (ver `docker-supply-chain`).

## Veja também

- `docker-bake`: workflow reutilizável `bake.yml` (um target por chamada) e overrides com `set` e `vars`.
- `docker-build-checks`: `docker/build-push-action` 6.6.0+ e `docker/bake-action` 5.6.0+ suportam as checks; no GitHub Actions as violações aparecem no diff do pull request.

## O que a doc não diz

- Pipeline de **deploy** depois do push (SSH, Swarm, nuvem): não está nas páginas de CI lidas; ver `docker-deploy-single-host`.
- Guias próprios para GitLab, Jenkins, etc.
- Custo de minutos ou tempos esperados de build.
