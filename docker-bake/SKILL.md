---
name: docker-bake
description: Docker Bake (docker buildx bake) conforme a documentação oficial - arquivo docker-bake.hcl/JSON, targets e groups, build de vários targets em paralelo, herança (inherits), variáveis e validação, overrides (--set, --var, arquivos, ambiente), matrix, contexts adicionais, build a partir de Compose, definição remota, --print/--list/--check, -j e entitlements, bake no GitHub Actions. Use ao padronizar ou multiplicar builds em vez de longos comandos docker build.
---

# Docker: Bake (`docker buildx bake`)

Fontes (conferido no texto): https://docs.docker.com/build/bake/ e as páginas `introduction`, `targets`, `inheritance`, `variables`, `overrides`, `matrices`, `contexts`, `compose-file`, `remote-definition`, `expressions`, `funcs`, `reference`; https://docs.docker.com/reference/cli/docker/buildx/bake/ ; https://docs.docker.com/build/ci/github-actions/bake-workflow/ .

## 1. O que é

Bake é um recurso do Buildx (basta ter o Buildx instalado): descreve o build em um **arquivo declarativo** em vez de uma linha longa de flags, e roda **vários builds ao mesmo tempo** com uma invocação. O arquivo pode ser **HCL** (mais expressivo, usado na maior parte dos exemplos) ou **JSON**, e o Bake também lê um **Compose file**, traduzindo cada serviço em um target.

Equivalência da doc:

```bash
docker build -f Dockerfile -t myapp:latest --build-arg foo=bar --no-cache --platform linux/amd64,linux/arm64 .
```

```hcl
# docker-bake.hcl
target "myapp" {
  context    = "."
  dockerfile = "Dockerfile"
  tags       = ["myapp:latest"]
  args       = { foo = "bar" }
  no-cache   = true
  platforms  = ["linux/amd64", "linux/arm64"]
}
```

```bash
docker buildx bake myapp
```

## 2. Targets e groups

```hcl
group "default" {
  targets = ["frontend", "backend"]
}
target "frontend" {
  context    = "./frontend"
  dockerfile = "frontend.Dockerfile"
  args       = { NODE_VERSION = "22" }
  tags       = ["myapp/frontend:latest"]
}
target "backend" {
  context    = "./backend"
  dockerfile = "backend.Dockerfile"
  tags       = ["myapp/backend:latest"]
}
```

- `docker buildx bake` sem argumento constrói o target (ou group) chamado **`default`**; `docker buildx bake frontend backend` constrói vários.
- Cada target roda em paralelo. Se existir um `group` e um `target` com o mesmo nome, **o group tem precedência**.
- Com `context` definido, o caminho de `dockerfile` é resolvido **relativo ao context**.
- Padrões estilo shell para escolher targets: `*`, `?`, `[abc]`. **Sempre entre aspas** (`docker buildx bake "foo-*"`), senão o shell expande contra arquivos do diretório.
- Atributos de target são, na maior parte, os equivalentes das flags de `docker build`. A referência lista: `args`, `annotations`, `attest`, `cache-from`, `cache-to`, `call`, `context`, `contexts`, `description`, `dockerfile`, `dockerfile-inline`, `entitlements`, `extra-hosts`, `inherits`, `labels`, `matrix`, `name`, `network`, `no-cache`, `no-cache-filter`, `output`, `platforms`, `policy`, `pull`, `resources`, `secret`, `shm-size`, `ssh`, `tags`, `target`, `ulimits`.

### Testes e lint sem gerar imagem

```hcl
group "validate" { targets = ["test", "lint"] }
target "test" { target = "test"  output = ["type=cacheonly"] }
target "lint" { target = "lint"  output = ["type=cacheonly"] }
```

`docker buildx bake validate` roda os dois em paralelo; se um falhar, o comando falha. `cacheonly` mantém o cache sem exportar imagem. Cada target mapeia para um estágio do Dockerfile (`FROM base AS test`, `FROM base AS lint`).

### Exportar artefatos (binários)

```hcl
target "bin" {
  target    = "export"          # estágio FROM scratch AS export
  platforms = ["local"]
  output    = ["type=local,dest=build/bin"]
}
target "bin-cross" {
  inherits  = ["bin"]
  platforms = ["linux/amd64", "linux/arm64"]
}
```

`bin` grava `build/bin/app`; `bin-cross` grava `build/bin/linux_amd64/app` e `build/bin/linux_arm64/app`. A doc usa `FROM --platform=$BUILDPLATFORM` com `TARGETOS`/`TARGETARCH` para compilar sem emulação (ver `docker-buildx-multiplatform`).

## 3. Herança

```hcl
target "_common" {
  args = { GO_VERSION = "1.26", BUILDKIT_CONTEXT_KEEP_GIT_DIR = 1 }
}
target "app-release" {
  inherits  = ["app-dev"]
  tags      = ["docker.io/username/myapp:latest"]   # sobrescreve
  platforms = ["linux/amd64", "linux/arm64"]        # acrescenta
}
target "lint" {
  inherits   = ["_common"]
  dockerfile = "./dockerfiles/lint.Dockerfile"
  output     = [{ type = "cacheonly" }]
}
```

`inherits` é uma **lista**: dá para herdar de vários targets. O alvo herdeiro pode sobrescrever qualquer atributo. O prefixo `_` em `_common` é a convenção da doc para um target só de atributos compartilhados.

## 4. Variáveis

```hcl
variable "TAG" {
  default = "latest"
}
target "webapp" {
  tags = ["docker.io/username/webapp:${TAG}"]
}
```

- Tipos primitivos: `string`, `number`, `bool` (o `type` é uma palavra-chave literal, não uma string).
- Sobrescrever: `--var TAG=dev` (a última repetição vence, tem precedência sobre ambiente e sobre o default) ou **variável de ambiente com o mesmo nome** (`export TAG=$(git rev-parse --short HEAD)`). Só blocos `variable` podem ser sobrescritos por ambiente. Para desligar essa leitura, `BUILDX_BAKE_DISABLE_VARS_ENV_LOOKUP=1` (o `--var` continua valendo).
- Validação, com `condition` e `error_message`; vários blocos `validation` exigem que **todos** sejam verdadeiros; uma condição pode citar outras variáveis:

```hcl
variable "PORT" {
  default = 3000
  validation {
    condition     = PORT >= 1024
    error_message = "The variable 'PORT' must be 1024 or greater."
  }
}
```

- Escapar interpolação: `$${VAR}`. Variáveis de um arquivo podem ser usadas em outro quando vários `-f` são carregados.
- **Variáveis embutidas:** `BAKE_CMD_CONTEXT` (contexto principal ao usar definição remota) e `BAKE_LOCAL_PLATFORM`.
- Expressões e funções HCL (aritmética, ternário, biblioteca padrão como `add` e `replace`) estão em `expressions`, `funcs` e `stdlib`.

## 5. Overrides

**Arquivos.** Sem `-f`, o Bake procura, **nesta ordem**: `compose.yaml`, `compose.yml`, `docker-compose.yml`, `docker-compose.yaml`, `docker-bake.json`, `docker-bake.hcl`, `docker-bake.override.json`, `docker-bake.override.hcl`. Se achar mais de um, **carrega e mescla todos**; atributos repetidos são mesclados ou sobrescritos pelo último. Com `-f a.hcl -f b.hcl` você escolhe explicitamente. A variável `BUILDX_BAKE_FILE` define o arquivo (exclusiva com `-f`; separador `:` ou `;` no Windows, mudável com `BUILDX_BAKE_PATH_SEPARATOR`). Por padrão, contextos locais resolvem a partir do diretório atual; `BUILDX_BAKE_FILE_RELATIVE_PATHS=1` passa a resolvê-los a partir do arquivo que os define (`cwd://` mantém relativo ao diretório atual).

**Linha de comando: `--set` `<alvo>.<chave>=<valor>`**

```bash
docker buildx bake --set app.arg.mybuildarg=bar --set app.platform=linux/arm64 app --print
docker buildx bake --set '*.platform=linux/arm64'        # padrão: aspas obrigatórias
docker buildx bake --set app.secret+=id=gcp,env=GCP_CREDENTIALS app
```

- Chaves de override no **singular** (`arg`, `secret`, `tag`), enquanto os atributos do arquivo ficam no plural (`args`, `tags`). Os plurais antigos seguem como alias.
- `--set` é repetível; em listas, repita ou use `+=` para acrescentar; atribuição vazia (`--set app.tag=`) limpa a lista; a sintaxe `[a,b]` **não** é suportada.
- `--set <alvo>.secret.<id>=env=...|src=...` troca só a origem de um secret já declarado.
- `--set <alvo>.resource.<nome>=<valor>` ajusta limites dos containers dos passos do build: `memory`, `memory-swap`, `cpu-shares`, `cpu-period`, `cpu-quota`, `cpuset-cpus`, `cpuset-mems` (exige um BuildKit com suporte a limite por passo; vale no Linux; **não** controla quantos targets rodam em paralelo).
- `--var` muda uma **variável** onde ela for usada; `--set` muda um **atributo de um target**.

## 6. Matrix

```hcl
target "app" {
  name   = "app-${tgt}-${replace(version, ".", "-")}"
  matrix = {
    tgt     = ["foo", "bar"]
    version = ["1.0", "2.0"]
  }
  target = tgt
  args   = { VERSION = version }
}
```

Gera todas as combinações (aqui 4 targets). Cada target gerado precisa de **nome único** (atributo `name`). Valores do matrix podem ser mapas (acesso por `item.tgt`). Para exportar arquivos de variantes, dê a cada uma um `output` com diretório próprio, para não sobrescrever.

## 7. Contextos adicionais

`contexts = { nome = valor }` equivale a `--build-context` e é usado no `FROM nome` ou `COPY --from=nome`. Valores aceitos: diretório local, imagem de container (`docker-image://alpine:3.13`), URL Git, URL HTTP e **outro target** (`target:base`, que usa o resultado do target `base`).

## 8. A partir de Compose

O Bake traduz cada serviço com `build:` em um target. Limitações da doc: **sem variáveis ou atributos de escopo global**, e **sem `inherits`** (use âncoras YAML, como `&build-dev`). Atributos específicos do Bake entram em `x-bake` (por exemplo `platforms`). Dá para manter o desenvolvimento no Compose e **empilhar configuração de release num `docker-bake.hcl`** ao lado: o Bake carrega e mescla os dois; o HCL substitui a lista de targets do group `default`, mas os demais serviços continuam disponíveis (`docker buildx bake seed`). Confira o resultado com `docker buildx bake --print`.

## 9. Definição remota

```bash
docker buildx bake "https://github.com/docker/cli.git#v20.10.11" --print
```

Se a definição remota não traz `context`, ele passa a ser o próprio repositório Git. Para usar arquivos **locais** com uma definição remota, `context = "cwd://"`.

## 10. Comandos e flags úteis

| Flag | Para quê |
|---|---|
| `--print` | Mostra a configuração resolvida (JSON) sem construir |
| `--list=targets` / `--list=variables` | Lista targets ou variáveis (com `description`); `--list=type=targets,format=json` para JSON |
| `--check` (`--call=check`) | Roda as build checks (ver `docker-build-checks`); `--call` também aceita `outline` e `targets` |
| `-f`, `--file` | Arquivos de definição (HCL, JSON ou Compose) |
| `--set`, `--var` | Overrides (seção 5) |
| `--push`, `--load` | Atalhos para `output=type=registry` / `type=docker` |
| `--sbom`, `--provenance` | Atalhos para atestados |
| `--pull`, `--no-cache`, `--progress`, `--metadata-file`, `--builder` | Como em `docker buildx build` |
| `-j`, `--jobs` | Execução dos targets, abaixo |
| `--allow` | Entitlements, abaixo |

**`--jobs`:** o padrão é `fail-fast` (para tudo e cancela os que rodam quando um target falha). `defer-error` deixa os independentes terminarem e devolve o erro no fim; `defer-output` espera todos avaliarem antes de exportar qualquer saída (não é transacional). `parallel=N` (ou só `N`) limita quantos targets rodam juntos; `0` ou omitido = sem limite; controla targets, não o paralelismo interno do BuildKit. Mode e limite vão no mesmo valor: `--jobs=defer-error,parallel=2`.

**`--allow`:** por padrão o Bake e o BuildKit trabalham com permissões restritas. Além de `network.host` e `security.insecure` (iguais ao `buildx build --allow`), o Bake tem entitlements de sistema de arquivos: `fs=<caminho|*>` (leitura e escrita fora do diretório de trabalho), `fs.read` e `fs.write`, e `buildx.local.delete` (permite que saídas locais com `mode=delete` apaguem arquivos antigos). Exemplo: um target com `context = "../src"` pede `--allow fs.read=../src`.

## 11. GitHub Actions

O workflow reutilizável `docker/github-builder/.github/workflows/bake.yml@v1` constrói a partir de uma definição Bake (inputs como `target`, `output`, `push`, `meta-images`, `meta-tags`, e `set`/`vars` para overrides). **Um target por chamada do workflow:** grupos e multi-target não são suportados, porque a proveniência SLSA, o digest e o manifest são por target. Detalhes em `docker-ci-cd`.

## O que a doc não diz / não coberto aqui

- A **biblioteca padrão de funções** (`stdlib`) e **todos os campos** de cada atributo ficam na referência (`build/bake/reference/`); só os principais foram resumidos.
- Política de build (`policy`, `--policy`) e `entitlements` por target: aparecem como atributos, mas não foram detalhados.
- Desempenho do Bake em comparação com `docker build`: a doc não traz números.
- Nada foi executado; é a transcrição conferida da documentação.
