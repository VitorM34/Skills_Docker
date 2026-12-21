---
name: docker-security-hardening
description: Endurecer containers e o daemon Docker conforme a documentação oficial - superfície de ataque do daemon, proteger o socket com SSH ou TLS, rootless mode, userns-remap, capabilities (--cap-drop/--cap-add), --privileged, --security-opt (no-new-privileges, seccomp, AppArmor), --read-only, USER não-root no Dockerfile. Use quando o usuário pedir para deixar containers ou o host Docker mais seguros, ou ao revisar um docker run/compose por riscos.
---

# Docker: endurecimento (hardening)

Fontes (conferido no texto): https://docs.docker.com/engine/security/ , `security/protect-access/`, `security/rootless/` (+ `troubleshoot/`), `security/userns-remap/`, `security/seccomp/`, `security/apparmor/`, `engine/containers/run/`, `reference/cli/docker/container/run/`, `build/building/best-practices/`. O que a doc não diz está marcado.

## Modelo de ameaça (doc)

A doc aponta quatro áreas: o kernel (namespaces e cgroups), a superfície de ataque do daemon, brechas na configuração do container e os recursos de hardening do kernel. Containers são "bastante seguros por padrão, principalmente se você rodar processos como usuário sem privilégios dentro do container". Namespaces isolam processos e rede; **cgroups não impedem um container de acessar outro**, mas evitam que um container derrube o sistema esgotando recursos (ver `docker-resource-limits`).

## Daemon

- O daemon exige `root`, **a menos que você use rootless mode**. Só usuários confiáveis devem controlá-lo: quem fala com o daemon pode montar `/` do host num container e alterar o sistema de arquivos sem restrição.
- Se um servidor web cria containers via API, valide parâmetros com cuidado extra.
- Por padrão o socket é Unix (permissões de arquivo controlam o acesso). Expor a API por HTTP sem TLS **não é permitido** (o daemon falha na subida). Mesmo com firewall, o endpoint pode ser alcançado **de dentro de containers**, o que facilita escalada de privilégio; por isso é **obrigatório** proteger com HTTPS e certificados e, recomenda a doc, deixá-lo alcançável só de rede confiável ou VPN.
- Recomendação: se roda Docker num servidor, rode **exclusivamente Docker** nele e mova os demais serviços para containers (ferramentas de admin como SSH e monitoramento são aceitáveis).

### Acesso remoto: SSH ou TLS

```bash
docker context create --docker host=ssh://docker-user@host1.example.com --description="Remote engine" my-remote-engine
docker context use my-remote-engine
# ou, ad hoc:
export DOCKER_HOST=ssh://docker-user@host1.example.com
```

O usuário SSH precisa de permissão no socket remoto. Para TLS: `dockerd --tlsverify --tlscacert=ca.pem --tlscert=server-cert.pem --tlskey=server-key.pem -H=0.0.0.0:2376` (porta **2376**); no cliente, `--tlsverify` com `tlscacert/tlscert/tlskey` ou `DOCKER_HOST=tcp://$HOST:2376 DOCKER_TLS_VERIFY=1` com os `.pem` em `~/.docker`. Modo `tlsverify`+CA no daemon autentica clientes. Permissões: chaves privadas `0400`, certificados `0444`. A doc alerta: **quem tem as chaves tem root na máquina do daemon; proteja-as como uma senha de root**. Gerir uma CA é tópico avançado.

## Rootless mode

Roda **o daemon e os containers** sem root, dentro de um user namespace (diferente do `userns-remap`, em que o daemon continua root). Pré-requisitos: `newuidmap`/`newgidmap` (pacote `uidmap`) e ao menos **65.536** UIDs/GIDs subordinados em `/etc/subuid` e `/etc/subgid`. Instalação: `dockerd-rootless-setuptool.sh install` (como usuário comum) ou `curl -fsSL https://get.docker.com/rootless | sh`; cria o contexto `rootless`. Limitações da doc: drivers de armazenamento restritos (`overlay2` só com kernel 5.11+, `fuse-overlayfs`, `btrfs`, `vfs`); cgroup só com cgroup v2 e systemd; **sem AppArmor, checkpoint, overlay network e portas SCTP**; portas < 1024 e `ping` exigem ajuste; `docker run -p` não propaga IP de origem por padrão; `--cap-add` vale só dentro do user namespace.

## `userns-remap`

Mapeia o root do container para um usuário sem privilégios no host (`"userns-remap": "default"` em `daemon.json` cria o usuário `dockremap`). A doc recomenda ativar em instalação **nova**: habilitar "mascara" imagens e containers existentes em `/var/lib/docker/`. Incompatível com `--pid=host`, `--network=host` e `--privileged` (sem `--userns=host`) e com drivers de volume que ignoram o mapeamento; `mknod` fica bloqueado. Desligar para um container: `--userns=host`.

## Por container

| Prática | Comando / doc |
|---|---|
| Rodar sem root | `USER` no Dockerfile (crie usuário e grupo; use UID/GID explícito se for crítico; evite `sudo`, a doc cita `gosu`), ou `docker run --user uid:gid` |
| Reduzir capabilities | Docker já remove todas exceto uma lista mínima (allowlist). **Melhor prática da doc: remover todas e adicionar só as necessárias**: `--cap-drop=ALL --cap-add=NET_BIND_SERVICE` |
| Evitar `--privileged` | Dá todas as capabilities e acesso a todos os dispositivos do host e relaxa AppArmor/SELinux: "use com cuidado". Prefira `--cap-add=NET_ADMIN` para rede ou `--device` para um dispositivo específico |
| Sem novos privilégios | `--security-opt no-new-privileges` (`su`/`sudo` deixam de funcionar) |
| Seccomp | Perfil padrão bloqueia ~44 de 300+ syscalls; a doc **não recomenda alterar o perfil padrão**; `seccomp=unconfined` desliga |
| AppArmor | Perfil padrão `docker-default` aplicado ao container (não ao daemon) |
| Raiz somente leitura | `--read-only` monta o sistema de arquivos raiz como leitura |
| Limitar processos | `--pids-limit` |

## Outros recursos do kernel

A doc diz que o Docker, por si, só habilita capabilities, mas não interfere em AppArmor, SELinux, GRSEC etc.; use-os como camada extra.

## O que a doc não diz

- Uma lista única de "checklist de produção" de segurança: as páginas lidas trazem os itens acima separados.
- Perfis seccomp/AppArmor customizados prontos para seu app: só o formato e o perfil padrão.
- Como auditar seu host contra o CIS Docker Benchmark: a doc só descreve a conformidade das Docker Hardened Images (https://docs.docker.com/dhi/explore/security-concepts/cis/).
