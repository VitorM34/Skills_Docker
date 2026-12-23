---
name: docker-hub
description: Docker Hub conforme a documentação oficial - criar repositório (regras de nome, visibilidade), tag e push, tags imutáveis, Image Management, mover e migrar imagens, acesso (colaboradores, teams, OAT), arquivar e excluir, webhooks, image security insights, artefatos OCI, limites de pull e abuse limit, espelho (pull-through cache e registry-mirrors), conteúdo confiável, erros 429/500 e Automated Builds descontinuados. Use ao publicar, organizar ou resolver problemas no Docker Hub.
---

# Docker: Docker Hub

Fontes (conferido no texto): https://docs.docker.com/docker-hub/ e as páginas `quickstart`, `repos/create`, `repos/manage/hub-images/` (`push`, `tags`, `immutable-tags`, `manage`, `move`, `bulk-migrate`, `oci-artifacts`), `repos/manage/access`, `repos/manage/webhooks`, `repos/manage/information`, `repos/manage/vulnerability-scanning`, `repos/manage/builds/` (+ `migrate`), `repos/archive`, `repos/delete`, `settings`, `usage/` (+ `pulls`, `manage`), `image-library/` (`trusted-content`, `security-metadata`, `mirror`, `search`), `troubleshoot`, `mcp-server`.

Para o essencial de `pull`, `tag`, `push`, `login` e a tabela de limites, veja também `docker-images-registry`. Esta skill cobre o que é específico do Hub.

## 1. Como interagir

Interface web, **Docker Hub API**, a **Docker Hub CLI** (a doc a chama de experimental) e o **Docker Hub MCP server** (para agentes de IA). Pré-requisito do quickstart: Docker instalado e conta Docker **verificada**.

## 2. Primeiros passos (quickstart da doc)

```bash
docker search --filter is-official=true nginx    # na CLI não dá para navegar por categoria
docker run -p 8080:80 --rm nginx                 # puxa e roda sem docker pull antes
docker build -t <SEU-USUARIO>/nginx-custom .
docker push <SEU-USUARIO>/nginx-custom           # cria o repositório se não existir
```

Para o push é preciso estar logado (`docker login` ou Docker Desktop) e nomear a imagem como `<namespace>/<repositório>`.

## 3. Criar repositório

Em **My Hub > Repositories > Create repository**:

- Namespace: sua conta, ou uma organização onde você é owner ou editor.
- Nome: único, **2 a 255 caracteres**, só minúsculas, números, hífen e underscore. **Não dá para renomear depois.**
- Descrição curta: até **100 caracteres** (aparece na busca e em `docker search`).
- Visibilidade: **Public** (aparece na busca e qualquer um puxa) ou **Private**. Para organizações, a doc recomenda **Private** na dúvida.
- Overview: sincronizado do `README.md` do repositório de código a cada build bem-sucedido quando há Automated Builds.

Configurações do namespace (**Settings > Default privacy**): "Disable public repositories" (só organizações; não afeta repositórios já públicos) e "Default repository privacy" (vale para repositórios criados por `docker push` quando ainda não existem; não dá para configurar se "Disable public repositories" estiver ligado).

## 4. Tags e push

```bash
docker tag <ORIGEM>[:TAG] <NAMESPACE>/<REPO>[:TAG]
docker push <NAMESPACE>/<REPO>:<TAG>
```

Sem tag, vale `latest`. Também se pode nomear no `docker build -t` ou no `docker commit`. Para anexar SBOM e proveniência no push:

```bash
docker buildx build --sbom=true --provenance=mode=max --tag <NAMESPACE>/<REPO>:v1.0 --push .
```

Apagar tag: só o owner ou membros com permissão, na aba **Tags**; tags imutáveis não podem ser apagadas.

### Tags imutáveis (a doc marca como Beta)

Em **Settings > General > Tag mutability settings**: todas mutáveis (padrão), **todas imutáveis** (inclui `latest`) ou **tags específicas** por regex (sintaxe RE2, do pacote `regexp` do Go). Com a opção ligada não é possível enviar outra imagem com o mesmo nome de tag; use uma tag nova a cada versão.

## 5. Gerenciar imagens

- **Image Management** (aba do repositório): filtra por Tagged, Image index ou Image; ordena por tamanho, último push, último pull. Imagens **sem pull há mais de 6 meses** aparecem como **Stale**. Selecionar um índice remove também as imagens que ninguém mais referencia. Exclusão em massa: endpoint de deleção da API do registry. Imagens com tag imutável não podem ser excluídas.
- **Mover entre repositórios** (conta pessoal para outra, ou para organização): `docker pull`, `docker tag` com o novo namespace e `docker push` com a nova conta.
- **Migração em massa:** a doc recomenda `crane cp <origem> <destino>` (alternativa: `regctl image copy`), que copia de registry para registry sem baixar localmente e preserva multi-arch. Só migra imagens **com tag**; manifests sem tag não são enumeráveis pela API (dá para migrar por digest).
- **Excluir repositório:** apaga todas as imagens e as configurações de build, **não dá para desfazer**; confirma-se digitando o nome. **Arquivar:** o repositório fica somente leitura (sem push, informações não editáveis, rótulo "Archived"), mas continua puxável; dá para desarquivar. O Hub destaca repositórios sem atualização há mais de um ano.

## 6. Acesso

- Visibilidade: pública (todos puxam) ou privada (só quem tem permissão).
- **Colaboradores** (só repositório **pessoal**): push e pull, sem tarefas administrativas e sem adicionar outros. Ilimitados em repositórios públicos; contas Docker Pro podem ter **1** colaborador em privado.
- Repositório de **organização**: usa papéis, **teams** (permissões por repositório na aba Permissions) e **organization access tokens (OAT)** com permissões finas.
- **Gated distribution** (a doc marca como Early Access; contato com vendas): publicadores compartilham imagens privadas com clientes externos como **distributor members** (pull-only, só nos repositórios do team); esses membros só podem ser convidados **pela API**.

## 7. Webhooks

POST para uma URL (até **255 caracteres**) a cada push no repositório. Em repositório pessoal só o dono cria (colaborador não); em organização, owner, editor ou membro de team com admin no repositório. Pela API: PAT com permissão de delete, ou OAT com escopo `scope-webhook-edit` ou maior. Há histórico de entregas (View History). O campo `callback_url` do payload é legado e não é mais suportado. Em repositório espelhado de DHI o payload ganha `dhi_metadata` (ver `docker-hardened-images`).

## 8. Segurança das imagens

- **Docker Scout image analysis**: ligue em **Settings > Image security insight settings**; o Scout analisa as imagens do repositório (SBOM e vulnerabilidades). Desligar = opção **None**.
- **Security metadata**: o Hub mostra assinaturas, SBOMs e proveniência que o publicador anexou (manifests de atestado no índice, referrers OCI, ou tags `sha256-<digest>.att` / `<tag>-metadata`). **O Hub não valida a assinatura nem quem assinou**; verifique você mesmo com cosign ou ORAS.

## 9. Artefatos OCI

O Hub guarda qualquer artefato OCI (Helm charts, SBOM, assinaturas, proveniência, relatórios). Use um cliente de registry: **ORAS** ou o próprio **Helm 3.0.0 ou superior** (`helm create`, `helm package`, `helm registry login registry-1.docker.io -u <USUARIO>`, `helm push <chart>.tgz oci://registry-1.docker.io/<USUARIO>`).

## 10. Limites e uso

| Tipo de usuário | Pulls por 6 horas | Repos públicos | Repos privados |
|---|---|---|---|
| Business, Team, Pro (autenticado) | ilimitado | ilimitado | ilimitado |
| Personal (autenticado) | 200 | ilimitado | até 1 |
| Sem autenticação | 100 por IPv4 ou IPv6 /64 | n/a | n/a |

Sujeito a **fair use**: transferência, pulls ou armazenamento excessivos podem gerar limitação ou cobrança.

- **O que conta como pull:** a checagem de versão (version check) **não** conta; imagem normal = 1 pull; multi-arch conta **1 por arquitetura**.
- **Atribuição:** pulls privados vão para o dono do namespace; públicos dependem de domínio verificado e de organizações de que você participa (com várias organizações, vai para o namespace pessoal). Autentique-se para a atribuição correta.
- **Como autenticar:** Docker Desktop (Sign in), Docker Engine (`docker login`), **Swarm: `--with-registry-auth`**, GitHub Actions (`docker/login-action`), Kubernetes (image pull secret), plataformas de terceiros (a doc lista as instruções de cada uma). Plataformas que compartilham IP podem causar **abuse rate limiting** mesmo autenticado.
- **Abuse rate limit:** vale para todas as requisições (páginas, APIs, pulls), por IPv4 ou IPv6 /64, na ordem de **milhares de requisições por minuto**, igual para todos os níveis. Distinguir pelo erro: o abuse limit devolve um simples `429 Too Many Requests`; o limite de pull devolve mensagem longa com link.
- **Boas práticas da doc:** ver o uso em hub.docker.com/usage, cache local por espelho (mirror) ou no CI, puxar só quando há versão nova, remover repositórios e imagens obsoletas, e em organizações impor o sign-in (enforce sign-in) para monitorar e dar limites maiores.

## 11. Espelho do Hub (pull-through cache)

Para vários daemons Docker no mesmo ambiente: rode o **Registry** oficial como cache de pull-through.

```yaml
# /etc/docker/registry/config.yml
proxy:
  remoteurl: https://registry-1.docker.io
  username: [username]     # opcional, para imagens privadas
  password: [password]
```

```json
// /etc/docker/daemon.json  (ou dockerd --registry-mirror)
{ "registry-mirrors": ["https://<meu-mirror>"] }
```

Avisos da doc: com usuário e senha, os recursos privados dele ficam disponíveis no seu mirror, **proteja-o com autenticação**; para o scheduler limpar entradas antigas, `delete` precisa estar habilitado; use o driver `filesystem`; só o Hub central pode ser espelhado (**não é possível espelhar outro registry privado**) e o mirror continua sujeito ao fair use. Com Registry Access Management bloqueando o Docker Hub, o pull via mirror pode falhar com "Access to docker.io has been restricted by your administrators"; a doc sugere puxar manualmente do mirror e re-taguear.

## 12. Conteúdo confiável

- **Docker Official Images:** repositórios curados; a doc recomenda usá-los. O `latest` costuma incluir ferramentas de desenvolvimento e build; variantes `slim` (Node.js, Python, Ruby) servem de base do estágio final de um multi-stage; variantes `alpine` costumam ser ainda menores, mas usam **musl libc** em vez de glibc.
- **Docker Hardened Images**, **Verified Publisher** (publicadores comerciais verificados) e **Docker-Sponsored Open Source**.
- A busca do Hub filtra por produto (imagens, extensões, kits de sandbox, Helm charts, arquivos Compose, modelos de IA, plugins do Engine), categoria e conteúdo confiável.

## 13. Problemas comuns (página de troubleshooting)

| Sintoma | Causa e saída segundo a doc |
|---|---|
| `You have reached your pull rate limit` (429) | Limite de pull (Personal ou sem autenticação). Autentique, faça upgrade, ou espere o limite baixar |
| `Too Many Requests` (429) | Abuse rate limit. Conserte pipelines quebrados e use retry com back-off |
| `Unexpected status code 500` | Instabilidade temporária; veja a página de status (dockerstatus.com), tente de novo, ou fale com o suporte |

## 14. Automated Builds: descontinuado

A doc marca **Automated Builds como descontinuado, com aposentadoria total em 1º de abril de 2027**, e manda migrar para CI (GitHub Actions ou Bitbucket Pipelines). Exige Pro, Team ou Business. Dados que a doc traz: builds concorrentes (5 no Pro, 15 em Team e Business), fila de no máximo 30 pendentes, imagens de até 10 GB.

Passos do guia de migração: criar um token (PAT com Read & Write, ou OAT com *Read public repositories*, *Image Pull* nos privados de que o build precisa e *Image Push* no repositório de destino); anotar a configuração atual **pela interface web** (única forma de extrair): repositório de origem, autotest, regras de build (ignore as com Autobuild desligado), variáveis de ambiente (segredos vão para o gerenciador do CI); "Repository Links" não são suportados.

## 15. Docker Hub MCP server

Dá a agentes acesso a metadados de imagens e a operações de repositório. Instalação pela doc: no Docker Desktop, **MCP Toolkit > Catalog**, adicione "Docker Hub" a um perfil e informe usuário e PAT. A doc também mostra a configuração manual para o Claude Desktop (`claude_desktop_config.json`).

## O que a doc não diz / não coberto

- Preços de planos e valores de armazenamento: ficam fora das páginas lidas.
- Detalhes de Verified Publisher e Docker-Sponsored Open Source (requisitos de adesão) e das páginas de insights e analytics: só foram vistos de relance.
- Configuração dos autotests e dos hooks de build (`hooks/pre_build` etc.): existem nas páginas de Automated Builds, que estão em fim de vida, e não foram detalhadas.
- A **Docker Hub CLI** (hub-tool) aparece só como "experimental"; não há uso descrito aqui.
- Nada foi executado em um Docker Hub real; é a transcrição conferida da doc.
