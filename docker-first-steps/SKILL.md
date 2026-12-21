---
name: docker-first-steps
description: Primeiros passos com Docker e a ordem certa dos comandos - verificar a instalação (docker version, docker info), rodar hello-world, listar containers, subir um nginx, ver logs, entrar no container, parar, remover e olhar o uso de disco. Inclui como usar Docker sem sudo no Linux e iniciar no boot. Use quando o usuário perguntar por onde começar, qual comando rodar primeiro, como testar se o Docker funciona ou estiver aprendendo Docker.
---

# Docker: primeiros passos

Cada afirmação abaixo foi conferida no texto das páginas listadas. O que a doc não diz está marcado como "a doc não diz".

Fontes:
- https://docs.docker.com/engine/install/
- https://docs.docker.com/engine/install/linux-postinstall/
- https://docs.docker.com/engine/daemon/troubleshoot/
- https://docs.docker.com/reference/cli/docker/version/
- https://docs.docker.com/reference/cli/docker/system/info/
- https://docs.docker.com/reference/cli/docker/container/run/
- https://docs.docker.com/reference/cli/docker/container/ls/
- https://docs.docker.com/reference/cli/docker/container/logs/
- https://docs.docker.com/reference/cli/docker/container/exec/
- https://docs.docker.com/reference/cli/docker/container/stop/
- https://docs.docker.com/reference/cli/docker/container/rm/
- https://docs.docker.com/reference/cli/docker/system/df/
- https://docs.docker.com/engine/network/port-publishing/
- https://docs.docker.com/engine/logging/configure/
- https://docs.docker.com/engine/logging/drivers/local/

## A ordem dos comandos

Rode nesta ordem. Se um passo falhar, pare nele.

### 1. O Docker está instalado e o daemon responde?

```bash
docker version
```

Imprime o número de versão dos componentes do Docker, em duas seções: `Client` (o CLI e componentes do cliente) e `Server` (o Docker Engine e componentes que ele usa, como containerd e runc). A doc avisa que o que aparece pode variar conforme a instalação.

`docker --version` é outro comando: imprime só o número de versão do CLI.

Para checar se o Docker está rodando, a doc de troubleshooting diz que a forma independente de sistema operacional é perguntar ao próprio Docker com `docker info`. Ela também cita utilitários do sistema, como `sudo systemctl is-active docker`.

Se aparecer:

```text
Cannot connect to the Docker daemon. Is 'docker daemon' running on this host?
```

a doc dá duas causas: o daemon não está rodando (**inicie o daemon e repita o comando**), ou o cliente está tentando falar com um daemon em outro host que está inalcançável. Para ver qual host o cliente usa, confira a variável `DOCKER_HOST`. A doc consultada não lista o comando para iniciar o daemon.

### 2. Como o Docker está configurado?

```bash
docker info
```

(`docker info` é alias de `docker system info`.) A doc diz que mostra informações do sistema, como a versão do kernel e o número de containers e imagens (imagens únicas: a mesma imagem com nomes diferentes conta uma vez). O exemplo da doc traz também plugins do cliente (buildx, compose), containers rodando/pausados/parados, versão do servidor, storage driver, logging driver, cgroup, plugins de volume/rede/log, `Swarm`, runtimes, opções de segurança, kernel, sistema operacional, arquitetura, CPUs, memória total, `Docker Root Dir` e `Live Restore Enabled`.

Formato: `--format` aceita `json` ou um template Go. O exemplo da doc é:

```bash
docker info --format '{{json .}}'
```

Para outros campos, veja os nomes na saída JSON antes de montar um template.

### 3. Tudo funciona de ponta a ponta?

```bash
docker run hello-world
```

A doc de pós-instalação: o comando "downloads a test image and runs it in a container. When the container runs, it prints a message and exits."

### 4. O que está rodando?

```bash
docker ps        # só os containers em execução
docker ps -a     # todos
```

`docker ps` é alias de `docker container ls`. Flags conferidas na doc:

| Flag | Descrição na doc |
|---|---|
| `-a`, `--all` | Mostra todos os containers (o padrão mostra só os que estão rodando) |
| `-q`, `--quiet` | Só os IDs |
| `-s`, `--size` | Mostra o tamanho total dos arquivos |
| `-f`, `--filter` | Filtra. `status` aceita `created`, `restarting`, `running`, `removing`, `paused`, `exited` ou `dead`. `exited=<código>` filtra pelo código de saída (só útil com `--all`) |
| `--format` | Template Go. Placeholders: `.ID`, `.Image`, `.Ports`, `.Status`, `.Names` |

### 5. Suba um servidor de verdade

```bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx
```

| Parte | Descrição na doc |
|---|---|
| `-d`, `--detach` | Roda o container em segundo plano e imprime o ID |
| `--name` | Atribui um nome ao container |
| `-p 127.0.0.1:8080:80` | Publica a porta do container no host. Com `127.0.0.1`, só o Docker host acessa a porta publicada. Sem IP (`-p 80:80`), o Docker publica em todas as interfaces (`0.0.0.0`) e a porta fica acessível externamente |

A doc de port publishing mostra o acesso a partir do host em `http://127.0.0.1:8080`.

**Em modo `-d`, o container sai quando o processo principal sai** (a menos que `--rm` seja usado; com `-d --rm` ele é removido ao sair). A doc diz para não passar `service x start` a um container detached, porque o processo retorna e o container para. O exemplo dela usa o servidor em primeiro plano:

```bash
docker run -d -p 80:80 my_image nginx -g 'daemon off;'
```

### 6. Olhar, entrar, parar, remover

```bash
docker logs web            # logs presentes no momento da execução
docker logs --follow web   # continua mostrando a saída nova (STDOUT e STDERR)
docker logs --tail 100 web # as últimas 100 linhas (o padrão é all)
docker exec -it web sh     # abre um shell no container
docker stop web
docker rm web
```

- **`docker logs`:** a doc diz que o comando busca em lote os logs presentes no momento da execução; `-f`/`--follow` segue a saída nova. O que o Ctrl+C faz durante o `--follow`: a doc não diz.
- **`docker exec`:** executa um comando novo em um container **em execução**. O comando só roda enquanto o processo principal do container (PID 1) está rodando e não é reiniciado se o container reiniciar. Em container pausado, falha com `Container <nome> is paused, unpause the container before exec`.
- **`docker stop`:** o processo principal recebe `SIGTERM` e, depois de um prazo, `SIGKILL`. O sinal pode ser mudado por `STOPSIGNAL` no Dockerfile ou `--stop-signal`. `-t` define quantos segundos esperar antes de matar (`-1` espera indefinidamente). Se o container não tem padrão configurado, o daemon usa 10 segundos para containers Linux e 30 para Windows.
- **`docker rm`:** remove containers. `-f` força a remoção de um container em execução (usa `SIGKILL`). `-v` remove os volumes anônimos associados.

Para um teste descartável, `--rm` remove o container e seus volumes anônimos ao sair:

```bash
docker run -it --rm ubuntu bash
```

### 7. Quanto disco o Docker está usando?

```bash
docker system df       # resumo
docker system df -v    # detalhado
```

A doc: mostra o espaço em disco usado pelo daemon. O resumo tem as colunas `TYPE`, `TOTAL`, `ACTIVE`, `SIZE`, `RECLAIMABLE`, e os exemplos mostram as linhas Images, Containers e Local Volumes. Informação de rede não aparece porque não consome disco. A página não menciona build cache.

## Linux: usar Docker sem `sudo` e iniciar no boot

Da doc de pós-instalação (procedimentos opcionais). O daemon cria um socket Unix acessível aos membros do grupo `docker`:

```bash
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker                  # ou saia e entre de novo para reavaliar os grupos
docker run hello-world
```

Em uma VM Linux, a doc diz que pode ser preciso reiniciar a VM.

**Aviso da doc:** "The `docker` group grants root-level privileges to the user." A doc oferece também o acesso sob demanda (shell protegido por senha de grupo, indicado para estação de uma pessoa só) e, para rodar sem privilégios de root, o modo rootless: "lets you run the Docker daemon and containers as a non-root user".

Se você rodou comandos com `sudo` antes de entrar no grupo e aparece `WARNING: Error loading config file: /home/user/.docker/config.json - ... permission denied`, a doc indica remover `~/.docker/` (ela é recriada, mas as configurações custom se perdem) ou corrigir dono e permissões:

```bash
sudo chown "$USER":"$USER" /home/"$USER"/.docker -R
sudo chmod g+rwx "$HOME/.docker" -R
```

Iniciar no boot com systemd (em Debian e Ubuntu o serviço já inicia no boot por padrão):

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

Para desligar o comportamento, use `disable` no lugar de `enable`.

**Logs:** o driver padrão `json-file` grava arquivos que crescem com o tempo e podem esgotar o disco. A doc oferece: ligar a rotação no `json-file`, usar o driver `local` (faz rotação por padrão) ou enviar os logs a um agregador remoto. A doc do `local` dá os padrões: `max-size` 20m, `max-file` 5, compressão ligada (100MB por container). No `json-file`, `max-size` vale -1 (ilimitado) e `max-file` só tem efeito com `max-size` definido.

## Instalação e licença (página de instalação)

- A página descreve a instalação do Docker Engine em Linux. O Docker Engine também está disponível para Windows, macOS e Linux através do Docker Desktop.
- Linux: AlmaLinux, CentOS, Debian, Fedora, Oracle Linux, Raspberry Pi OS (32-bit), RHEL, Rocky Linux, Ubuntu e binários estáticos. Derivadas (ex.: Kali, LMDE, Kubuntu) "Docker doesn't test or verify": a doc manda seguir as instruções do Debian ou Ubuntu correspondente.
- Canais: `stable` (últimas versões em disponibilidade geral) e `test` (pré-lançamentos; use com cuidado).
- Suporte: o Docker Engine é um projeto open source mantido pelo projeto Moby; a Docker não dá suporte ao Docker Engine, e sim a produtos como o Docker Desktop.
- Licença: Apache 2.0. A página também diz que o uso comercial do Docker Engine **obtido via Docker Desktop** em empresas com mais de 250 funcionários **ou** receita anual acima de US$ 10 milhões exige assinatura paga.

## Próximos passos

`docker-cli-essentials`, `docker-run-containers`, `docker-images-registry` e `docker-troubleshooting`; depois `docker-dockerfile`.
