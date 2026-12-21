---
name: docker-dev-environments
description: Ambiente de desenvolvimento com Docker conforme a documentação oficial - Compose Watch (sync, rebuild, sync+restart, sync+exec), diferença para bind mounts e Synchronized file shares no Docker Desktop. Use quando o usuário quiser hot reload dentro de containers ou reclamar de lentidão de arquivos montados no macOS/Windows.
---

# Docker: desenvolvimento local

Fontes (conferido no texto): https://docs.docker.com/compose/how-tos/file-watch/ , `reference/compose-file/develop/`, `desktop/features/synchronized-file-sharing/`, `retired/`.

## Compose Watch

Atualiza os serviços conforme você edita o código. Vale para serviços com `build:` (não acompanha serviços só com `image:`).

```yaml
services:
  web:
    build: .
    command: npm start
    develop:
      watch:
        - action: sync
          path: ./web
          target: /src/web
          initial_sync: true
          ignore:
            - node_modules/
        - action: rebuild
          path: package.json
```

```bash
docker compose up --watch      # ou: docker compose watch (sem misturar logs)
```

| `action` | Efeito | Quando (doc) |
|---|---|---|
| `sync` | copia os arquivos para o container | frameworks com hot reload |
| `rebuild` | reconstrói a imagem e substitui o container (como `up --build`) | linguagens compiladas, `package.json` |
| `sync+restart` | copia e reinicia o serviço | mudança de config (ex.: `nginx.conf`) |
| `sync+exec` | copia e executa um comando no container (`exec.command`) | conforme a referência `develop` |

Regras: caminhos relativos ao projeto; diretórios recursivos; **sem glob**; vale `.dockerignore`; `.git` e temporários de IDE ignorados; `ignore` é relativo ao `path`. Há também `include` para limitar o que é observado.

Requisitos: a imagem precisa de `stat`, `mkdir` e `rmdir`, e o `USER` do container precisa conseguir escrever no destino (use `COPY --chown=app:app`). Não sincronize `node_modules/` (I/O alto e binários nativos não portáveis).

**Watch x bind mount:** o watch não substitui o bind mount, é um complemento que permite ignorar arquivos com mais granularidade.

## Synchronized file shares (Docker Desktop)

Alternativa que melhora o desempenho de bind mounts com um cache sincronizado dentro da VM. A doc indica para repositórios grandes (100 mil arquivos ou mais), quando VirtioFS/gRPC FUSE não escalam. Ativação: **Settings > File sharing > Synchronized file shares > Create share** (requer login). **Exige assinatura Docker Pro, Team ou Business**. Depois, bind mounts para aquela pasta usam o cache. `.syncignore` (sintaxe do `.dockerignore`) exclui itens como `node_modules` e `.git`. Limite: cerca de 2 milhões de arquivos por share; não funciona com containers Windows.

## O que a doc não diz

- **Dev containers (devcontainer.json)**: não há documentação disso nas fontes do Docker consultadas.
- "Dev Environments" do Docker Desktop foi descontinuado e removido (4.42+); a doc sugere Compose ou configuração própria.
- Números de ganho de desempenho no macOS.
