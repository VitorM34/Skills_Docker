---
name: docker-secrets-management
description: Tratar senhas, tokens e chaves com Docker conforme a documentação oficial - build secrets (--secret, RUN --mount=type=secret, SSH mounts) em vez de ARG/ENV, secrets do Swarm em runtime, imagens que leem *_FILE, secrets no GitHub Actions. Use quando o usuário precisar passar credenciais para um build ou um container sem vazá-las na imagem.
---

# Docker: segredos

Fontes (conferido no texto): https://docs.docker.com/build/building/secrets/ , `build/ci/github-actions/secrets/`, `engine/swarm/secrets/`, `build/building/best-practices/`. Para o uso de secrets em serviços Swarm em detalhe, ver `docker-swarm-secrets-configs`.

## Regra de ouro (doc)

"Build arguments e variáveis de ambiente são inapropriados para passar segredos ao build, porque **persistem na imagem final**." Em vez disso, use **secret mounts** ou **SSH mounts**.

## Segredos de build

1. Passe o segredo ao build:

```bash
docker build --secret id=aws,src=$HOME/.aws/credentials .
docker build --secret id=kube,env=KUBECONFIG .       # a partir de variável de ambiente
docker build --secret id=API_TOKEN .                  # variável API_TOKEN -> /run/secrets/API_TOKEN
```

2. Consuma-o no Dockerfile (só existe durante aquela instrução `RUN`):

```dockerfile
RUN --mount=type=secret,id=aws \
    AWS_SHARED_CREDENTIALS_FILE=/run/secrets/aws \
    aws s3 cp ...

RUN --mount=type=secret,id=aws,target=/root/.aws/credentials aws s3 cp ...
RUN --mount=type=secret,id=aws-key-id,env=AWS_ACCESS_KEY_ID aws s3 cp ...
```

Padrão: arquivo em `/run/secrets/<id>`; `target` muda o caminho e `env` expõe como variável. A origem pode ser arquivo ou variável (`type=file`/`type=env`). Em Bake: campo `secret = ["id=aws,src=${HOME}/.aws/credentials"]`.

**SSH mounts** (ex.: clonar repositório Git privado): `docker buildx build --ssh default .` e use a montagem SSH no Dockerfile. Para contextos Git remotos privados existem segredos "pré-voo" de autenticação.

**GitHub Actions**: a doc mostra `RUN --mount=type=secret,id=github_token,env=GITHUB_TOKEN ...` e passar o valor ao build pela entrada de secrets do workflow (formato diferente conforme use o *Docker GitHub Builder* ou a action `build-push-action`; consulte a página de CI antes de copiar o YAML).

## Segredos de runtime

- **Swarm**: `docker secret create` + `docker service create --secret`; montado em memória em `/run/secrets/<nome>`; **só serviços**, não containers avulsos (ver skill do Swarm).
- Imagens devem aceitar variantes `*_FILE` (ex.: `WORDPRESS_DB_PASSWORD_FILE=/run/secrets/db_password`), pois a doc diz que secrets **não** viram variáveis de ambiente, de propósito, porque variáveis podem vazar entre containers.
- Compose: o campo `secrets:` com `file:` ou `external: true` aparece nos exemplos de Swarm da doc; o formato fora do Swarm está em `docker-compose`.

## Outras práticas ligadas (doc)

- Não coloque credenciais no Dockerfile ou no código-fonte.
- A doc de Swarm justifica não usar variáveis de ambiente para segredos porque elas "podem vazar sem querer entre containers" (exemplo citado: `--link`); a página lida não analisa `docker run -e` em si, então prefira arquivo montado sem afirmar mais que isso.
- Chaves do daemon TLS: `0400` e tratadas como senha de root (ver `docker-security-hardening`).
- Atestado de provenance `mode=max` **expõe valores de build args**; nunca passe segredos como build arg.

## O que a doc não diz

- Guia de integração com cofres externos (Vault, gerenciadores de nuvem) ou rotação automática (a CLI do Swarm só cita `--driver` para secret drivers).
- Secrets para containers fora do Swarm e fora do Compose: não há mecanismo equivalente nas páginas lidas.
- Como remover um segredo que já vazou em camada de imagem: a doc só diz para não usar ARG/ENV; revogue a credencial.
