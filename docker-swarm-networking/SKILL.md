---
name: docker-swarm-networking
description: Rede de serviços no Docker Swarm conforme a documentação oficial - redes overlay, rede ingress e routing mesh, docker_gwbridge, publicar portas (published/target, mode=host), descoberta de serviço (VIP, DNSRR, tasks.<serviço>), criptografia de dados, DSR, balanceador externo e portas do firewall. Use quando o usuário quiser expor um serviço do swarm ou conectar serviços entre si.
---

# Docker Swarm: rede

Fontes (conferido no texto): https://docs.docker.com/engine/swarm/networking/ , `swarm/ingress/`, `swarm/services/`, `swarm/swarm-tutorial/`. Para redes fora do swarm, ver `docker-networking`.

## Conceitos (doc)

- **Overlay**: rede que liga os daemons do swarm; um serviço pode estar em uma ou mais. Escopo `swarm`.
- **`ingress`**: overlay especial criada ao iniciar/entrar no swarm; faz o balanceamento (o `IPVS` escolhe uma task e roteia pela `ingress`). Serviço sem rede definida usa a `ingress`.
- **`docker_gwbridge`**: bridge que liga as overlays à rede física de cada daemon; também criada automaticamente.
- Tráfego de **controle/gerência é sempre criptografado**; o de **dados da aplicação não é por padrão**.

## Portas entre os nós

`7946` TCP/UDP (descoberta) e `4789` UDP (dados da overlay, incluindo ingress). Além disso `2377` TCP para managers (ver `docker-swarm-setup`). Abra também a **porta publicada** entre os nós e qualquer balanceador externo.

## Overlay de usuário

```bash
docker network create --driver overlay my-network
docker network create --driver overlay --subnet 10.0.9.0/24 --gateway 10.0.9.99 my-network
docker service create --name my-web --replicas 3 --network my-network nginx
docker service update --network-add my-network my-web      # ou --network-rm
```

- Serviços na **mesma overlay** se comunicam sem publicar portas (a doc cita WordPress + MySQL: só a porta HTTP do WordPress é publicada).
- A doc recomenda criar overlays com blocos **`/24`** (256 IPs) por limitações do swarm; se precisar de mais IPs, **não aumente o bloco**: use `--endpoint-mode dnsrr` com balanceador externo ou várias overlays menores.
- Pool padrão e máscara só se definem no `swarm init` (`--default-addr-pool`, `--default-addr-pool-mask-length`).

## Publicar portas e routing mesh

```bash
docker service create --name my-web --replicas 2 --publish published=8080,target=80 nginx
docker service update --publish-add published=8080,target=80 my-web
```

Com a **routing mesh** (padrão, `mode=ingress`), a porta publicada atende em **todos os nós**, mesmo sem task local; a requisição é roteada a uma task ativa. Sintaxe longa é a recomendada; `-p 8080:80` é a antiga. Sem `published`, o swarm usa uma porta alta (a doc cita faixa 30000-32767). TCP é o padrão; para UDP use `protocol=udp` ou `-p 53:53/udp`.

**Contornar a routing mesh:** `--publish published=53,target=53,protocol=udp,mode=host`. Aí cada nó só responde pela task local. A doc avisa: se você fixar `published` e usar `mode=host`, só cabe **uma task por nó** (use `--mode global`, constraints, ou deixe `published` sem valor para porta aleatória).

## Descoberta de serviço

- Padrão **VIP**: o nome do serviço resolve para um IP virtual (balanceamento L3/L4 via DNS embutido).
- **DNSRR** (`--endpoint-mode dnsrr`): sem VIP; a consulta devolve os IPs das tasks. Útil com seu próprio balanceador (a doc cita HAProxy).
- `--endpoint-mode dnsrr` **não pode** ser combinado com `--publish mode=ingress`; é preciso rodar seu próprio balanceador na frente.
- `tasks.<nome-do-serviço>` devolve o IP de **cada task** (uma por réplica em execução).

## Separar tráfego de controle e de dados

`--data-path-addr` no `swarm init`/`join` envia o tráfego entre containers por outra interface (padrão: a de `--advertise-addr`); o tráfego de gerência continua em `--advertise-addr`. Exemplo da doc: `docker swarm init --advertise-addr 10.0.0.1 --data-path-addr 192.168.0.1`.

## Criptografia e DSR

- `docker network create --driver overlay --opt encrypted my-net` ativa IPSec na camada vxlan. A doc diz que há **penalidade de desempenho não desprezível**: teste antes de produção. Para a `ingress`, é preciso recriá-la com essa opção; por padrão todo tráfego ingress é sem criptografia.
- `--opt dsr` (direct server return): só para tráfego entre serviços em nós Linux; a routing mesh **não** usa DSR.

## Customizar a `ingress`

Útil se o subnet conflita ou para mudar MTU. Exige remover e recriar (`docker network rm ingress`, depois `docker network create --driver overlay --ingress --subnet=... --gateway=... --opt com.docker.network.driver.mtu=1200 my-ingress`). A doc manda fazer **antes de criar serviços**, remover os serviços que publicam portas e garantir que todos os nós tenham a mesma versão do Engine. Enquanto não existe `ingress`, serviços que publicam portas ficam sem balanceamento.

## Balanceador externo

A doc mostra HAProxy apontando para a porta publicada em todos os nós do swarm (podem estar em rede privada acessível ao proxy), ou sem routing mesh. Detalhes de config: ver a página `swarm/ingress`.

## O que a doc não diz

- TLS/HTTPS na borda, proxy reverso ou Let's Encrypt específicos do Swarm: não há guia nas páginas lidas (a doc do Docker não cobre proxy reverso/TLS).
- Latência ou throughput esperados da routing mesh ou da overlay.
