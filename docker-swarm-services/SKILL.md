---
name: docker-swarm-services
description: Criar, atualizar, escalar, fazer rolling update e rollback de serviços Docker Swarm conforme a documentação oficial - docker service create/update/scale/rm, replicated vs global, constraints e placement preferences, reservas de CPU e memória, volumes e bind mounts, imagens de registry privado (--with-registry-auth), digests de imagem e estados de task. Use quando o usuário quiser rodar um container como serviço no swarm.
---

# Docker Swarm: serviços

Fontes (conferido no texto): https://docs.docker.com/engine/swarm/services/ , `swarm/how-swarm-mode-works/services/`, `swarm/how-swarm-mode-works/swarm-task-states/`, `swarm/swarm-tutorial/` (`deploy-service`, `scale-service`, `rolling-update`, `drain-node`), `reference/cli/docker/service/create/`, `service/update/`, `service/scale/`. Rode tudo em um **manager**.

## Ciclo básico

```bash
docker service create --name my_web --replicas 3 nginx
docker service ls
docker service ps my_web                 # tasks, nós, estado
docker service inspect --pretty my_web
docker service scale my_web=5            # só serviços replicados
docker service update --publish-add 80 my_web
docker service rm my_web
```

- `docker service update` altera quase tudo; a doc diz que o Docker **para os containers e os reinicia** com a nova configuração.
- `docker service scale` não funciona em serviço `global`. Escalar para `0` mantém o serviço mas para as réplicas. Para só impedir que um serviço rode, a doc sugere escalar para 0 em vez de deixá-lo `pending`.
- Serviço pode ficar `pending` se a imagem não está disponível, se nenhum nó atende aos requisitos (ex.: reserva de memória grande demais, constraints impossíveis) ou se todos os nós estão pausados/drenados.

## Replicado ou global

`--mode replicated` (padrão, com `--replicas N`) ou `--mode global` (uma task por nó elegível, inclusive nós que entrarem depois). A doc cita monitoramento e antivírus como bons candidatos a global. `--replicas-max-per-node` limita tasks por nó.

## Versão da imagem

- Ao criar o serviço, a **tag é resolvida para um digest** naquele momento; workers usam esse digest "para sempre" até um `service update`. Sem tag, vale `latest`.
- A doc **não recomenda** tags que mudam com frequência (`latest`, `nightly`) para evitar réplicas com versões diferentes; prefira tags de release ou digest explícito (`ubuntu:16.04@sha256:...`).
- Atualizar a imagem: `docker service update --image redis:7.4.1 redis` (o manager consulta o registry pelo digest atual da tag).
- Se o manager não consegue resolver o tag, cada worker resolve sozinho e nós diferentes podem usar versões diferentes (log: `unable to pin image <IMAGE-NAME> to digest`).

## Registry privado

```bash
docker login registry.example.com
docker service create --with-registry-auth --name my_service registry.example.com/acme/my_image:latest
```

`--with-registry-auth` repassa o login aos nós. Como o swarm tem vários Engines, a doc exige um registry para distribuir as imagens (Docker Hub ou próprio).

## Onde as tasks rodam

- **Constraints** (obrigatórias; `==` ou `!=`): `--constraint node.labels.region==east`. Se nenhum nó atende, a task fica `Pending`.
- **Preferências** (melhor esforço): `--placement-pref 'spread=node.labels.datacenter'`; hoje o único algoritmo é `spread`; ignoradas em serviços globais.
- **Reservas**: `--reserve-cpu`, `--reserve-memory`; limites: `--limit-cpu`, `--limit-memory`. A doc avisa que usar mais memória do que o nó tem pode causar OOM e matar container ou o daemon.
- Rótulos de nó: `docker node update --label-add region=east <NÓ>`.

## Rolling update e rollback

Padrão (doc): atualiza **1 task por vez**; se a task chega a `RUNNING`, espera o delay e vai para a próxima; se alguma vai a `FAILED`, o update é **pausado**.

| Flag | Padrão | Função |
|---|---|---|
| `--update-delay` | `0s` | espera entre tasks |
| `--update-parallelism` | `1` | tasks simultâneas (`0` = todas) |
| `--update-failure-action` | `pause` | `pause`, `continue` ou `rollback` |
| `--update-monitor` | `5s` (referência da CLI) | tempo vigiado após cada task. **A página "Deploy services" diz 30 s**: a própria doc é inconsistente; confira com `docker service inspect --pretty` |
| `--update-max-failure-ratio` | `0` | taxa de falha tolerada |
| `--update-order` | `stop-first` | `start-first` ou `stop-first` |
| `--rollback-*` | `pause`, `5s`, `1`, `stop-first` etc. | mesmos conceitos para o rollback automático |

Rollback manual: `docker service update --rollback my_web` (volta à configuração anterior; a doc diz que **não pode ser combinado com outras flags**, exceto, por exemplo, `--update-delay 0s` conforme o exemplo oficial). `docker service update --force` reinicia as tasks mesmo sem mudança, o que redistribui entre nós.

## Dados

Evite gravar dados importantes na camada gravável do container. `--mount type=volume,src=<VOL>,dst=<PATH>` (padrão, driver `local`; o volume é criado sob demanda no nó onde a task cair; volumes sobrevivem a tasks e serviços) ou `--mount type=bind,src=<HOST>,dst=<PATH>[,readonly]`. A doc alerta sobre bind mount: o caminho precisa existir em **todo nó**, o scheduler pode reagendar a task a qualquer momento e não é portável.

## Outras opções úteis (referência)

Variáveis e usuário: `--env`, `--workdir`, `--user`. Healthcheck: `--health-cmd` etc. Reinício: `--restart-condition` (padrão `any`), `--restart-delay` (5s), `--restart-max-attempts`. `--stop-grace-period` (10s). `--endpoint-mode` (`vip` ou `dnsrr`). Templates Go em `--hostname`, `--mount` e `--env` (`{{.Node.ID}}`, `{{.Service.Name}}`, `{{.Task.Slot}}` etc.). Modos de job: `replicated-job` e `global-job`.

## Estados de task

`NEW`, `PENDING`, `ASSIGNED`, `ACCEPTED`, `READY`, `PREPARING`, `STARTING`, `RUNNING`, `COMPLETE`, `FAILED`, `SHUTDOWN`, `REJECTED`, `ORPHANED`, `REMOVE`. O estado nunca volta para trás; quando uma task falha, o orquestrador cria **outra** para substituí-la. `docker service ps <svc>` mostra `CURRENT STATE` e `ERROR`.

## O que a doc não diz

- Quantas réplicas ou que reservas de CPU/memória usar: depende da sua aplicação.
- Estratégias de deploy além de rolling update (blue/green, canary): não aparecem nas páginas lidas.
- Persistência de volume entre nós: a doc só diz que volumes `local` são por host; para outros drivers, ver `docker-volumes-storage`.
