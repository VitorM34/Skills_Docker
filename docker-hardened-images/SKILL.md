---
name: docker-hardened-images
description: Docker Hardened Images (DHI) conforme a documentação oficial - assinaturas Community/Select/Enterprise, dhi.io e docker login, tipos de imagem (dev, runtime, static, fips, compat, sfw), migrar Dockerfile (usuário nonroot, sem shell, portas acima de 1024), verificar atestados com Docker Scout/cosign/regctl, escanear, políticas dhi/policies, espelhar e customizar com docker dhi, debug com docker debug. Use ao adotar, migrar, verificar ou depurar imagens hardened.
---

# Docker: Docker Hardened Images (DHI)

Fontes (conferido no texto): https://docs.docker.com/dhi/ e as páginas `get-started`, `explore/what`, `explore/available`, `how-to/use`, `how-to/search-evaluate`, `how-to/verify`, `how-to/scan`, `how-to/policies`, `how-to/mirror`, `how-to/customize`, `how-to/hardened-packages`, `how-to/troubleshoot`, `migration/` (checklist e exemplos), `tools/cli`, `explore/scanner-integrations`.

## 1. O que é e quem tem o quê

A doc define DHI como imagens, Helm charts e pacotes de sistema "minimal, secure, production-ready" mantidos pela Docker. Três assinaturas:

| Recurso | Community | Select | Enterprise |
|---|---|---|---|
| Imagens mínimas, quase zero CVEs, SBOM e proveniência SLSA Build L3, catálogo open source (Apache 2.0) | sim | sim | sim |
| Variantes FIPS/STIG | não | sim | sim |
| Correção de CVE crítica em menos de 7 dias com SLA | não | sim | sim |
| Customizações | não | até 5 | ilimitadas |
| Repositório de Hardened System Packages / catálogo completo | não | não | sim |
| Extended Lifecycle Support (add-on, +5 anos) | não | não | disponível |

Preços e detalhes: a doc remete à página comercial da Docker; **a doc não traz preço**.

## 2. Autenticar e referenciar

| Assinatura | Referência da imagem | Login |
|---|---|---|
| Community | `dhi.io/<imagem>:<tag>` | `docker login dhi.io` |
| Select e Enterprise | `<sua-org>/<imagem>:<tag>` (repositório espelhado) | `docker login` |

Para `dhi.io` a doc aceita Docker ID e senha, token de acesso pessoal (PAT), token de acesso da organização (OAT, com o namespace da organização como usuário) ou, no GitHub Actions, um token Docker emitido por conexão OIDC.

```bash
docker login dhi.io
docker pull dhi.io/python:3.13
docker run --rm dhi.io/python:3.13 python -c "print('Hello from DHI')"
```

## 3. Achar e comparar imagens

- Catálogo: https://hub.docker.com/hardened-images/catalog (busca e filtros), ou pela CLI:

```bash
docker dhi catalog list                    # tudo
docker dhi catalog list --type image
docker dhi catalog list --filter python
docker dhi catalog list --fips             # ou --stig
docker dhi catalog get python              # tags e contagem de CVEs
```

- Comparar com a imagem comum (precisa de Docker Desktop e `docker login dhi.io`):

```bash
docker scout compare dhi.io/python:3.13 --to python:3.13 --platform linux/amd64 --ignore-unchanged
```

A saída da doc (só exemplo, muda com novos CVEs) mostra, no `## Overview`, vulnerabilidades, tamanho e número de pacotes lado a lado. No exemplo da doc o Python caiu de 412 MB para 35 MB e de 610 para 80 pacotes.

## 4. Tipos de imagem (pelo sufixo da tag)

- **Base:** Debian (glibc) ou Alpine (musl). Exemplo de tag: `3.9.23-debian12`, `3.9.23-alpine3.21`. A doc diz que, se estiver em dúvida, comece pela base que você já conhece, e que Debian tende a ter a maior compatibilidade.
- **Runtime x `-dev`:** runtime sem shell nem gerenciador de pacotes; `-dev` tem shell, gerenciador de pacotes, root e ferramentas. A doc diz que `-dev` aumenta a superfície de ataque e **não é recomendado como runtime de produção**.
- **`static`:** repositório para executáveis compilados. Diferente de `FROM scratch`, traz atestados e pacotes essenciais como `ca-certificates`.
- **`-fips` e STIG-ready:** módulos criptográficos validados em FIPS 140; STIG-ready tem atestado de scan STIG. Só com Select ou Enterprise.
- **`-compat`:** ferramentas extras para compatibilidade com Helm charts e casos especiais.
- **`-sfw-dev` / `-sfw-ent-dev`:** variantes `dev` com o Socket Firewall (free; ou enterprise, que exige chave de API da Socket) para monitorar a instalação de pacotes e bloquear pacotes maliciosos no build. Nem toda imagem tem as duas.
- Há também variantes específicas de cada imagem (a doc cita PHP-FPM, build nativo e edições de banco).

## 5. Usar no Dockerfile

Multi-stage, exemplo da doc de migração (Node.js):

```dockerfile
FROM dhi.io/node:22-alpine3.23-dev AS builder
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .

FROM dhi.io/node:22-alpine3.23
ENV PATH=/app/node_modules/.bin:$PATH
COPY --from=builder --chown=node:node /usr/src/app /app
WORKDIR /app
CMD ["index.js"]
```

Executável compilado com `static` (exemplo da doc):

```dockerfile
FROM dhi.io/golang:1.22-dev AS build
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o myapp

FROM dhi.io/static:20230311
COPY --from=build /app/myapp /myapp
ENTRYPOINT ["/myapp"]
```

Confira as tags existentes no catálogo; os números acima são os da doc. Para mais linguagens a doc tem exemplos de Go, Python, Node.js, Java e .NET em `dhi/migration/examples/`.

## 6. Checklist de migração (doc)

| Item | O que fazer |
|---|---|
| Base | Trocar o `FROM` por uma DHI |
| Pacotes | Instalar só em estágios `-dev` (`apk` no Alpine, `apt` no Debian) e copiar os artefatos; o runtime não tem gerenciador de pacotes |
| Usuário | Runtime roda como **nonroot, UID 65532**; arquivos e pastas precisam ser legíveis/graváveis por ele |
| Multi-stage | `dev` ou `sdk` no build, imagem sem `-dev` no final |
| Certificados | Remover passos que instalam `ca-certificates` (já vem) |
| Portas | Ouvir em **1025 ou acima** (nonroot não liga abaixo de 1024 no Kubernetes ou no Engine anterior à 20.10); publique com `-p 80:8080` |
| Entrypoint | Conferir com `docker inspect` ou na página da imagem; ajustar `ENTRYPOINT`/`CMD` |
| Sem shell | Mover `RUN` e `SHELL` para estágios `-dev` |

Caminhos manuais descritos pela doc: migrar de imagens Alpine/Debian (Docker Official Images), de Ubuntu e de Wolfi. A doc também descreve migrar com o Gordon (assistente de IA da Docker); essa página não foi detalhada aqui.

## 7. Depurar (sem shell)

Segundo a página de troubleshooting:

```bash
docker debug myapp                      # anexa um container de debug efêmero sem alterar a imagem
docker run -it --rm dhi.io/python:3.13-dev sh   # variante -dev (não para produção)
```

Alternativa: montar uma imagem de ferramentas com image mount, sem mexer na imagem original:

```bash
docker run --rm -it --pid container:myapp \
  --mount type=image,source=busybox,destination=/dbg,ro \
  dhi.io/python:3.13 /dbg/bin/sh
```

Problemas comuns listados: permissões (usuário nonroot), portas privilegiadas, ausência de shell, entrypoint diferente da Docker Official Image, ausência de gerenciador de pacotes. A página da imagem no Docker Hub informa o usuário, o shell e o entrypoint de cada variante.

## 8. Verificar atestados e assinaturas

Chave pública da Docker para DHI: https://registry.scout.docker.com/keyring/dhi/latest.pub (também em https://github.com/docker-hardened-images/keyring). A doc recomenda o Docker Scout; `regctl` e `cosign` também funcionam.

```bash
docker pull dhi.io/<imagem>:<tag>        # deixe a cópia local atualizada, senão "No attestation found"
docker scout attest list dhi.io/<imagem>:<tag>
docker scout attest get --predicate-type https://cyclonedx.org/bom/v1.6 dhi.io/<imagem>:<tag>
docker scout attest get dhi.io/<imagem>:<tag> --predicate-type https://scout.docker.com/sbom/v0.1 --verify
```

Se a imagem existe localmente, prefixe com `registry://` (por exemplo `registry://dhi.io/python:3.13`).

Com `cosign`, depois de obter o digest do atestado (`regctl artifact list ... --external registry.scout.docker.com/<org>/<imagem> --platform linux/amd64`):

```bash
cosign verify <digest-do-atestado> \
  --key https://registry.scout.docker.com/keyring/dhi/latest.pub \
  --insecure-ignore-tlog=true
```

A doc explica o `--insecure-ignore-tlog=true` (e `--skip-tlog` no Scout): os atestados DHI nem sempre são gravados no log público Rekor, para não expor dados privados do cliente (por exemplo o namespace da organização). A assinatura continua verificada contra a chave pública da Docker. Para listar atestados com ORAS, a doc exige `--platform`; sem ele só aparece a assinatura do índice.

Atestados citados: SBOM, proveniência, relatório de vulnerabilidades e changelog; no resumo do produto, também VEX.

## 9. Escanear

- Docker Scout e Grype funcionam com todas as DHI; o Trivy só funciona com imagens que **não** usam o feed de avisos da DHI (`id: dhi` em `os-release`). O Wiz lê o feed (use `--driver=extractWithLayers`).
- `docker scout cves dhi.io/<imagem>:<tag> --platform <plataforma>`.
- **Imagem filha:** ao construir sobre uma DHI, use `--provenance=mode=max --sbom=true`; sem isso o Scout não identifica a base e mostra CVEs que o VEX da base já suprimiria (falsos positivos). Os VEX da base e da imagem filha se somam; para o seu, `docker scout attestation add --file child-vex.json --predicate-type https://openvex.dev/ns/v0.2.0 <imagem>`.
- Em CI, a doc traz um workflow do GitHub Actions que constrói, roda `docker/scout-action` com `only-severities: critical,high` e `exit-code: true`, e só então faz o push.

## 10. Políticas DHI para as suas imagens

A Docker publica as políticas em `dhi/policies` (código Rego em github.com/docker-hardened-images/policies). Para checar uma imagem sua contra o mesmo padrão:

```bash
docker login
docker scout policy <imagem> --policy-bundle dhi/policies:latest
docker scout policy <imagem> --policy-bundle dhi/policies:latest --policy-config ./config.json
```

Políticas do pacote (nome estável para o `--policy-config`): `dhi-default-non-root-user`, `fixable-vulnerabilities` (SLA de 7 dias para crítica e alta, 30 para as demais), `high-profile-vulnerabilities`, `dhi-no-embedded-malware`, `dhi-no-embedded-secrets`, `dhi-no-failing-tests`, `dhi-signed-supply-chain-attestations`, `dhi-unintentional-shell-or-package-manager`, `dhi-stig-scan-score`. A doc diz que elas **não** verificam se a imagem é uma DHI, e sim se atende ao mesmo padrão.

## 11. Select e Enterprise: espelhar e customizar

**Exige assinatura DHI Select ou Enterprise** (ou teste ativo) para espelhar, customizar e variantes de conformidade. A CLI `docker dhi` vem no Docker Desktop 4.65 ou superior (ou o binário `dhictl`).

```bash
docker dhi mirror start --org <org> dhi/python,<org>/dhi-python
docker dhi mirror start --org <org> dhi/golang,<org>/dhi-golang --dependencies
docker dhi mirror list --org <org>
docker dhi mirror stop dhi-python --org <org>              # o repositório fica, sem atualizações
docker dhi mirror stop dhi-python --org <org> --delete     # remove o repositório

docker dhi customization prepare golang 1.25 --org <org> --destination <org>/dhi-golang --name "golang with git" > my-customization.yaml
docker dhi customization create my-customization.yaml --org <org>
docker dhi customization list --org <org>
```

- O repositório espelhado aparece na sua organização com prefixo `dhi-` (por exemplo `dhi-python`) e continua recebendo imagens atualizadas.
- Quem espelha: donos e editores da organização, ou membros com papel customizado que inclua a permissão; com CLI ou Terraform também vale um OAT com os escopos certos.
- Customizar permite adicionar pacotes, artefatos OCI (certificados, ferramentas), variáveis de ambiente e rótulos. A doc diz que a Docker **reconstrói automaticamente** a customização quando a base recebe patch, assinando e atestando no mesmo nível SLSA Build L3.
- Para espelhar para outro registry (ECR, Artifact Registry, GHCR, Harbor), é preciso copiar **a imagem e os atestados**; só a imagem não leva SBOM, proveniência e VEX. A doc cita `regctl` (e `regsync` para sincronizar). Origens: `docker.io/<org>/<repo>` para a imagem e `registry.scout.docker.com/<org>/<repo>` para os atestados.
- Webhook no repositório espelhado: o payload traz um objeto extra `dhi_metadata` com o changelog.
- Há provider Terraform (`dhi_mirror`, com `els = true` para Extended Lifecycle Support).

## 12. CI e Kubernetes

- **GitHub Actions:** a doc mostra autenticação por OIDC (troca do token do GitHub por um token Docker de 5 minutos; o token do GitHub não serve como senha do registry), com usuário igual ao namespace da organização.
- **Kubernetes:** é preciso um image pull secret. `--docker-server` é `dhi.io` para Community, `docker.io` para espelhos no Hub, ou o host do seu registry.

```bash
kubectl create -n <namespace> secret docker-registry <nome> \
  --docker-server=<registry> --docker-username=<usuario> \
  --docker-password=<token> --docker-email=<email>
```

## O que a doc não diz / não coberto aqui

- Preço das assinaturas: só a tabela de recursos; valores ficam na página comercial.
- Detalhes de construção das DHI (processo de build, SLSA, CIS, STIG, FIPS, distroless) estão em `dhi/explore/`; esta skill só resume o que afeta o uso.
- Helm charts DHI, pacotes de sistema (Hardened System Packages), região EU, API, MCP server e Terraform: existem páginas próprias em `dhi/how-to/helm`, `dhi/how-to/hardened-packages`, `dhi/explore/eu-region`, `dhi/tools/`; não foram detalhadas aqui.
- Cada exemplo de tag (`3.13`, `22-alpine3.23`, `static:20230311`) é o da doc; as tags disponíveis mudam. Consulte o catálogo.
- Nada foi executado num ambiente real; é a transcrição conferida da doc.
