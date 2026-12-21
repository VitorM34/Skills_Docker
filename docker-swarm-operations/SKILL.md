---
name: docker-swarm-operations
description: Operar e manter um cluster Docker Swarm conforme a documentação oficial - quórum de managers e Raft, drain/pause de nós, promote/demote, remover nós, sair do swarm, labels, backup e restauração, recuperar de perda de quórum (--force-new-cluster), autolock e chave de desbloqueio, rebalancear tasks. Use quando o usuário precisar manter, atualizar ou recuperar um swarm.
---

# Docker Swarm: operação e recuperação

Fontes (conferido no texto): https://docs.docker.com/engine/swarm/admin_guide/ , `swarm/manage-nodes/`, `swarm/raft/`, `swarm/swarm_manager_locking/`, `swarm/swarm-tutorial/drain-node/`, `reference/cli/docker/swarm/leave/`, `node/rm/`. **Comandos de gerência só rodam em managers.** Confirme com o usuário antes de remover nós, sair do swarm ou restaurar backup.

## Quórum e Raft

- Managers usam Raft; é preciso **maioria (quórum)** para aprovar mudanças. Tolera `(N-1)/2` falhas.
- Mais managers = mais tolerância a falhas, **menos performance de escrita** (mais confirmações pela rede). Use número **ímpar**.

| Managers | Maioria | Tolera |
|---|---|---|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |
| 9 | 5 | 4 |

(4 tolera 1, igual a 3; 6 tolera 2, igual a 5.) A doc recomenda distribuir managers em **ao menos 3 zonas de disponibilidade** (3 managers: 1-1-1; 5: 2-2-1).
- Sem quórum: tasks nos workers **continuam rodando**, mas não dá para criar/atualizar/mover tasks nem adicionar/remover nós. Erro típico: `context deadline exceeded`.
- Managers devem ter **IP fixo** no `--advertise-addr` (se todos mudarem de IP após reinício, o swarm trava). Workers podem ter IP dinâmico.
- Por padrão managers também rodam tasks; como Raft é sensível a falta de recursos, a doc sugere **drenar** managers: `docker node update --availability drain <NÓ>`.
- Não é possível rebaixar o último manager; ficar com um só manager é "operação insegura".

## Nós

```bash
docker node ls                                   # STATUS, AVAILABILITY, MANAGER STATUS (Leader/Reachable/Unavailable)
docker node inspect <NÓ> --pretty
docker node update --availability drain <NÓ>     # active | pause | drain
docker node update --label-add region=east <NÓ>
docker node promote <NÓ>      # = docker node update --role manager
docker node demote <NÓ>       # = docker node update --role worker
docker swarm leave                               # no próprio nó
docker node rm <NÓ>                              # no manager, depois que o nó saiu
```

- `drain`: não recebe tasks novas e o scheduler move as existentes. **Não remove containers avulsos** (`docker run`, `compose up`). `pause`: não recebe novas, as atuais continuam.
- Depois de `docker swarm leave`, o nó continua na lista como `down` até você rodar `docker node rm` num manager.
- `docker swarm leave --force` num manager **não reconfigura o swarm para manter quórum**. O caminho seguro é rebaixar o manager a worker e depois sair sem `--force`. Use `--force` só se o swarm não será mais usado.
- `docker node rm` só remove nó **down**; para nó inacessível/comprometido use `--force`, mas **rebaixe antes** se for manager.
- Para re-entrar um manager de forma limpa: `demote` → `node rm` → `swarm join`. **Nunca** copie o diretório `raft` de outro nó.
- Monitore: `docker node inspect <nó> --format "{{ .ManagerStatus.Reachability }}"` (`reachable`) e `{{ .Status.State }}` (`ready`). Manager `unreachable`: reinicie o daemon, reinicie a máquina, ou adicione/promova outro e remova o falho.
- Plugins usados por serviços precisam estar instalados em **cada nó** onde o serviço pode rodar. A doc diz que não há como implantar plugin pela CLI do Docker ou pelo Compose (só pela API, com `PluginSpec`), nem instalar plugin de repositório privado.

## Backup e restauração (doc)

- O estado fica em `/var/lib/docker/swarm/` nos managers (inclui as chaves do Raft; sem elas não há restauração).
- Backup: guarde a chave de unlock (se autolock), **pare o Docker no manager**, copie todo `/var/lib/docker/swarm`, reinicie. Backup "a quente" é possível mas **não recomendado**. Mantenha o quórum durante a janela (a doc sugere 5 managers se você faz backup regularmente).
- Restaurar: pare o Docker no host novo, apague o conteúdo de `/var/lib/docker/swarm`, restaure o backup, inicie o Docker (desbloqueie se necessário) e rode `docker swarm init --force-new-cluster`; verifique com `docker service ls`; se usa autolock, gire a chave; adicione managers/workers; reative o backup.

## Perda de quórum

O melhor é trazer os managers de volta. Senão, em um manager: `docker swarm init --force-new-cluster --advertise-addr <IP>:2377`. Isso remove todos os managers exceto o atual; ele mantém serviços e tasks, e os workers continuam no swarm. Depois promova nós até ter o número desejado.

## Rebalancear

O swarm **não** move tasks sozinho para nós novos/ociosos (decisão de projeto, para não interromper clientes). Para redistribuir: `docker service update --force <serviço>` (reinicia tasks; respeita rolling update).

## Autolock (proteger a chave)

```bash
docker swarm init --autolock                 # ou: docker swarm update --autolock=true
docker swarm unlock                          # após reiniciar o manager, informe a chave
docker swarm unlock-key                      # ver a chave atual (precisa de quórum)
docker swarm unlock-key --rotate             # a doc recomenda girar periodicamente; guarde a chave antiga por alguns minutos
docker swarm update --autolock=false         # desativa; chaves ficam sem criptografia no disco
```

Guarde a chave em um gerenciador de senhas; sem ela não dá para reiniciar o manager. Nó novo que entra **não** precisa ser desbloqueado.

## Tokens e segurança

Rotação: `docker swarm join-token --rotate worker|manager` (ver `docker-swarm-setup`). Nós se autenticam com TLS mútuo (mínimo TLS 1.2) e o certificado tem validade padrão de `2160h` (`--cert-expiry`).

## O que a doc não diz

- Atualizar a versão do Docker nos nós do swarm (procedimento de upgrade): a página `swarm/updates` retorna 404 e não há outra consultada.
- Monitoramento e métricas do swarm além dos comandos acima (ver `docker-monitoring`).
- Comparação Swarm vs. Kubernetes: a doc só diz que, para Kubernetes, existe a integração no Docker Desktop. Por isso `docker-swarm-vs-kubernetes` não foi escrita.
