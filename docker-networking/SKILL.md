---
name: docker-networking
description: Rede no Docker conforme a documentação oficial - bridge padrão vs redes definidas pelo usuário, DNS por nome, drivers (bridge, host, overlay, ipvlan, macvlan, none), publicação de portas (-p, 127.0.0.1), conectar a várias redes, redes internas, rede no Compose, pools de endereços, e firewall (iptables, ufw, DOCKER-USER). Use quando containers não se enxergam, quando a porta está exposta demais ou quando o usuário perguntar qual driver de rede usar.
---

# Docker: rede

Fontes (conferido no texto): https://docs.docker.com/engine/network/ , `network/drivers/` (`bridge`, `host`, `none`, `overlay`), `network/port-publishing/`, `network/packet-filtering-firewalls/`, `network/firewall-iptables/`, `compose/how-tos/networking/`, `reference/compose-file/workload-spec/` (ports). O que a doc não diz está marcado.

## Básico

- Containers têm rede ligada por padrão e fazem conexões de saída. Sem `--network`, entram na **bridge padrão** (`bridge`, interface `docker0`) e saem para a internet por *masquerading*.
- Na bridge padrão, containers se alcançam por **IP**, **não por nome** (só com `--link`, considerado legado).
- Em **redes definidas pelo usuário** (`docker network create`), containers se resolvem por **nome ou alias** (DNS embutido em `127.0.0.11`, encaminha consultas externas aos DNS do host). A doc afirma: "User-defined bridge networks are superior to the default bridge".

```bash
docker network create -d bridge my-net
docker run --network=my-net -it busybox
```

Vantagens listadas das redes do usuário: DNS automático, melhor isolamento (só quem está na rede conversa; containers sem `--network` na bridge padrão se enxergam), conectar/desconectar com o container rodando (`docker network connect`), bridge configurável por rede. Na rede do usuário os containers expõem todas as portas entre si.

## Drivers

| Driver | Uso (doc) |
|---|---|
| `bridge` | padrão; containers no mesmo host |
| `host` | sem isolamento de rede; usa a rede do host |
| `overlay` | liga vários daemons (Swarm); exige Swarm até para containers standalone |
| `ipvlan` | controle total de IPv4/IPv6 e VLAN |
| `macvlan` | dá endereço MAC ao container (apps legados que esperam rede física) |
| `none` | isolamento total; só loopback (sem IPv6 loopback); indisponível para serviços Swarm |

### host

O container compartilha a pilha de rede do host e **não recebe IP próprio**; `-p`/`-P` são **ignorados com aviso** ("Published ports are discarded when using host network mode"). Úteis: desempenho (sem NAT, sem userland-proxy por porta) e muitas portas. Suportado no Engine Linux e no Docker Desktop 4.34+ (habilitar em Settings). Em Swarm, só uma réplica por nó se usar a mesma porta.

### overlay

Portas que precisam estar abertas entre os hosts: `2377/tcp` (controle do Swarm), `4789/udp` (tráfego overlay), `7946/tcp` e `7946/udp` (comunicação entre nós).

## Publicar portas

- O daemon **bloqueia** portas não publicadas. Em redes bridge, todas as portas são acessíveis do host e de containers da mesma rede, mas não de fora do host.
- `-p 8080:80` mapeia a porta 8080 de **qualquer endereço** do host para a 80 do container.
- **Publicar é inseguro por padrão**: fica acessível ao mundo exterior. Para só o host: `-p 127.0.0.1:8080:80` (e `-p '[::1]:8080:80'`). Em versões anteriores à 28.0.0, hosts no mesmo segmento L2 podiam alcançar portas publicadas em localhost.
- Opção `com.docker.network.bridge.host_binding_ipv4` muda o endereço padrão de publicação. Para restringir a IPv4 use `-p 0.0.0.0:8080:80`.
- Modos de gateway (`com.docker.network.bridge.gateway_mode_ipv4/ipv6`): `nat` (padrão), `nat-unprotected`, `routed`, `isolated`. Roteamento direto exige `allow-direct-routing` ou `trusted_host_interfaces`.

## Várias redes, hostname e IP

- Um container pode estar em várias redes (várias `--network` ou `docker network connect`). Ex.: bridge com acesso externo + rede `--internal` para backends sem saída.
- `--ip`/`--ip6` por rede, `--hostname` (padrão: ID do container), `--alias` no `connect`.
- Gateway padrão escolhido pelo Docker; defina `gw-priority` (padrão `0`; maior vence) para forçar.
- Modo `--network container:<nome>` compartilha a pilha de outro container; **não** suporta `--add-host`, `--hostname`, `--dns*`, `--mac-address`, `--publish`, `--publish-all`, `--expose`.
- Sub-redes: sem `--subnet`, vêm dos `default-address-pools` do daemon (padrão começa em `172.17.0.0/16`...; dá para dividir, ex.: `{"base":"172.17.0.0/16","size":24}` = 256 redes). `--subnet` sem endereço (ex.: `::/56`) exige Docker 29.0.0+.

## Rede no Compose

- Por padrão, o Compose cria **uma rede** `<projeto>_default` e todos os serviços entram nela; cada um é alcançável pelo **nome do serviço** (ex.: `postgres://db:5432`). IPs mudam a cada recriação: **sempre use nomes**.
- Porta `HOST:CONTAINER`: o host usa a de host (ex.: 8001); serviço a serviço usa a **porta do container** (5432).
- Ao recriar um serviço, o container novo entra com **outro IP e mesmo nome**; conexões abertas com o antigo se fecham e cabe ao cliente reconectar.
- Redes próprias: `networks:` no topo e por serviço; serviços sem rede em comum não se enxergam (ex.: `proxy` só em `frontend`, `db` só em `backend`, `app` em ambas).
- `internal: true` cria rede **sem gateway externo**; mas serviço também ligado a outra rede não interna continua com saída por ela.
- `network_mode`: `host`, `none`, `service:{nome}`, `container:{nome}`. `ports` não pode ser usado com `network_mode: host`.
- Rede pré-existente: `networks: {rede1: {name: my-pre-existing-network, external: true}}`. Para ligar projetos Compose diferentes, crie uma rede (`docker network create inter-project`) e referencie como `external`.

## Firewall

- No Linux, o Docker cria regras de firewall (iptables por padrão; nftables suportado, `firewall-backend`). **Não modifique** as regras criadas pelo Docker. Não há regras para `ipvlan`, `macvlan` ou `host`.
- Docker liga `net.ipv4.ip_forward` e define a política de encaminhamento como DROP; `"ip-forward-no-drop": true` desativa isso.
- **ufw**: "Docker e ufw são incompatíveis": o tráfego de portas publicadas é desviado na tabela `nat` antes de passar pelos chains que o ufw usa, "ignorando sua configuração de firewall".
- Para filtrar tráfego para containers use o chain `DOCKER-USER`, ex. `iptables -I DOCKER-USER -i ext_if ! -s 192.0.2.0/24 -j DROP` (a doc tem exemplos e ressalvas na página `firewall-iptables`).
- Desligar `iptables`/`ip6tables` no daemon quebra a rede dos containers para a maioria dos usuários: sem masquerading eles não saem para a internet e todas as portas ficam acessíveis na rede local.

## O que a doc não diz (nestas páginas)

- Proxy reverso e TLS (nginx, Traefik, Let's Encrypt): a documentação do Docker consultada não cobre; esta skill não inventa receita.
- Detalhes de desempenho/latência de cada driver além de "host evita NAT".
- Configuração detalhada de ipvlan e macvlan (páginas não lidas para esta skill).
