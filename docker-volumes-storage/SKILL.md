---
name: docker-volumes-storage
description: Armazenamento e persistência de dados no Docker conforme a documentação oficial - camada gravável do container, volumes (nomeados e anônimos), bind mounts, tmpfs, --mount vs -v, volume-nocopy, volume-subpath, somente leitura, drivers de volume (NFS, CIFS), volumes no Compose, e remoção (volume rm, prune). Use quando o usuário perguntar como persistir dados, qual tipo de mount usar, ou por que os dados sumiram.
---

# Docker: volumes, bind mounts e tmpfs

Fontes (conferido no texto): https://docs.docker.com/engine/storage/ , `storage/volumes/`, `storage/bind-mounts/`, `storage/tmpfs/`, `reference/compose-file/volumes/`. O que a doc não diz está marcado.

## Por que persistir

Por padrão tudo que o container grava fica na **camada gravável** sobre as camadas read-only da imagem; **ao destruir o container, os dados somem**, e é difícil extraí-los. Tipos de mount: volume, bind mount, tmpfs (+ image mount e named pipe). Nos três principais, o dado aparece igual dentro do container (diretório ou arquivo).

## Qual escolher (doc)

| Tipo | Quando | Pontos da doc |
|---|---|---|
| **Volume** | dados persistentes gerados/usados por containers (preferido) | gerenciado pelo Docker; mais fácil de backup/migração; funciona em Linux e Windows; pode ser compartilhado com segurança; pode vir pré-populado; boa performance de I/O (mesma da escrita direta no host). Acessar os dados do volume diretamente no host é "não suportado, comportamento indefinido". |
| **Bind mount** | acesso aos arquivos pelo host e pelo container (código-fonte em dev, config do host) | caminho do host; processos fora do Docker também alteram; por padrão **com escrita** (use `ro`); criado no host do **daemon**, não do cliente (daemon remoto não enxerga arquivos do cliente); prende o container à estrutura de diretórios do host. |
| **tmpfs** | dados temporários, sensíveis ou muita escrita não persistente | só em memória; some ao parar/reiniciar; só Linux; não compartilha entre containers; **conta no limite de memória** do container (`size=` grande não dá RAM extra e encher pode causar OOM); pode ir para swap. |

Volumes escrevem direto no sistema de arquivos do host; a camada gravável passa pelo storage driver (union filesystem) e é mais lenta. Volume também não aumenta o tamanho do container.

## Sintaxe: `--mount` (preferido) e `-v`

```bash
docker run --mount type=volume,src=<nome>,dst=<caminho>
docker run -v <nome>:<caminho>[:opts]

docker run --mount type=bind,src=<host>,dst=<container>
docker run -v <host>:<container>[:opts]

docker run --mount type=tmpfs,dst=<caminho>
docker run --tmpfs <caminho>[:opts]
```

`--mount` é mais explícito e suporta todas as opções. **Você precisa usar `--mount`** para: opções de driver de volume, subdiretório do volume, e montar volume em serviço Swarm. `--tmpfs` não pode ser usado em serviços Swarm (use `--mount`).

### Diferença importante em bind mount

- `-v` com caminho inexistente no host: **cria** o diretório (sempre como diretório).
- `--mount type=bind` com caminho inexistente: **erro** (`bind source path does not exist`), a menos que use `bind-create-src`.
- Exemplos oficiais: `--mount type=bind,source="$(pwd)"/target,target=/app`; `--mount type=bind,src=.,dst=/project,ro,bind-propagation=rshared`.

### Opções de volume

`--mount type=volume`: `source|src`, `destination|dst|target`, `volume-subpath`, `readonly|ro`, `volume-nocopy`, `volume-opt`. `-v`: `ro`, `volume-nocopy`. Exemplo: `docker run --mount type=volume,src=myvolume,dst=/data,ro,volume-subpath=/foo`. O subdiretório deve existir antes, senão o mount falha.

## Comportamentos que costumam surpreender

- **Montar sobre dados existentes**: volume/bind/tmpfs não vazio num diretório que já tem arquivos **oculta** os arquivos originais; não há jeito simples de revelá-los: recrie o container sem o mount.
- **Volume vazio** montado sobre diretório com arquivos: o conteúdo é **copiado** para o volume por padrão (útil para pré-popular). `volume-nocopy` evita. Volume que não existe é criado vazio.
- **Anônimos**: nome aleatório, persistem após remover o container, **exceto** com `--rm` (aí são destruídos). Cada container cria o seu; não são reutilizados sozinhos.
- Volume sem container usando **não é removido automaticamente**; remova com `docker volume prune`/`rm`. Remover container ou serviço **não** remove o volume.
- Num serviço Swarm com driver `local`, cada réplica usa seu volume local; não compartilham dados.

## Gerenciar volumes

```bash
docker volume create my-vol
docker volume ls
docker volume inspect my-vol      # mostra Mountpoint, Driver, etc.
docker volume rm my-vol
docker volume prune
```

Somente leitura: `-v nginx-vol:/usr/share/nginx/html:ro` ou `--mount source=nginx-vol,destination=/usr/share/nginx/html,readonly`. O mesmo volume pode ser rw para uns e ro para outros containers. Volumes usam propagação `rprivate` (não configurável).

## Backup, restauração e migração (procedimento da doc)

```bash
# backup: monta os volumes do container dbstore e grava um tar no diretório atual do host
docker run --rm --volumes-from dbstore -v $(pwd):/backup ubuntu tar cvf /backup/backup.tar /dbdata

# restauração em outro container (dbstore2)
docker run -v /dbdata --name dbstore2 ubuntu /bin/bash
docker run --rm --volumes-from dbstore2 -v $(pwd):/backup ubuntu bash -c "cd /dbdata && tar xvf /backup/backup.tar --strip 1"
```

`/dbdata` é o caminho do volume no exemplo da doc; troque pelo seu. A seção não fala de consistência de banco em execução.

## Drivers de volume e armazenamento compartilhado

Para réplicas compartilharem arquivos: lógica na aplicação (ex.: S3) **ou** volumes com driver para NFS/S3 etc. Exemplo NFS da doc, com driver `local`:

```bash
docker service create -d --name nfs-service \
  --mount 'type=volume,source=nfsvolume,target=/app,volume-driver=local,volume-opt=type=nfs,volume-opt=device=:/var/docker-nfs,volume-opt=o=addr=10.0.0.10' \
  nginx:latest
```

CIFS/Samba: `docker volume create --driver local --opt type=cifs --opt device=//host/share --opt o=addr=host,username=...,password=... cifs-volume` (`addr` é obrigatório se usar hostname). Se o driver exige opções, use `--mount`, não `-v`.

## No Compose

```yaml
services:
  frontend:
    image: node:lts
    volumes:
      - myapp:/home/node/app
volumes:
  myapp:
```

`up` cria o volume se não existir e o reutiliza depois (e recria se foi apagado fora do Compose). `external: true` usa volume já existente e dá erro se não existir. Volume nomeado com caminho do host fixo: driver `local` com `driver_opts: {type: none, o: bind, device: /abs/path}` (o caminho deve ser absoluto e já existir). `docker compose down` não remove volumes (só com `-v`; externos nunca).

## O que a doc não diz (nestas páginas)

- Como fazer backup consistente de um banco em execução.
- Tamanho máximo de volume ou cotas.
