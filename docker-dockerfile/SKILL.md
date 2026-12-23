---
name: docker-dockerfile
description: Como escrever e revisar um Dockerfile conforme a documentação oficial do Docker - instruções (FROM, RUN, CMD, ENTRYPOINT, COPY, ADD, ENV, ARG, WORKDIR, USER, EXPOSE, VOLUME, HEALTHCHECK, STOPSIGNAL, ONBUILD, LABEL), forma exec vs shell, interação CMD x ENTRYPOINT, e as boas práticas oficiais (apt-get, pipefail, pin de imagem base, USER não-root). Use quando o usuário pedir para criar, revisar, corrigir ou entender um Dockerfile.
---

# Docker: Dockerfile e boas práticas

Tudo abaixo foi conferido no texto das páginas oficiais. O que a doc não diz está marcado como "a doc não diz".

Fontes: https://docs.docker.com/reference/dockerfile/ e https://docs.docker.com/build/building/best-practices/

## Regras de formato

- O Dockerfile deve começar com `FROM`; só `ARG`, comentários e parser directives podem vir antes.
- Primeira linha recomendada: `# syntax=docker/dockerfile:1`.
- **Forma exec** (`["executável","param"]`): array JSON com **aspas duplas**; não faz substituição de variável de shell. **Forma shell**: roda sob `/bin/sh -c`.

## Instruções

| Instrução | O que a doc diz |
|---|---|
| `FROM` | `FROM [--platform=...] <imagem>[:tag\|@digest] [AS nome]`. Tag/digest omitidos = `latest`; erro se a tag não existir. |
| `RUN` | Executa no build. O cache de `RUN` **não é invalidado automaticamente** entre builds (use `--no-cache`; `ADD`/`COPY` podem invalidá-lo). Aceita heredoc (`RUN <<EOF`) e `--mount` (bind, cache, tmpfs, secret, ssh). |
| `CMD` | Só o **último** vale. Define padrão; é substituído pelos argumentos do `docker run`. |
| `ENTRYPOINT` | Prefira a forma exec. Na forma shell, ignora `CMD`/argumentos do run, roda sob `/bin/sh -c`, não é PID 1 e não recebe sinais. Só o último vale. |
| `EXPOSE` | **Só documenta** a porta; não publica. Protocolo padrão: TCP. |
| `ENV` | Persiste na imagem e no container; visível com `docker inspect`; sobrescrevível com `docker run --env`. |
| `ARG` | Variável de build (`--build-arg`); **não** vai para o container final. Vale a partir da linha em que é declarada. `ENV` com o mesmo nome sobrescreve `ARG`. |
| `WORKDIR` | Cria o diretório se não existir; caminho relativo é relativo ao `WORKDIR` anterior; padrão é `/`. |
| `USER` | Define usuário (e grupo) para o resto do estágio, para `RUN` e para `ENTRYPOINT`/`CMD` em runtime. |
| `VOLUME` | Cria ponto de montagem; **não** dá para montar diretório do host pelo Dockerfile. No BuildKit, mudanças feitas depois da declaração são mantidas (no builder legado são descartadas). |
| `HEALTHCHECK` | Opções e padrões: `--interval=30s`, `--timeout=30s`, `--start-period=0s`, `--start-interval=5s` (Engine 25.0+), `--retries=3`. Saída 0 = saudável, 1 = não saudável, 2 = reservado. Só o último `HEALTHCHECK` vale. `HEALTHCHECK NONE` desativa o herdado. |
| `STOPSIGNAL` | Sinal enviado por `docker stop`; padrão `SIGTERM`. Não afeta Ctrl+C. |
| `LABEL` | Metadados chave=valor. |
| `ONBUILD` | Gatilho executado quando a imagem é usada como base em outro `FROM`; fica em `OnBuild` no manifesto. |

### CMD x ENTRYPOINT (tabela oficial)

| | sem ENTRYPOINT | ENTRYPOINT exec | ENTRYPOINT shell |
|---|---|---|---|
| sem CMD | erro | `exec_entry p1_entry` | `/bin/sh -c exec_entry p1_entry` |
| CMD exec | `exec_cmd p1_cmd` | `exec_entry p1_entry exec_cmd p1_cmd` | `/bin/sh -c exec_entry p1_entry` |
| CMD shell | `/bin/sh -c exec_cmd p1_cmd` | `exec_entry p1_entry /bin/sh -c exec_cmd p1_cmd` | `/bin/sh -c exec_entry p1_entry` |

Se `CMD` vem da imagem base, definir `ENTRYPOINT` **zera o `CMD`**. Padrão citado nas boas práticas: `ENTRYPOINT ["s3cmd"]` + `CMD ["--help"]`.

## COPY e ADD

- `COPY` copia do contexto, de um estágio, de um contexto nomeado ou de uma imagem (`--from`). Vários arquivos de origem exigem destino terminando em `/`.
- `ADD` também aceita URL e repositório Git. Arquivo baixado por URL fica com permissão 600; tar remoto **não** é extraído por padrão (use `--unpack`). `ADD` não suporta autenticação na URL (use `RUN curl`/`wget`).
- Boas práticas: `COPY` na maioria dos casos; `ADD` é melhor para baixar artefato remoto (cache mais preciso, `--checksum`, sintaxe de Git URL). Para usar um arquivo do contexto só durante um `RUN`, prefira bind mount:

```dockerfile
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install --requirement /tmp/requirements.txt
```

## Boas práticas oficiais

- **Multi-stage** para separar build de runtime (ver `docker-multistage-builds`).
- **Imagem base**: use imagens oficiais/Verified Publisher; imagem mínima reduz tamanho e vulnerabilidades.
- **Fixar versão**: tags são mutáveis. Para integridade da cadeia de suprimentos, fixe por digest (`FROM alpine:3.21@sha256:...`). Contrapartida (doc): trabalho manual e você abre mão de correções automáticas de segurança; a doc cita Dependabot (`package-ecosystem: "docker"`) e `docker scout recommendations` para manter atualizado.
- **Rebuild frequente**: `docker build --pull` busca base nova; `--no-cache` refaz todas as camadas mas **não** baixa base nova; podem ser combinados.
- **`.dockerignore`** para excluir o que não importa ao build.
- **Efêmero**: o container deve poder ser parado, destruído e recriado com mínima configuração.
- **Não instale pacotes desnecessários.**
- **Um assunto por container** (regra prática, não absoluta, segundo a doc).
- **Ordene argumentos multilinha** alfabeticamente.
- **apt-get**: sempre `apt-get update && apt-get install -y --no-install-recommends ...` no **mesmo** `RUN`; `update` sozinho em um `RUN` causa problema de cache (pacotes desatualizados). Limpar `/var/lib/apt/lists` reduz a imagem; imagens oficiais Debian/Ubuntu já rodam `apt-get clean`.
- **Pipes**: o shell só avalia o código de saída do último comando do pipe. Use `RUN set -o pipefail && wget -O - https://some.site | wc -l > /number`; se o shell não suportar (ex.: `dash`), use a forma exec com `/bin/bash -c`.
- **ENV não se "desfaz"**: `ENV` cria camada; um `unset` posterior não remove o valor daquela camada. Para valor só de build, use `RUN export X=... && ... && unset X` na mesma camada.
- **USER**: se o serviço roda sem privilégio, use `USER` não-root; crie usuário/grupo antes (`RUN groupadd -r postgres && useradd --no-log-init -r -g postgres postgres`); considere UID/GID explícitos; evite `sudo` (a doc cita `gosu`); evite alternar `USER` de um lado para o outro.
- **WORKDIR**: use caminhos absolutos e `WORKDIR` em vez de `RUN cd ... && ...`.
- **CMD**: use a forma exec, ex.: `CMD ["apache2","-DFOREGROUND"]`.
- **VOLUME**: use para áreas de dados, configuração e partes mutáveis da imagem.
- **Segredos**: `ARG`/`ENV` não servem (aparecem em `docker history`/na imagem). Use `RUN --mount=type=secret`.

## Veja também

- Lint do Dockerfile antes de construir: skill `docker-build-checks` (`docker build --check`).
- Vários builds descritos em arquivo: skill `docker-bake`.

## O que a doc não diz

- Receitas de Dockerfile por linguagem (Python, Java etc.): não há um conjunto oficial acessível. Para Node.js há um tutorial em https://docs.docker.com/learn/content/write-your-first-dockerfile/ (não usado como fonte aqui).
- A doc recomenda a imagem Alpine como base (pequena, menos de 6 MB) na seção `FROM` das boas práticas, mas não afirma que ela sirva para todo caso.
