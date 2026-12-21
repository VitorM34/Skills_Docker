---
name: docker-compose-production
description: Usar Docker Compose em produção conforme a documentação oficial - ajustes ao arquivo para produção, arquivo compose.production.yaml sobreposto com -f, redeploy de um serviço (build + up --no-deps), rodar em um único servidor remoto com DOCKER_HOST, restart policy e quando ir para Swarm. Use quando o usuário quiser colocar uma aplicação Compose em produção ou separar configuração de dev e produção.
---

# Docker Compose em produção

Fonte (conferido no texto): https://docs.docker.com/compose/how-tos/production/ , além de `compose/how-tos/multiple-compose-files/merge/`, `startup-order/` e `reference/compose-file/workload-spec/`. O que a doc não diz está marcado.

## O que a doc diz

A definição feita em desenvolvimento pode ser usada em CI, staging e produção. A forma mais fácil de implantar é rodar em **um único servidor**, como no ambiente de desenvolvimento; para escalar, dá para rodar apps Compose em um cluster **Swarm**.

## Ajustes sugeridos para produção

- Remover bind mounts do código da aplicação, para o código ficar dentro do container e não poder ser alterado de fora.
- Usar portas diferentes no host.
- Mudar variáveis de ambiente (ex.: menos verbosidade de log, configurações de serviços externos como e-mail).
- Definir restart policy como `restart: always` para evitar indisponibilidade.
- Adicionar serviços extras, como um agregador de logs.

## Arquivo adicional

Crie, por exemplo, `compose.production.yaml` só com as mudanças em relação ao `compose.yaml` e aplique por cima:

```bash
docker compose -f compose.yaml -f compose.production.yaml up -d
```

Regras do merge (resumo): valores simples são substituídos; `ports`, `expose`, `dns` etc. são concatenados; `environment`/`labels`/`volumes` são mesclados com o arquivo posterior prevalecendo; caminhos relativos ao primeiro arquivo. Confira o resultado com `docker compose -f compose.yaml -f compose.production.yaml config`.

## Redeploy após mudar o código

```bash
docker compose build web
docker compose up --no-deps -d web
```

O primeiro reconstrói a imagem de `web`; o segundo recria só `web`. `--no-deps` evita recriar os serviços de que `web` depende.

## Servidor único remoto

Defina `DOCKER_HOST`, `DOCKER_TLS_VERIFY` e `DOCKER_CERT_PATH` e todos os comandos `docker compose` normais funcionam sem outra configuração.

## Ordem de subida em produção

`depends_on` com `condition: service_healthy` + `healthcheck` faz o serviço dependente esperar a prontidão (ver `docker-compose`). A doc avisa que, na subida, Compose por padrão só espera o container estar "running".

## Portas expostas

Sem IP no `ports`, a porta publicada fica em `0.0.0.0` e a doc avisa que isso pode expor o container diretamente à internet e ignorar regras de firewall do host. Use `127.0.0.1:` quando só o host deve acessar (ver `docker-networking`).

## Segredos

Use `secrets` (arquivo em `/run/secrets/<nome>`) em vez de variáveis de ambiente para senhas (ver `docker-compose`).

## O que a doc não diz

- Proxy reverso, TLS e certificados em produção: não há guia na documentação consultada (um tutorial do Docker Learn usa Traefik só em desenvolvimento).
- Estratégia de zero-downtime com Compose: a página de produção não descreve; só o redeploy com `up --no-deps`.
- Estratégia de backup e monitoramento em produção (o comando de backup de volumes está em `docker-volumes-storage`).
- Quando migrar para Swarm além do trecho acima (ver as skills de Swarm, quando existirem).
