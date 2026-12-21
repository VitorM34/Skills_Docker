---
name: docker-resource-limits
description: Limites de recursos no Docker conforme a documentação oficial - memória (--memory, --memory-swap, --memory-reservation, OOM), CPU (--cpus, --cpu-shares, --cpuset-cpus, CFS), --pids-limit, docker update, limites no Compose (deploy.resources), docker stats e métricas. Use quando o usuário quiser limitar memória ou CPU de um container, evitar que um container derrube o host, ou medir consumo.
---

# Docker: limites de recursos

Fontes (conferido no texto): https://docs.docker.com/engine/containers/resource_constraints/ , `engine/containers/runmetrics/`, `reference/cli/docker/container/stats/`, `container/update/`, `reference/compose-file/deploy/`. O que a doc não diz está marcado como "a doc não diz".

## Ponto de partida

**Por padrão um container não tem limite** e usa o que o agendador do kernel permitir. Vários recursos exigem suporte do kernel; `docker info` avisa (ex.: `WARNING: No swap limit support`).

## Memória

Risco: no Linux, se o kernel detecta falta de memória, dispara OOME e começa a matar processos, **qualquer um**, inclusive o Docker. O Docker ajusta a prioridade de OOM do **daemon**, mas **não a dos containers**, então é mais provável que um container seja morto antes do daemon. A doc manda **não** contornar isso com `--oom-score-adj` extremo ou `--oom-kill-disable`.

Mitigações da doc: testar a necessidade de memória antes de produção; rodar só em hosts com recursos adequados; limitar a memória do container; cuidado com swap (mais lento que memória, mas amortece falta); considerar serviços Swarm com constraints e labels de nó.

| Opção | O que faz |
|---|---|
| `-m`, `--memory` | limite rígido; mínimo `6m` |
| `--memory-swap` | memória **+** swap; só tem sentido junto de `--memory` |
| `--memory-swappiness` | 0–100; 0 desliga swap de páginas anônimas; padrão herdado do host |
| `--memory-reservation` | limite **soft**, ativado em contenção/pouca memória; deve ser menor que `--memory`; não garante que o container não ultrapasse |
| `--oom-kill-disable` | só use com `-m` definido; sem `-m` o host pode ficar sem memória e o kernel matar processos do host |

Sufixos: `b`, `k`, `m`, `g`.

`--memory-swap` (resumo da doc): positivo → total memória+swap (ex.: `--memory=300m --memory-swap=1g` = 300m + 700m de swap); `0` = ignorado; **igual a `--memory` = sem swap**; não definido (com `--memory`) = pode usar o dobro se o host tiver swap (300m → 600m no total); `-1` = swap ilimitado até o do host. Dentro do container, `free` mostra o swap do **host**: não confie nele.

## CPU

- `--cpus=<n>`: quantos CPUs no máximo (`--cpus="1.5"` num host de 2 CPUs = até 1,5). Equivale a `--cpu-period=100000 --cpu-quota=150000`. Para a maioria, `--cpus` é mais conveniente que period/quota.
- `--cpu-period` (padrão 100000 µs) e `--cpu-quota`: teto do agendador CFS (depois disso o container sofre throttling).
- `--cpuset-cpus`: quais núcleos usar (`0-3`, `1,3`; o primeiro é 0).
- `--cpu-shares`: peso relativo (padrão 1024); **limite soft**, só vale quando há disputa de CPU; não reserva nem garante CPU.
- Agendador de tempo real (`--cpu-rt-runtime`, `--ulimit rtprio`, `--cap-add=sys_nice`, daemon com `--cpu-rt-runtime`): a doc avisa que valores errados podem deixar o host instável; a maioria não precisa mexer.

GPU NVIDIA: ver a página "GPU access" da doc (não lida para esta skill).

## Alterar sem recriar: `docker update`

Atualiza configuração de containers existentes: `--cpus`, `--cpu-shares`, `--cpuset-cpus`, `--cpu-quota`, `--cpu-period`, `-m/--memory`, `--memory-reservation`, `--memory-swap`, `--pids-limit` (API 1.40+; `-1` ilimitado), `--blkio-weight`, `--restart`. Aceita vários containers. Exemplo: `docker update --cpu-shares 512 <container>`. **Não** suportado em containers Windows.

## Compose

```yaml
services:
  frontend:
    image: example/webapp
    deploy:
      resources:
        limits:
          cpus: '0.50'
          memory: 50M
          pids: 1
        reservations:
          cpus: '0.25'
          memory: 20M
```

`limits`: a plataforma deve impedir de alocar mais; `reservations`: a plataforma deve garantir pelo menos isso. (`deploy` é parte opcional da especificação.) O exemplo da doc usa `pids: 1` só para ilustrar.

## Medir

- `docker stats [CONTAINER...]` mostra CPU %, uso/limite de memória, rede, I/O de bloco e PIDS; `--no-stream` pega só uma leitura; `-a` inclui parados (que não retornam dados). No Linux o CLI reporta memória **subtraindo o cache**; a API devolve total e cache. PIDS alto com poucos processos pode indicar muitas threads.
- Para mais detalhe: endpoint `/containers/(id)/stats` da API e cgroups em `/sys/fs/cgroup` (v2 se existir `cgroup.controllers`).
- tmpfs conta no limite de memória (ver `docker-volumes-storage`).

## O que a doc não diz

- Valores recomendados de memória/CPU para uma aplicação específica ("faça testes", diz a doc).
- Que código 137 significa OOM (ver `docker-troubleshooting`).
- Como dimensionar limites por tamanho de host.
