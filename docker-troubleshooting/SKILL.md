---
name: docker-troubleshooting
description: Diagnóstico de problemas com Docker conforme a documentação oficial - daemon que não responde (Cannot connect to the Docker daemon), códigos de saída 125, 126, 127 e 137, container que sai logo depois de iniciar, container reiniciando em loop, exec em container pausado, falta de memória (OOM), DNS dentro do container, conflito entre daemon.json e flags, Unable to remove filesystem. Use quando o container não sobe, cai, reinicia, some, não resolve nomes ou o Docker dá erro.
---

# Docker: troubleshooting

Tudo abaixo foi conferido no texto das páginas. **Erros que a doc consultada não traz estão listados no fim, como "não coberto".** Para esses, não invente causa: use `docker logs`, `docker inspect` e `docker events`, e a mensagem exata do erro.

Fontes:
- https://docs.docker.com/engine/daemon/troubleshoot/
- https://docs.docker.com/engine/containers/run/ (seção "Exit status")
- https://docs.docker.com/reference/cli/docker/container/run/
- https://docs.docker.com/reference/cli/docker/container/ls/
- https://docs.docker.com/reference/cli/docker/container/exec/
- https://docs.docker.com/reference/cli/docker/system/events/
- https://docs.docker.com/engine/containers/resource_constraints/

## Ordem de investigação

1. `docker ps -a`: o container existe? Qual o `STATUS`? (`Exited (N)`, `Restarting`, `Up ... (Paused)`, `(unhealthy)`)
2. `docker logs <container>`: o que o processo escreveu.
3. `docker inspect <container>`: estado, código de saída, `RestartCount`, `State.Health`, rede.
4. `docker events --since <tempo>`: o que o daemon registrou (`create`, `start`, `die` com `exitCode`, `kill`, `oom`, `restart`...).
5. `docker info`: o daemon está respondendo, qual storage driver, logging driver, versão.

## O daemon não responde

```text
Cannot connect to the Docker daemon. Is 'docker daemon' running on this host?
```

Causas dadas pela doc:
- O daemon não está rodando: **inicie o daemon e repita o comando**.
- O cliente está tentando falar com um daemon em **outro host**, inalcançável. Confira a variável `DOCKER_HOST`.

Para checar se o Docker está rodando, a doc diz que a forma independente de sistema operacional é `docker info`. Também cita `sudo systemctl is-active docker`, `sudo status docker` e `sudo service docker status`, utilitários do Windows, ou procurar o processo `dockerd` com `ps` ou `top`.

### O daemon não inicia: conflito entre `daemon.json` e flags

Se você usa `daemon.json` e também passa opções ao `dockerd` manualmente ou por scripts de inicialização, e elas conflitam, o Docker não inicia. Exemplo de erro da doc:

```text
unable to configure the Docker daemon with file /etc/docker/daemon.json:
the following directives are specified both as a flag and in the configuration
file: hosts: (from flag: [unix:///var/run/docker.sock], from file: [tcp://127.0.0.1:2376])
```

A doc manda ajustar as flags ou o `daemon.json` para remover o conflito. Para esse erro específico do `hosts`, a doc tem uma seção de contorno com systemd ("Configure the daemon host with systemd").

## O `docker run` falha com um código

| Código de `docker run` | Significado na doc |
|---|---|
| `125` | Erro do **próprio daemon**. Exemplo da doc: flag inexistente (`flag provided but not defined: --foo`) |
| `126` | O comando do container **não pode ser invocado** (`Container command '/etc' could not be invoked`) |
| `127` | O comando do container **não foi encontrado** (`Container command 'foo' not found or does not exist`) |
| qualquer outro | É o código de saída do **comando do container** (`docker run busybox /bin/sh -c 'exit 3'` retorna `3`) |

Para ler o código depois: `docker wait <container>` imprime o código de saída; `docker ps -a` mostra `Exited (N)`; `docker events` mostra `die` com `exitCode=N`.

## O container sai logo depois de iniciar

- Em `-d`, o container sai quando o **processo raiz** sai. A doc manda não passar `service x start` a um container detached (o processo retorna e o container para) e usar o processo em primeiro plano, como `nginx -g 'daemon off;'`.
- Veja `docker logs` e o código de saída (acima).
- O status `exited` da doc: o processo dentro do container terminou, ou o container foi parado com `docker stop`.

## `Exited (137)`

A doc do `docker ps` diz que o status `137` significa que um `SIGKILL(9)` matou o processo, e que qualquer um destes eventos resulta em 137:
- o processo `init` do container foi morto manualmente;
- `docker kill` matou o container;
- o daemon reiniciou, o que mata todos os containers em execução.

Para achar: `docker ps -a --filter 'exited=137'`. A doc **não** liga o código 137 à falta de memória; para isso, veja a próxima seção.

## Falta de memória (OOM)

O que a doc diz:
- Se o kernel detecta que não há memória suficiente para funções importantes do sistema, ele lança uma `OOME` (Out Of Memory Exception) e começa a matar processos. **Qualquer processo** pode ser morto, inclusive o Docker.
- O Docker ajusta a prioridade de OOM do daemon para torná-lo menos provável de ser morto, mas **não ajusta a prioridade dos containers**: é mais provável um container individual ser morto do que o daemon.
- A doc de troubleshooting: se os containers tentam usar mais memória do que o sistema tem, um container, ou o daemon, pode ser parado pelo OOM killer do kernel.
- Não tente contornar as salvaguardas com `--oom-score-adj` extremo negativo ou `--oom-kill-disable`. A doc diz para desabilitar o OOM killer só em containers em que você também definiu `-m`/`--memory`.
- Mitigações citadas: testar a memória que a aplicação exige antes de produção; rodar só em hosts com recursos adequados; **limitar a memória do container**; cuidado com swap (mais lento que memória, mas pode ser um amortecedor); considerar converter para um serviço Swarm com constraints e labels de nó.
- `docker events` lista o evento `oom` para containers.

Limites de memória e CPU: ver `docker-resource-limits` e https://docs.docker.com/engine/containers/resource_constraints/.

Aviso do kernel em Ubuntu e Debian, que a doc diz que pode ser ignorado se você não precisa do recurso:

```text
WARNING: Your kernel does not support swap limit capabilities. Limitation discarded.
```

Para ligar, a doc manda adicionar `cgroup_enable=memory swapaccount=1` a `GRUB_CMDLINE_LINUX` em `/etc/default/grub`, rodar `sudo update-grub` e reiniciar. Ela avisa que a contabilidade de memória e swap tem um overhead de cerca de **1% da memória disponível e 10% de degradação geral de desempenho**, mesmo com o Docker parado.

## O container reinicia em loop

- Com restart policy ativa, o container aparece como `Up` ou `Restarting` em `docker ps`.
- Atraso entre reinícios: começa em 100 ms e dobra até o máximo de 1 minuto; se o container roda por pelo menos 10 segundos, o atraso volta ao padrão.
- `docker inspect -f "{{ .RestartCount }}" <container>` dá o número de tentativas de reinício; `docker inspect -f "{{ .State.StartedAt }}" <container>` dá a última vez que iniciou.
- `on-failure` sem `:max-retries` nunca para de tentar. Com `:10`, o Docker para depois de mais de 10 saídas com código diferente de zero seguidas.
- Combinar `--restart` com `--rm` dá erro.

## `docker exec` falha em container pausado

```text
Error response from daemon: Container mycontainer is paused, unpause the container before exec
```

O comando `exec` sai com código 1. A doc também diz que o comando só roda enquanto o PID 1 está rodando e que `exec` roda em um container **em execução**.

## DNS: containers não resolvem nomes

Aviso da doc:

```text
WARNING: Local (127.0.0.1) DNS resolver found in resolv.conf and containers
can't use it. Using default external servers : [8.8.8.8 8.8.4.4]
```

Causa descrita: ambientes de desktop Linux costumam rodar um gerenciador de rede com `dnsmasq`, que escuta em loopback (`127.0.0.1` ou `127.0.1.1`) e escreve em `/etc/resolv.conf`. Isso não funciona dentro de um container, que tem seu próprio namespace de rede e resolve `127.0.0.1` para si mesmo. Se o container precisa resolver hosts internos da sua rede, os servidores públicos não bastam, e há duas saídas: **especificar servidores DNS para o Docker** ou **desligar o `dnsmasq`** (só uma das duas).

Para especificar DNS, a doc manda editar `/etc/docker/daemon.json`:

```json
{
  "dns": ["8.8.8.8", "8.8.4.4"]
}
```

e reiniciar o daemon (`sudo service docker restart`). Se o seu DNS interno não resolve endereços públicos, inclua ao menos um servidor que resolva, para conectar ao Docker Hub e resolver nomes da internet. Teste com `docker pull hello-world`.

Para verificar se há `dnsmasq`: `ps aux | grep dnsmasq`.

DNS entre containers por nome: só funciona em **redes bridge criadas pelo usuário**; na bridge padrão, a comunicação entre containers é só por IP interno (doc de `docker run`).

## Sem acesso à rede por encaminhamento de IP (RHEL, CentOS, Fedora)

Com `systemd-network` e systemd 219 ou superior, a doc diz que containers podem não acessar a rede: a partir do systemd 220, `net.ipv4.conf.<interface>.forwarding` fica desligado por padrão, o que conflita com o Docker. O contorno descrito é adicionar `IPForward=kernel` (ou `IPForward=true`) na seção `[Network]` do arquivo `<interface>.network` em `/usr/lib/systemd/network/`.

## `Error: Unable to remove filesystem`

Acontece quando um container (a doc cita o cAdvisor) faz bind mount de `/var/lib/docker/`, o que monta os recursos de todos os outros containers dentro dele; a remoção de outro container pode falhar com `... Device or resource busy`. Para achar o processo, `sudo lsof <caminho do erro>`. Contorno da doc: **pare o container que faz bind mount de `/var/lib/docker`** e tente remover de novo.

## Porta publicada acessível de fora (não é erro, é padrão)

Publicar porta sem IP a expõe a `0.0.0.0`; a doc avisa que isso é "insecure by default" e que, com `127.0.0.1`, só o host acessa. Isso também vale se você bloqueou a porta no UFW, porque o Docker gerencia suas próprias regras de iptables (nota da doc do `docker run`).

## Não coberto pelas páginas consultadas

Estas mensagens e situações **não** estão nas páginas lidas; não afirme causa ou correção sem confirmar na doc:
- `permission denied` ao acessar o socket do Docker (a doc só trata do `permission denied` em `~/.docker/config.json`, ver `docker-first-steps`);
- `port is already allocated` / `address already in use`;
- código 137 causado por OOM (a doc só liga 137 a `SIGKILL`);
- (limites de pull do Docker Hub estão em `docker-images-registry`).
