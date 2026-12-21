---
name: docker-cleanup-prune
description: Ver e limpar o espaço em disco do Docker conforme a documentação oficial - docker system df, container/image/volume/network/builder prune, system prune e suas flags (-a, --volumes, --filter until/label), docker buildx prune e du, coleta de lixo (GC) do cache de build e limites de espaço. Use quando o disco do host está cheio, quando o usuário perguntar o que cada prune remove, ou antes de rodar qualquer comando de limpeza.
---

# Docker: limpeza e uso de disco

Fontes (conferido no texto): https://docs.docker.com/engine/manage-resources/pruning/ , `reference/cli/docker/system/df/`, `system/prune/`, `container/prune/`, `image/prune/`, `volume/prune/`, `network/prune/`, `buildx/prune/`, `buildx/du/`, `builder/prune/`, `image/rm/`, `build/cache/garbage-collection/`. O que a doc não diz está marcado.

**Antes de rodar qualquer `prune`: apague só o que o usuário confirmou.** Todos pedem confirmação `[y/N]`; `-f/--force` desliga o pedido. Mostre o que será removido (`docker system df -v`, `docker ps -a`, `docker volume ls`) e avise sobre volumes antes.

## Ver o uso

```bash
docker system df          # resumo: imagens, containers, volumes locais, com SIZE e RECLAIMABLE
docker system df -v       # detalhado (SHARED SIZE, UNIQUE SIZE, LINKS de volumes)
docker buildx du          # uso do cache de build do builder selecionado
```

Na saída de `-v`: `SIZE` = `SHARED SIZE` + `UNIQUE SIZE`. Rede não aparece porque não consome disco. O Docker é "conservador": imagens, containers, volumes, redes e cache de build geralmente **não** são removidos a menos que você peça, o que pode consumir muito disco. (Exceção parcial: o cache de build tem coleta de lixo automática, descrita abaixo.)

## O que cada comando remove (doc)

| Comando | Remove por padrão | Para ir além |
|---|---|---|
| `docker container prune` | todos os containers **parados** (a camada gravável deles ocupa disco) | `--filter until=24h` |
| `docker image prune` | imagens **dangling** (sem tag e sem container) | `-a`: todas as imagens que nenhum container usa; `--filter until=24h` |
| `docker volume prune` | volumes **anônimos** não usados | `-a/--all` (API 1.42+): também nomeados não usados; `--filter "label!=keep"` |
| `docker network prune` | redes não usadas por containers (nunca `bridge`, `host`, `none`) | `--filter until=...`; redes custam `iptables`, bridges e rotas, não disco |
| `docker builder prune` / `docker buildx prune` | cache de build (do builder selecionado; cada builder tem o seu) | `-a/--all`; `--filter`; limites de espaço (abaixo) |
| `docker system prune` | containers parados + redes sem uso + imagens dangling + **cache de build sem uso (inclui cache mounts)** | `-a`: imagens não usadas; `--volumes`: volumes **anônimos**; `--filter` |

Pontos que costumam enganar, todos da doc:
- `system prune` **sempre** inclui cache de build; para só o cache use `docker builder prune`.
- `system prune --volumes` remove só volumes **anônimos**; volumes nomeados sem uso ficam, a menos que `docker volume prune --all`.
- Volumes nunca são removidos automaticamente "porque isso poderia destruir dados"; por padrão `system prune` não os toca "para evitar apagar dados importantes mesmo que nenhum container os use".
- `docker rmi` (`image rm`): remove tags; se a imagem tem várias tags, remover por uma tag só remove aquela tag; não remove de registry; não remove imagem de container em execução sem `-f`; `--no-prune` não apaga pais sem tag.
- Filtros: `until=<timestamp|duração>` (relativo ao relógio do daemon; Go duration como `24h`, `1h30m`) e `label` / `label!=`. Vários filtros de **chaves diferentes** = AND; da **mesma chave** = OR. `volume prune` só aceita `label`; `network prune` aceita `until` e `label`.

## Exemplos oficiais

```bash
docker image prune -a --filter "until=24h"
docker container prune --filter "until=24h"
docker volume prune --filter "label!=keep"
docker system prune --filter "until=24h"
docker system prune -a --volumes     # remove tudo que está sem uso (confirme antes!)
```

## Cache de build e GC

- `docker buildx prune` aceita filtros finos: `until`, `id`, `parents`, `description` (`~=` regex), `inuse`, `mutable`/`immutable`, `shared`/`private`, `type` (`internal`, `frontend`, `source.local`, `source.git.checkout`, `exec.cachemount`, `regular`); vários `--filter` = AND. Ex.: `docker buildx prune --filter "type!=exec.cachemount"` preserva os cache mounts.
- Limites de espaço: `--max-used-space` (apaga os menos usados até caber), `--min-free-space` (espaço livre alvo), `--reserved-space` (espaço sempre reservado ao cache). Já `docker builder prune` tem `--keep-storage`.
- **GC automático**: o BuildKit limpa o cache periodicamente por políticas ordenadas (tamanho excedido ou idade). Para a maioria dos usuários o padrão basta. Políticas padrão (aprox.): cache regenerável (contextos locais, Git remoto, cache mounts) sem uso há mais de 48 h; cache sem uso há mais de 60 dias; cache não compartilhado acima do limite; qualquer cache acima do limite.
- Driver `docker` padrão: configure em `daemon.json`:

```json
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  }
}
```

`defaultKeepStorage` é o limite do cache (valor padrão do Docker Desktop: 20GB, segundo a doc). Aumente se o GC estiver agressivo; diminua para poupar espaço. Outros drivers: `buildkitd.toml` com `reservedSpace` (padrão: 10% do disco ou 10GB, o menor), `maxUsedSpace` (60% ou 100GB, o menor) e `minFreeSpace` (20GB). No `daemon.json` o filtro usa `=`, no `buildkitd.toml` usa `==`.

## Logs também ocupam disco

O driver padrão `json-file` **não rotaciona** e pode esgotar o disco; a doc recomenda o driver `local` (rotação por padrão). Ver `docker-latency-tuning` e `docker-troubleshooting`.

## O que a doc não diz

- Uma "rotina de limpeza" recomendada (frequência, cron). Não invente agendamento.
- Quanto espaço cada tipo de objeto costuma ocupar num servidor real.
- Como recuperar volumes removidos: não há desfazer; trate `volume prune --all` e `system prune --volumes` como destrutivos.
