---
name: docker-latency-tuning
description: Desempenho e latência no Docker, limitado ao que a documentação oficial afirma - rede host sem NAT, escrita em volume em vez da camada do container, tmpfs, drivers de log (local, modo non-blocking), storage driver overlay2, swap e throttling de CPU, live-restore. Use quando o usuário perguntar como reduzir latência ou melhorar desempenho de containers e se quiser saber o que a doc oficial sustenta (e o que não cobre).
---

# Docker: desempenho e latência (somente o que a doc afirma)

**Aviso importante:** a documentação oficial do Docker **não tem um guia de "tuning de latência"** para o Engine (conferido no `sitemap.xml` de docs.docker.com; as páginas de desempenho tratam de Docker Desktop VMM, Build Cloud e Offload, não lidas aqui). Esta skill reúne só as afirmações de desempenho que existem nas páginas oficiais. Nada de números de benchmark, sysctl, MTU ou "dicas" que a doc não traga. Se o usuário pedir um ajuste fora desta lista, diga que a doc não cobre.

Fontes (conferido no texto): https://docs.docker.com/engine/network/drivers/host/ , `network/port-publishing/`, `storage/drivers/`, `storage/volumes/`, `storage/tmpfs/`, `logging/configure/`, `containers/resource_constraints/`, `daemon/live-restore/`.

## Rede

- **Driver `host`**: "pode ser útil para otimizar desempenho" e para tratar grande faixa de portas, porque **não exige NAT** e **nenhum userland-proxy é criado por porta**. Custo: sem isolamento de rede, container sem IP próprio, `-p` ignorado (aviso `Published ports are discarded when using host network mode`). Em Swarm, só uma réplica por nó se usarem a mesma porta.
- Modo `nat` (padrão da bridge) usa NAT e masquerading para cada porta publicada; `routed` não usa NAT (exige roteamento direto). Ver `docker-networking`.
- A doc **não** quantifica latência de bridge versus host.

## Disco e I/O

- A camada gravável do container passa pelo storage driver (union filesystem): "essa abstração extra reduz o desempenho comparada a volumes, que escrevem direto no sistema de arquivos do host".
- Storage drivers são otimizados para espaço; a escrita fica abaixo da velocidade nativa, sobretudo em copy-on-write. **Aplicações com muita escrita (ex.: banco) sofrem overhead**, principalmente se já existirem dados na camada read-only da imagem (`copy_up`). Dica oficial: **use volumes para aplicações write-heavy**.
- Volume: mesma performance de arquivo bruto do host; indicado para I/O de alto desempenho.
- **tmpfs**: para estado não persistente em grande volume, "protege o desempenho" ao evitar escrever no disco; mas conta no limite de memória do container e pode ir para swap.
- Escolha de driver: a doc diz para usar "o driver com melhor desempenho e estabilidade no conjunto de cenários mais comuns"; `overlay2` é o driver clássico padrão nas distros listadas (Ubuntu, Debian, CentOS, Fedora). `vfs` é para testes ou quando não há filesystem copy-on-write: "performance ruim, não recomendado para produção".

## Logs

- Padrão `json-file` **sem rotação** pode esgotar disco. A doc recomenda o driver **`local`**: rotação por padrão e formato mais eficiente ("custom format designed for minimal overhead").
- Entrega de logs `blocking` (padrão) pode **travar a aplicação** por pressão de logging; o modo `non-blocking` usa buffer por container (`max-buffer-size`, padrão `1m`) e **descarta mensagens quando o buffer enche**, o que a doc considera muitas vezes preferível a bloquear a aplicação:

```bash
docker run -it --log-opt mode=non-blocking --log-opt max-buffer-size=4m alpine ping 127.0.0.1
```

## CPU e memória

- Com `--cpu-quota`/`--cpus`, o container fica sujeito a throttling ao atingir o teto (é o que a doc descreve para `--cpu-quota`). A doc **não** relaciona isso a latência nem diz como diagnosticar; só `docker stats` para observar uso.
- Swap é mais lento que memória, e há "penalidade de desempenho para aplicações que fazem swap com frequência" (texto da doc sobre `--memory-swap`).
- `--cpuset-cpus` fixa núcleos; `--cpu-shares` só pesa em disputa.
- Detalhes em `docker-resource-limits`.

## Disponibilidade durante manutenção do daemon

`"live-restore": true` mantém containers rodando se o daemon cair ou for atualizado (reduz downtime), embora rede e entrada do usuário sejam interrompidas (doc "start containers automatically"). Não suportado para containers Windows.

## O que a doc não diz

- Tuning de kernel/sysctl, MTU, tamanho de conntrack, escolha de DNS para latência.
- Comparações numéricas entre drivers de rede ou de storage.
- "Tempo de subida do container": nenhuma página consultada trata disso (por isso não há skill de startup-time).
