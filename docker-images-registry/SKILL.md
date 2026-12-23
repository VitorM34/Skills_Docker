---
name: docker-images-registry
description: Imagens e registry no Docker conforme a documentação oficial - formato de referência de imagem (host, namespace, repositório, tag), pull, tag, push, login e logout, listar e inspecionar imagens, history, remover (rmi, image prune), save e load, digests e fixar versão, e o armazenamento de credenciais. Use quando o usuário perguntar como baixar, nomear, enviar, listar, remover ou exportar imagens, ou usar Docker Hub e registry privado.
---

# Docker: imagens e registry

Tudo abaixo foi conferido no texto das páginas. O que a doc não diz está marcado como "a doc não diz".

Fontes (https://docs.docker.com/reference/cli/docker/):
`image/tag/`, `image/pull/`, `image/push/`, `login/`, `logout`, `image/ls/`, `image/history/`, `image/inspect/`, `image/rm/`, `image/prune/`, `image/save/`, `image/load/`, `search/`

## Como a referência de imagem é composta

Da doc do `docker tag`:

```text
[HOST[:PORT]/]NAMESPACE/REPOSITORY[:TAG]
```

| Parte | Padrão quando omitida |
|---|---|
| `HOST` | Docker Hub (`docker.io`) |
| `PORT` | opcional (ex.: `:5000`) |
| `NAMESPACE` | `library` (reservado às Docker Official Images) |
| `REPOSITORY` | obrigatório |
| `TAG` | `latest` |

Exemplos da doc: `alpine` equivale a `docker.io/library/alpine:latest`; `example.com:5000/team/my-app:2.0` tem host `example.com`, porta `5000`, namespace `team`, repositório `my-app`, tag `2.0`. A definição canônica do formato está em https://pkg.go.dev/github.com/distribution/reference.

## Baixar: `docker pull`

`docker pull NAME[:TAG|@DIGEST]` (alias de `docker image pull`).

- Sem tag, usa `:latest`.
- Imagens têm camadas e podem reutilizá-las: ao puxar `debian:bookworm` com a camada já presente, só os metadados são baixados.
- O Docker usa um armazenamento endereçável por conteúdo. O ID da imagem é um SHA256 da configuração e das camadas; duas tags da mesma imagem têm o mesmo ID e as camadas são armazenadas uma vez.
- Por padrão o daemon baixa **3 camadas** por vez. Em conexão lenta, a doc sugere reduzir com a opção do daemon `--max-concurrent-downloads`.
- Atrás de proxy HTTP, o daemon precisa ser configurado (ver a referência do `dockerd`).

| Flag | Descrição |
|---|---|
| `-a`, `--all-tags` | Baixa todas as tags do repositório |
| `--platform` | Define a plataforma se o servidor for multiplataforma (API 1.32+) |
| `-q`, `--quiet` | Suprime a saída detalhada |

### Fixar uma versão por digest

A doc: tags permitem atualizar a imagem com um novo `pull`; para **não** receber versões novas, puxe por digest, o que permite "pin" a imagem a essa versão e garante que ela é sempre a mesma. O digest é impresso depois do pull (e também no push). O digest substitui a tag: `docker pull ubuntu@sha256:<digest>`.

## Nomear: `docker tag`

`docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]` cria uma tag que se refere à imagem de origem. A origem pode ser ID, nome ou nome com tag:

```bash
docker tag 0e5574283393 fedora/httpd:version1.0
docker tag httpd fedora/httpd:version1.0
docker tag httpd:test fedora/httpd:version1.0.test
```

Se a tag de origem não for dada, o alias é criado a partir de `httpd:latest`. Para enviar a um registry privado, a tag precisa incluir o host (e a porta) do registry:

```bash
docker image tag rhel-httpd:latest registry-host:5000/myadmin/rhel-httpd:latest
```

## Enviar: `docker push`

`docker push NAME[:TAG]` envia a imagem para o Docker Hub ou para um registry próprio. Credenciais são gerenciadas por `docker login`.

- Por padrão o daemon envia **5 camadas** por vez; em conexão lenta, a doc sugere `--max-concurrent-uploads` no daemon.
- Matar o processo (ex.: Ctrl+C) encerra o push.
- As barras de progresso mostram o tamanho **não comprimido**; o que é enviado é comprimido.
- `-a`/`--all-tags` envia todas as tags locais da imagem; `--platform` (API 1.46+) envia um manifest de uma plataforma como imagem de plataforma única; nesse caso o índice da imagem não é enviado, e os outros manifests, incluindo attestations, não são preservados. `-q` suprime a saída.

```bash
docker image tag myimage registry-host:5000/myname/myimage:v1.0
docker image push registry-host:5000/myname/myimage:v1.0
```

## Autenticar: `docker login` e `docker logout`

`docker login [OPTIONS] [SERVER]` autentica em qualquer registry público ou privado para o qual você tenha credenciais. A autenticação pode ser exigida para pull e push.

- Métodos: usuário e token de acesso (PAT) ou senha. No Docker Hub, `docker login` usa por padrão um fluxo de código de dispositivo (device code), a menos que `--username` seja dado.
- **Senha por STDIN** (a doc: evita que a senha apareça no histórico do shell):

```bash
cat ~/my_password.txt | docker login --username foo --password-stdin
```

- **Onde ficam as credenciais:** no armazenamento de credenciais configurado. Com Docker Desktop, vão para o keychain do sistema operacional. Sem credential store configurado, o Docker guarda em `$HOME/.docker/config.json` (Linux) ou `%USERPROFILE%/.docker/config.json` (Windows) **codificadas em base64, o que a doc chama de menos seguro** do que usar um credential store.
- Credential stores suportados (via helpers do `docker-credential-helpers`): D-Bus Secret Service, macOS keychain, Windows Credential Manager e `pass`. Configura-se com `"credsStore": "osxkeychain"` (sufixo do programa `docker-credential-<sufixo>`) em `config.json`.
- `docker logout [SERVER]` desconecta; sem servidor, o padrão é definido pelo daemon.

### Limites de pull do Docker Hub

Para atribuição de pulls, abuse limit, espelho e demais recursos do Hub, veja a skill `docker-hub`.

Da página https://docs.docker.com/docker-hub/usage/ (sujeito a uso justo; confira, pois os valores podem mudar):

| Tipo de usuário | Pulls por 6 horas |
|---|---|
| Pro, Team, Business (autenticado) | ilimitado |
| Personal (autenticado) | 200 |
| Não autenticado | 100 por IPv4 ou sub-rede IPv6 /64 |

Há também um limite contra abuso, por IP, para todas as contas (resposta `429 Too Many Requests`). Detalhes: https://docs.docker.com/docker-hub/usage/pulls/

## Listar e inspecionar

`docker images` (alias de `docker image ls`, `docker image list`):

- Por padrão mostra as imagens de nível superior, com repositório, tags e tamanho. Camadas intermediárias e imagens **dangling** (sem tag) ficam ocultas; `-a`/`--all` as mostra.
- `SIZE` é o espaço cumulativo da imagem e de todas as imagens pai (e é o espaço do tar gerado por `docker save`). Uma imagem com várias tags aparece várias vezes, mas ocupa o `SIZE` só uma vez.
- Flags: `-a`, `--digests`, `-f`/`--filter`, `--format`, `--no-trunc`, `-q`/`--quiet` (só os IDs).

`docker image inspect IMAGE` mostra informação detalhada; `-f`/`--format` (`json` ou template Go) e `--platform` (API 1.49+) para uma plataforma de imagem multiplataforma.

`docker history IMAGE` mostra como a imagem foi construída (camadas, comando `CREATED BY`, `SIZE`); flags `--no-trunc`, `-q`, `--format`, `-H`/`--human` (padrão `true`), `--platform`.

`docker search TERM` busca imagens no Docker Hub; `--limit`, `--filter`, `--format`, `--no-trunc`.

## Remover

| Comando | O que a doc diz |
|---|---|
| `docker rmi IMAGE` (`docker image rm`) | Remove e "un-tag" imagens do host. Com várias tags, passar a tag remove só a tag; se for a única tag, remove a imagem e a tag. **Não remove do registry.** Não remove imagem de container em execução sem `-f`. Aceita ID curto ou longo, tag ou digest. Referências por digest são removidas automaticamente ao remover por tag |
| `docker image prune` | Remove todas as imagens **dangling**. Com `-a`, remove também todas as imagens não referenciadas por nenhum container. Pede confirmação (`-f` desliga). `--filter` (ex.: `until=<timestamp>`) |

`docker rmi --no-prune` não apaga os pais sem tag. Para a limpeza geral (containers, redes, build cache), ver o aviso na skill `docker` e `docker-cleanup-prune`.

## Exportar e importar: `docker save` e `docker load`

```bash
docker save -o myimage.tar myimage:latest          # ou: docker save myimage > myimage.tar
docker save myimage:latest | gzip > myimage_latest.tar.gz
docker load --input myimage.tar                    # ou: docker load < busybox.tar.gz
```

- `docker save` gera um repositório em tar na saída padrão (ou em `-o`), com todas as camadas pai e **todas as tags e versões**, ou só o `repo:tag` informado. Dá para escolher tags específicas: `docker save -o ubuntu.tar ubuntu:lucid ubuntu:saucy`.
- `docker load` carrega imagem ou repositório de um tar (mesmo comprimido com gzip, bzip2, xz ou zstd), a partir de um arquivo (`-i`) ou STDIN, **restaurando imagens e tags**.
- `--platform` (API 1.48+) em ambos escolhe variantes de plataforma. Por padrão, `save` salva todas as variantes presentes no armazenamento do daemon e `load` carrega todas as do arquivo.
