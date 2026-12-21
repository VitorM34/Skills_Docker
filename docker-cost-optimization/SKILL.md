---
name: docker-cost-optimization
description: Reduzir custo com Docker apenas com o que a documentação oficial sustenta - cache de build compartilhado em CI (--cache-to/--cache-from, Docker Build Cloud), imagens menores, limites de pull do Docker Hub e autenticação, limites de recursos por container, e limpeza de disco. Use quando o usuário perguntar como diminuir custos de infraestrutura, minutos de CI ou largura de banda com Docker, sabendo que a doc não tem um guia de custo de nuvem.
---

# Docker: reduzir custo (somente o que a doc afirma)

**Aviso:** a documentação do Docker **não traz um guia de custos de infraestrutura** (preço de instância, dimensionamento de cluster, FinOps, spot, etc.). Esta skill junta as afirmações da doc que têm efeito direto em tempo/minutos de build, banda, disco e uso de host. Para qualquer outra coisa, diga ao usuário que a doc não cobre e **não invente números**.

Fontes (conferido no texto): https://docs.docker.com/build/cache/optimize/ , `build/cache/backends/`, `build-cloud/`, `build-cloud/optimization/`, `docker-hub/usage/pulls/`, `engine/containers/resource_constraints/`, `engine/manage-resources/pruning/`, `build/building/best-practices/`.

## 1. Menos tempo de build em CI (minutos)

- A doc diz que um **cache externo** é "especialmente útil em CI/CD, onde os builders costumam ser efêmeros e os minutos de build são preciosos"; reutilizar o cache "pode acelerar drasticamente o build" e **reduzir custo**; também serve no desenvolvimento local.
- Como: `--cache-to` exporta e `--cache-from` importa (backends `registry`, `inline`, `local`, `gha`; `s3` e `azblob` experimentais). Detalhes em `docker-buildkit-cache`.
- Ordem das camadas, `.dockerignore` e cache mounts reduzem o que é refeito (mesma skill).
- **Docker Build Cloud**: serviço de builders remotos que, segundo a doc, dá build mais rápido, **cache compartilhado** e builds multi-plataforma nativos, sem você gerir builders ou infraestrutura. A doc diz que todos os usuários com **assinatura paga do Docker** têm acesso incluído; valores e planos estão na página de preços do Docker, que não foi lida aqui.
- Em build remoto, a doc recomenda reduzir transferência: `.dockerignore` (ex.: `.git`, artefatos, `node_modules`), bases menores, multi-stage, baixar arquivos remotos dentro do build (`ADD`, `wget`) em vez de enviá-los no contexto, e ferramentas multithread (ex.: `make --jobs=<n>`).

## 2. Imagens menores = menos banda e armazenamento

A doc liga base menor a download mais rápido, imagem menor e menos vulnerabilidades. Passos em `docker-image-size`, `docker-multistage-builds` e `docker-base-images`.

## 3. Limites do Docker Hub (impacto em CI e hosts)

Segundo a página de uso de pulls (sujeito a "fair use"; confira a página, pois valores mudam):
- Limite por 6 horas: **Business, Team e Pro autenticados: ilimitado**; **Personal autenticado: 200**; **não autenticado: 100 por endereço IPv4 ou sub-rede IPv6 /64**.
- Um pull inclui verificação de versão + download; **verificações de versão não contam**; imagem multi-arch conta **um pull por arquitetura**.
- Para atribuir corretamente, **autentique**: `docker login` (Engine), `--with-registry-auth` (Swarm), `login-action` (GitHub Actions).

## 4. Usar menos host

- Containers sem limite usam o que o kernel permitir; limitar memória/CPU evita que um container derrube o host e permite empacotar mais containers com previsibilidade. Valores concretos: a doc diz para **testar** o consumo da sua aplicação. Ver `docker-resource-limits`.
- Medir antes de decidir: `docker stats`.

## 5. Disco

Containers parados, imagens antigas, volumes e cache de build ocupam disco até serem removidos; logs `json-file` sem rotação podem esgotar o disco. Ver `docker-cleanup-prune`.

## O que a doc não diz

- Quanto se economiza em reais ou dólares com qualquer técnica acima.
- Dimensionamento de instâncias, escolha de provedor, spot/preemptível, autoscaling, escolha entre Compose, Swarm ou Kubernetes por custo.
- Preço do Docker Build Cloud ou de planos do Docker Hub além da tabela de limites de pull citada.
