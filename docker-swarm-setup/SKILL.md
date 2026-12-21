---
name: docker-swarm-setup
description: Criar e montar um cluster Docker Swarm conforme a documentação oficial - conceitos (manager, worker, serviço, task), portas necessárias, docker swarm init com --advertise-addr, join de workers e managers com tokens, rotação de tokens, pool de endereços padrão. Use quando o usuário quiser iniciar um swarm, adicionar nós ou entender o que o swarm mode é.
---

# Docker Swarm: criar o cluster

Fontes (conferido no texto): https://docs.docker.com/engine/swarm/ , `swarm/key-concepts/`, `swarm/swarm-tutorial/` (e `create-swarm`, `add-nodes`), `swarm/swarm-mode/`, `swarm/join-nodes/`, `reference/cli/docker/swarm/init/`, `swarm/admin_guide/`. O que a doc não diz está marcado.

## O que é (doc)

- Swarm mode vem embutido no Docker Engine e gerencia um cluster de Docker Engines (um *swarm*). Não é o "Docker Classic Swarm", que a doc diz não ser mais desenvolvido.
- A doc o chama de recurso avançado: use Swarm mode se pretende usá-lo como ambiente de produção; se **não** vai implantar com Swarm, use **Docker Compose**.
- Modelo declarativo: você descreve o estado desejado e o manager reconcilia (se um worker cai, as tasks dele são recriadas em outros nós).
- **Manager** gerencia membros e delega; **worker** executa tasks. Por padrão managers também executam tasks. Um **serviço** é a definição das tasks; uma **task** é um container gerenciado pelo swarm e é a unidade atômica de agendamento: depois de atribuída a um nó, não muda de nó, só roda ali ou falha.
- Só managers administram o swarm; comandos como `docker node ls` só funcionam em managers.

## Antes de começar

O tutorial pede três hosts Linux em rede com Docker instalado (um manager e dois workers); a doc diz que dá para testar com um só nó (comandos multi-nó não funcionam). Use um **IP fixo** para o manager. Portas que precisam estar abertas entre os hosts:

| Porta | Uso (doc) |
|---|---|
| `2377` TCP | comunicação com e entre managers |
| `7946` TCP/UDP | descoberta de nós da rede overlay |
| `4789` UDP (configurável) | tráfego da rede overlay |

Redes overlay com `--opt encrypted` exigem também o protocolo IP 50 (IPSec ESP). A doc avisa que a porta 4789 (VXLAN) não tem autenticação: abra-a **só para rede confiável, nunca em firewall de perímetro**.

## Criar o swarm

```bash
docker swarm init --advertise-addr <IP-DO-MANAGER>
```

A saída traz o comando `docker swarm join --token ...` para workers. `--advertise-addr` é obrigatório quando o host tem vários IPs; sem ele, o Docker usa o único IP do sistema. Efeitos do `init` (doc): vira modo swarm, nó é o líder, escuta na porta `2377`, gera um CA raiz autoassinado e tokens de worker e manager, e cria a rede overlay `ingress`.

```bash
docker info          # Swarm: active, Is Manager: true
docker node ls       # o nó atual aparece com * e Leader
```

## Adicionar nós

```bash
docker swarm join-token worker     # mostra o comando de join de worker (rode no manager)
docker swarm join-token manager    # idem para manager
docker swarm join --token <TOKEN> <IP-DO-MANAGER>:2377    # rode no nó que entra
```

O `join` coloca o nó em modo swarm, pede certificado TLS ao manager, nomeia o nó pelo hostname e o deixa `Active`. O token só é usado no momento do join; rotacioná-lo não afeta nós existentes.

Rotação de token (doc): `docker swarm join-token --rotate worker` (ou `manager`). A doc recomenda rotacionar se o token foi para um repositório, chat ou log, se suspeita de nó comprometido, para garantir que ninguém mais entre, e como boa prática **ao menos a cada 6 meses**. Tokens de manager são especialmente sensíveis.

## Quantos managers

A doc recomenda **três ou cinco** managers para alta disponibilidade, sempre em número ímpar (detalhes de quórum em `docker-swarm-operations`). A referência de `swarm join` diz que um cluster deve ter "3-7 managers no máximo", enquanto o guia de administração diz que não há limite de managers (é um equilíbrio entre desempenho e tolerância a falhas). Workers aumentam a capacidade sem afetar o consenso Raft.

## Pool de endereços padrão

Redes overlay usam por padrão o pool `10.0.0.0/8`. Se isso conflita com sua rede, defina na criação: `docker swarm init --default-addr-pool 10.20.0.0/16 --default-addr-pool-mask-length 26`. A doc diz que o pool **só pode ser definido no `swarm init`** e não muda depois; a máscara padrão é `/24`.

## Outras flags de `swarm init` (referência)

`--autolock` (ver `docker-swarm-operations`), `--listen-addr` (padrão `0.0.0.0:2377`), `--availability drain` (manager dedicado, sem tasks), `--data-path-addr` (tráfego de dados separado do de controle) e `--data-path-port` (porta UDP de dados, 1024 a 49151, padrão 4789; só pode ser definida no `init` e vale para todos os nós), `--cert-expiry` (padrão `2160h0m0s`), `--external-ca` (hoje só `cfssl`), `--task-history-limit` (padrão `5`), `--force-new-cluster` (recuperação).

## O que a doc não diz

- Quantos nós ou que tamanho de máquina usar em produção.
- Provisionamento dos hosts (nuvem, Terraform etc.).
- Limite máximo de nós de um swarm: não consta nas páginas lidas.
