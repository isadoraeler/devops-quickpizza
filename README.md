# DevOps - QuickPizza

Aplicação QuickPizza e ferramentas de monitoramento executadas com Docker Compose.

## Pré-requisitos

- Ubuntu
- Docker Engine
- Docker Compose

## Serviços

| Serviço | Acesso |
|---|---|
| QuickPizza | http://localhost:3333 |
| Prometheus | http://localhost:9090 |
| cAdvisor | http://localhost:8080 |
| Grafana | http://localhost:3000 |

O Prometheus coleta métricas do próprio Prometheus e do cAdvisor a cada 15 segundos. O Grafana consulta essas métricas para mostrar CPU, memória, tráfego de rede e atividade do container QuickPizza.

## Iniciar o ambiente

Na pasta principal do repositório:

```bash
cp .env.example .env
docker compose config
docker compose up -d --build
```

O arquivo `.env` é opcional: sem ele, o Compose usa os valores padrão. Ele não deve ser enviado ao Git.

## Verificar a aplicação

```bash
docker compose ps
curl -i http://localhost:3333/health
```

O endpoint `/health` deve responder com HTTP 200.

## Grafana

Acesse http://localhost:3000 e entre com a conta configurada no primeiro acesso. Se for uma instalação nova:

1. Adicione uma fonte de dados Prometheus com a URL `http://prometheus:9090`.
2. Importe o arquivo `grafana/dashboards/QuickPizza - Monitoramento-1796060161605.json`.

## Parar os serviços

```bash
docker compose down
```

Os volumes de dados do Prometheus e do Grafana são mantidos ao parar os serviços.

## Limites da aplicação

Os valores padrão configuram a QuickPizza com 1 CPU e 2 GB de memória. Para alterá-los, edite as variáveis no arquivo `.env`, usando `.env.example` como referência.
