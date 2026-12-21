---
name: docker-monitoring
description: Observar containers e o daemon Docker conforme a documentação oficial - docker stats, docker events, métricas do daemon em formato Prometheus (metrics-addr), métricas de cgroups e docker service ps. Use quando o usuário quiser ver consumo de CPU/memória/rede, eventos (oom, die, health_status) ou coletar métricas do Docker, sabendo o que a doc cobre e o que não cobre.
---

# Docker: monitoramento

Fontes (conferido no texto): https://docs.docker.com/engine/containers/runmetrics/ , `reference/cli/docker/container/stats/`, `reference/cli/docker/system/events/`, `engine/daemon/prometheus/`, `engine/swarm/admin_guide/`. **A doc não traz um guia de monitoramento completo** (dashboards, alertas, stack Grafana/cAdvisor): o que está abaixo é o que ela afirma.

## `docker stats` (tempo real)

```bash
docker stats                       # fluxo ao vivo dos containers em execução
docker stats --no-stream           # só a primeira leitura
docker stats redis1 redis2         # containers específicos
docker stats -a --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

Colunas: CPU %, uso/limite de memória, MEM %, NET I/O, BLOCK I/O e `PIDS`. Detalhes da doc: containers parados não retornam dados; na CLI do Linux, o uso de memória **subtrai o cache** (a API entrega o total e o cache separados); um número alto de `PIDS` com poucos processos em `ps`/`top` pode indicar que algo cria muitas threads. Para mais detalhe, use o endpoint de API `/containers/(id)/stats`.

## `docker events`

```bash
docker events --since 30m --filter container=<id> --filter event=die
```

Eventos em tempo real do servidor. De containers incluem `create`, `start`, `die`, `destroy`, `exec_*`, `health_status` e `oom`, entre outros (lista completa na página). Só os **últimos 256 eventos** são retornados; use filtros (`--filter chave=valor`, repetíveis) e `--since`/`--until`. Eventos locais só são vistos no nó onde ocorrem; eventos de escopo Swarm aparecem em todos os managers.

## Métricas do daemon (Prometheus)

Em `/etc/docker/daemon.json`:

```json
{ "metrics-addr": "127.0.0.1:9323" }
```

Reinicie o Docker; as métricas ficam em formato Prometheus na porta 9323 pela interface de loopback. Usar `0.0.0.0` **expõe a porta à rede**: "considere seu modelo de ameaça". Adicione um job no Prometheus apontando para o endereço do daemon. Avisos da doc: os nomes e as métricas disponíveis estão **em desenvolvimento e podem mudar a qualquer momento**; hoje só dá para monitorar **o próprio Docker**, não sua aplicação, por esse alvo.

## Métricas de baixo nível (cgroups)

A página de runtime metrics mostra como ler CPU, memória, block I/O e rede direto dos cgroups em `/sys/fs/cgroup` (cgroup v1 e v2), localizar o cgroup de um container e coletar métricas no momento em que o container sai. É material avançado; consulte a página antes de afirmar caminhos de arquivo.

## Swarm

`docker node ls`, `docker node inspect <nó> --format "{{ .ManagerStatus.Reachability }}"` e `docker service ps <serviço>` (estados de task) estão em `docker-swarm-operations` e `docker-swarm-services`. A doc de administração cita também o endpoint `/nodes` da API para saúde dos managers.

## Complementos

- Saúde do app: `docker-healthchecks`. Logs: `docker-logging`. Limites e consumo: `docker-resource-limits`.

## O que a doc não diz

- Dashboards, alertas e retenção de métricas de containers (Grafana, Alertmanager, cAdvisor): sem guia. O que existe é o exportador de métricas do Docker Scout (vulnerabilidades e políticas, para Prometheus/Grafana): https://docs.docker.com/scout/explore/metrics-exporter/
- Métricas de aplicação via Docker: a doc diz que o alvo Prometheus do daemon não as cobre.
- Valores de referência de "normal" para CPU/memória: dependem do seu app.
