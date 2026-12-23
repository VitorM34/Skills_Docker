---
name: docker-supply-chain
description: Segurança da cadeia de suprimentos de imagens Docker conforme a documentação oficial - escolher imagens confiáveis (Docker Official Images, Verified Publisher, Docker Hardened Images), fixar versão e digest, atestados SBOM e provenance (--sbom, --provenance), Docker Scout (quickview, cves, recommendations, policy) e o estado do Docker Content Trust. Use quando o usuário quiser saber o que há numa imagem, escanear vulnerabilidades ou provar de onde ela veio.
---

# Docker: cadeia de suprimentos de imagens

Fontes (conferido no texto): https://docs.docker.com/build/building/best-practices/ , `docker-hub/image-library/trusted-content/`, `dhi/`, `build/metadata/attestations/` (+ `sbom/`, `slsa-provenance/`), `scout/` (+ `explore/analysis/`, `policy/`, `how-tos/view-create-sboms/`), `reference/cli/docker/scout/*`, `engine/security/trust/`, `retired/`.

## 1. Escolha da imagem base (doc)

- Use imagens de fonte confiável: **Docker Official Images** (curadas, documentadas, atualizadas com regularidade), **Verified Publisher** e **Docker-Sponsored Open Source**. A página de trusted content cita também **Docker Hardened Images (DHI)**. Detalhes de uso, migração e verificação: skill `docker-hardened-images`.
- **DHI**: imagens mínimas mantidas pela Docker, com SBOM verificável, proveniência SLSA Build L3, execução como não-root por padrão e variantes distroless. A edição Community é gratuita (Apache 2.0); SLA de correção de CVE crítica em < 7 dias, variantes FIPS/STIG e customizações são das assinaturas Select/Enterprise. Preços: a doc remete à página de comparação, não consultada.
- Imagens menores reduzem o número de vulnerabilidades introduzidas por dependências (ver `docker-base-images`, `docker-image-size`).

## 2. Fixar versões

Tags são mutáveis: `FROM alpine:3.21` resolve para o último patch de `3.21`. Para **integridade total** da cadeia, fixe o **digest**: `FROM alpine:3.21@sha256:<digest>`; assim o build usa exatamente aquela imagem. A política padrão do Docker Scout "No outdated base images" também verifica se os digests fixados correspondem à versão correta e marca como não conforme quando o publisher atualizou a imagem. Para manter bases atualizadas, a doc sugere o **GitHub Dependabot** (`package-ecosystem: "docker"`), que abre PRs com novas tags e digests em agenda (melhor que uma tag que muda sozinha: você controla e tem trilha de auditoria). `docker scout recommendations` mostra atualizações disponíveis.

## 3. Atestados de build (SBOM e provenance)

BuildKit gera os atestados durante o build e os anexa ao índice da imagem (formato in-toto JSON).

```bash
docker buildx build --sbom=true --push -t <ns>/<img>:<tag> .                # SBOM (opt-in)
docker buildx build --provenance=mode=max .                                  # provenance detalhada
docker buildx build --provenance=false .                                     # desligar (mode=min é o padrão)
docker buildx build --sbom=true --output type=local,dest=out .               # validar: gera out/sbom.spdx.json
```

- **SBOM**: lista nome, versão, licença, autores e identificador de cada pacote. Por padrão só o **estágio final** é escaneado; para incluir contexto e estágios de build use os build args `BUILDKIT_SBOM_SCAN_CONTEXT` e `BUILDKIT_SBOM_SCAN_STAGE`. A doc manda **validar o SBOM antes de dar push**.
- **Provenance** (SLSA v1 por padrão): `mode=min` (padrão) é seguro para todos os builds; `mode=max` inclui definição LLB, Dockerfile completo e source maps e **expõe valores de build args**.
- Requisitos: driver `docker-container` suporta; driver `docker` exige o **containerd image store** (senão: `Attestation is not supported for the docker driver`). O image store clássico não guarda atestados.

## 4. Docker Scout

Serviço que monta o SBOM da imagem e compara com bancos de vulnerabilidades continuamente atualizados. A análise é ativada por repositório (Docker Hub integrado por padrão); o limite de assinatura (repositórios incluídos) está na página de preços, não lida. Análise pontual por CLI ou Docker Desktop **não guarda dados** da imagem.

```bash
docker scout quickview <imagem>             # resumo (alias: qv); sem argumento usa a última imagem construída
docker scout cves <imagem>                  # CVEs; filtros: --only-severity critical,high  --only-fixed  --ignore-base  --format sarif
docker scout recommendations <imagem>       # atualização/refresh da imagem base
docker scout sbom <imagem>                  # --format spdx | list
docker scout policy <imagem>                # avalia políticas localmente ou em CI
```

Usa o SBOM atestado se existir (recomendado); senão indexa o conteúdo. Políticas nativas: vulnerabilidades por severidade (por padrão críticas e altas com correção disponível), sem licenças copyleft, sem bases desatualizadas, vulnerabilidades de alto perfil, atestados da cadeia, usuário padrão não-root e bases aprovadas. `docker scout policy` roda localmente sem enviar dados ao serviço Scout.

## 5. Docker Content Trust (DCT)

Assinaturas digitais por tag (`export DOCKER_CONTENT_TRUST=1`, `docker trust`). **Atenção**: a doc marca o DCT como **sendo aposentado**: o serviço Notary v1 em `notary.docker.io` desliga em **8 de dezembro de 2026**; quem nunca usou `DOCKER_CONTENT_TRUST=1` nem `docker trust` não é afetado, e a doc cita Sigstore/Cosign e Notation como alternativas modernas. Essa data já passou em relação a hoje; não verifiquei o estado atual do serviço. Não recomende DCT para projetos novos.

## 6. Assinar e verificar com Cosign

Fonte: https://docs.docker.com/learn/content/prove-where-your-image-came-from/ (tutorial do Docker Learn).

```bash
docker buildx imagetools inspect <ns>/<img>:<tag>      # pega o digest
cosign generate-key-pair                               # cosign.key (privada, nunca commitar) e cosign.pub
cosign sign --key cosign.key <ns>/<img>@sha256:<digest>
cosign verify --key cosign.pub <ns>/<img>@sha256:<digest>   # status 0 = verificado
cosign tree <ns>/<img>@sha256:<digest>                 # o que referencia o digest
```

- Assine o **digest**, não a tag: a tag pode mudar entre a conferência e a assinatura.
- **Por padrão o Cosign registra a assinatura no log público Rekor, mesmo com repositório privado**, sem perguntar, e a entrada não pode ser removida (contém hash, assinatura e chave pública; não o conteúdo da imagem). Avise o usuário antes.
- Chave em arquivo serve para aprender; para produção o tutorial aponta `cosign generate-key-pair --kms`.
- Sem chave ("keyless", identidade do workflow via OIDC) e exigência da assinatura no cluster (Kyverno, Kubernetes): https://docs.docker.com/learn/content/build-a-trusted-delivery-pipeline/ e https://docs.docker.com/learn/content/only-run-trusted-images-in-production/

## O que a doc não diz

- Passo a passo com Notation: não lido/encontrado.
- Quais CVEs bloquear ou limites de severidade "certos" para seu caso: o padrão da política é o único valor citado.
- Escaneamento em runtime de containers em execução.
