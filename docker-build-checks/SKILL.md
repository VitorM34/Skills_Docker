---
name: docker-build-checks
description: Build checks do Docker conforme a documentação oficial - linting do Dockerfile e das opções de build antes de construir (docker build --check, docker buildx bake --check), lista das 21 regras (JSONArgsRecommended, UndefinedVar, SecretsUsedInArgOrEnv, CopyIgnoredFile, FromPlatformFlagConstDisallowed e outras), falhar o build com check=error=true, pular regras com check=skip, checks experimentais e uso no GitHub Actions. Use ao revisar um Dockerfile ou impor boas práticas no CI.
---

# Docker: build checks (lint do Dockerfile)

Fontes (conferido no texto): https://docs.docker.com/build/checks/ e https://docs.docker.com/reference/build-checks/ (índice e páginas `undefined-var`, `secrets-used-in-arg-or-env`, `copy-ignored-file`, `invalid-definition-description`, `legacy-key-value-format`, `from-platform-flag-const-disallowed`); https://docs.docker.com/reference/cli/docker/buildx/bake/ .

## 1. O que são

Recurso introduzido no **Dockerfile 1.8**: valida a configuração do build **antes** de executá-lo, como um lint avançado do Dockerfile e das opções (ou um "dry-run"). Serve para validar antes de construir, manter o Dockerfile alinhado às boas práticas e achar antipadrões.

Versões que suportam: **Buildx 0.15.0 ou superior**, **docker/build-push-action 6.6.0 ou superior** e **docker/bake-action 5.6.0 ou superior**.

## 2. Como rodar

- **Em todo build:** `docker build .` já roda as checks e mostra as violações no fim como **avisos** (exit code 0).
- **Só checar, sem construir:**

```bash
docker build --check .
docker buildx bake --check          # no Bake, equivale a --call=check
```

Com `--check`, qualquer violação faz o comando sair com **código diferente de zero**.

- **Mais detalhe:** `docker --debug build .` mostra o link da regra e o trecho do Dockerfile.
- No GitHub Actions, as violações aparecem como anotações no diff do pull request (ver a página de checks do Actions).

Exemplo de saída da doc:

```text
1 warning found (use --debug to expand):
  - JSONArgsRecommended: JSON arguments recommended for CMD to prevent unintended behavior related to OS signals (line 7)
```

## 3. Falhar o build em violações

Por padrão as violações são avisos. Para que elas **derrubem o build** (antes de executar os passos), use a diretiva no Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1
# check=error=true
FROM alpine
CMD echo "Hello, world!"
```

Resultado da doc: `ERROR: lint violation found for rules: JSONArgsRecommended` e `echo $?` igual a `1`. Também por argumento de build: `--build-arg "BUILDKIT_DOCKERFILE_CHECK=error=true"`.

## 4. Pular regras

```dockerfile
# check=skip=JSONArgsRecommended,StageNameCasing
# check=skip=all
# check=skip=JSONArgsRecommended,StageNameCasing;error=true   # combinar com ';'
```

`skip` recebe uma lista CSV de IDs. O mesmo vale por `--build-arg "BUILDKIT_DOCKERFILE_CHECK=skip=..."`.

## 5. Checks experimentais

Ficam **desligadas por padrão** até serem promovidas. Para ligar todas: `# check=experimental=all` ou `--build-arg "BUILDKIT_DOCKERFILE_CHECK=experimental=all"`; ou só algumas, em CSV (`experimental=<ID>,<ID>`). **`experimental` tem precedência sobre `skip`**: `skip=all;experimental=all` ainda roda as experimentais. Na lista atual, só `InvalidDefinitionDescription` está marcada como experimental.

## 6. Regras (índice oficial)

| Regra | O que verifica |
|---|---|
| `StageNameCasing` | Nomes de estágio em minúsculas |
| `FromAsCasing` | `as` com a mesma caixa de `from` |
| `NoEmptyContinuation` | Linhas de continuação vazias virarão erro numa versão futura |
| `ConsistentInstructionCasing` | Todas as instruções com a mesma caixa (maiúscula ou minúscula) |
| `DuplicateStageName` | Nomes de estágio únicos |
| `ReservedStageName` | Palavras reservadas não servem de nome de estágio |
| `JSONArgsRecommended` | `ENTRYPOINT`/`CMD` em formato JSON, por causa de sinais do SO |
| `MaintainerDeprecated` | `MAINTAINER` está obsoleto; use um label |
| `UndefinedArgInFrom` | `FROM` só pode usar `ARG` declarados |
| `WorkdirRelativePath` | `WORKDIR` relativo sem um absoluto antes pode dar resultado inesperado se a base mudar |
| `UndefinedVar` | Variáveis devem ser definidas antes do uso |
| `MultipleInstructionsDisallowed` | Mais de uma instrução do mesmo tipo no mesmo estágio |
| `LegacyKeyValueFormat` | Use `ENV key=value`, não o formato legado com espaço |
| `RedundantTargetPlatform` | `--platform=$TARGETPLATFORM` no `FROM` é redundante |
| `SecretsUsedInArgOrEnv` | Dado sensível em `ARG` ou `ENV` |
| `InvalidDefaultArgInFrom` | Valor padrão de `ARG` global resulta em nome de imagem vazio ou inválido |
| `FromPlatformFlagConstDisallowed` | `FROM --platform` não deve usar valor constante |
| `CopyIgnoredFile` | `COPY`/`ADD` de arquivo excluído pelo `.dockerignore` |
| `InvalidDefinitionDescription` *(experimental)* | Comentário de estágio ou argumento no formato `# <nome> <descrição>` |
| `ExposeProtoCasing` | Protocolo do `EXPOSE` em minúsculas |
| `ExposeInvalidFormat` | Não usar IP nem mapeamento host-porta em `EXPOSE` (vai virar erro) |

### Regras com detalhe lido na doc

- **`UndefinedVar`:** pega erros de digitação (`ENV PATH=$PAHT:/app/bin` acusa `$PAHT` e sugere `$PATH`). **Não** avalia variáveis indefinidas em `RUN`, `CMD` e `ENTRYPOINT` na **forma shell**, porque nesses casos quem resolve é o shell.
- **`SecretsUsedInArgOrEnv`:** segredos em `ENV`/`ARG` persistem na imagem final. Use secret mounts: `RUN --mount=type=secret,id=aws_key_id,env=AWS_ACCESS_KEY_ID ...` (ver `docker-secrets-management`).
- **`CopyIgnoredFile`:** arquivo que casa com o `.dockerignore` não está no contexto, e copiá-lo causa erro de build.
- **`FromPlatformFlagConstDisallowed`:** `FROM --platform=linux/amd64` fixa uma plataforma e impede build multi-plataforma. A doc recomenda omitir a flag e usar `--platform` na linha de comando, ou usar `$BUILDPLATFORM`; o nome do estágio deve indicar a plataforma se for específico (ver `docker-buildx-multiplatform`).
- **`InvalidDefinitionDescription`:** ligada às descrições de `--call=outline` e `--call=targets`, que vêm de comentários imediatamente antes de `FROM` ou `ARG`.

Cada regra tem uma página própria com exemplos "bad" e "good" em `https://docs.docker.com/reference/build-checks/<nome-em-kebab-case>/` (por exemplo `json-args-recommended`).

## O que a doc não diz / não coberto aqui

- Exemplos "bad/good" das regras que não estão no bloco de detalhe acima: veja a página de cada regra.
- Como o lint se comporta com `docker/bake-action` além do que a página de checks diz (versão mínima 5.6.0).
- Nada foi executado; é a transcrição conferida da documentação.
