# QuickPizza - Monitoramento DevOps

Projeto final da disciplina DevOps Tools. O ambiente executa a aplicação QuickPizza em container e utiliza ferramentas de observabilidade para acompanhar métricas, disponibilidade e comportamento durante testes de carga.

## Objetivos

- Executar a aplicação QuickPizza em container Docker.
- Gerenciar os serviços com Docker Compose.
- Coletar métricas com Prometheus e cAdvisor.
- Visualizar CPU, memória, rede e atividade no Grafana.
- Monitorar a aplicação com Uptime Kuma e enviar alertas ao Discord.
- Testar indisponibilidade, recuperação e carga com Apache JMeter.

## Pré-requisitos

- Ubuntu 24.04 ou sistema compatível.
- Docker Engine e o plugin Docker Compose.
- Acesso às portas 3000, 3001, 3333, 8080 e 9090.
- Java 8 ou superior e Apache JMeter 5.6.3 para executar o teste de carga.

## Iniciar o ambiente

Na pasta principal do repositório:

```bash
cp .env.example .env
docker compose config
docker compose up -d --build
docker compose ps
```

A cópia do `.env.example` é necessária apenas na primeira configuração. Edite o `.env` para personalizar os valores. Não envie esse arquivo ao GitHub.

## Endereços dos serviços

| Serviço | Endereço | Função |
|---|---|---|
| QuickPizza | http://localhost:3333 | Aplicação monitorada |
| Grafana | http://localhost:3000 | Dashboards de métricas |
| Prometheus | http://localhost:9090 | Armazenamento e consulta de métricas |
| cAdvisor | http://localhost:8080 | Métricas dos containers |
| Uptime Kuma | http://localhost:3001 | Monitoramento HTTP e histórico |

No primeiro acesso ao Grafana, entre com a conta configurada no ambiente e defina uma senha. Não coloque senhas no repositório.

## Verificar a aplicação

```bash
curl -i http://localhost:3333/health
```

Com a aplicação funcionando, o endpoint `/health` deve responder com HTTP 200.

Para conferir os serviços:

```bash
docker compose ps
```

## Arquitetura e persistência

Os serviços se comunicam pela rede Docker `monitoramento`, usando os nomes dos serviços como endereços internos. Por exemplo, o Grafana acessa o Prometheus por `http://prometheus:9090`, e o Uptime Kuma monitora a aplicação por `http://quickpizza:3333/health`.

O Compose aplica à QuickPizza o limite de 1 CPU e 2 GB de memória. Prometheus, Grafana e Uptime Kuma devem usar volumes Docker para manter seus dados quando os containers forem reiniciados.

Para parar os serviços:

```bash
docker compose down
```

Esse comando para e remove os containers e a rede do projeto, mantendo os volumes persistentes.

## Prometheus e cAdvisor

O arquivo `prometheus/prometheus.yml` configura a coleta a cada 15 segundos. O Prometheus coleta métricas do próprio serviço e do cAdvisor.

No Prometheus, consulte **Status → Targets** e verifique se os alvos aparecem como ativos (`UP`).

O cAdvisor coleta métricas dos containers, incluindo CPU, memória e tráfego de rede.

## Grafana

O Grafana utiliza o Prometheus como fonte de dados. Em uma instalação nova, configure a fonte com a URL:

```text
http://prometheus:9090
```

O dashboard exportado está em:

```text
grafana/dashboards/QuickPizza - Monitoramento-1796060161605.json
```

Se ele não aparecer automaticamente, importe o arquivo pela opção **Dashboards → Import**.

O dashboard apresenta:

- CPU da QuickPizza.
- Memória RAM da QuickPizza.
- Tráfego de rede recebido e enviado.
- Atividade do container.

As consultas de rede usam métricas de recebimento e transmissão. Na legenda do painel, identifique as séries como **Entrada** e **Saída**.

## Uptime Kuma e Discord

No Uptime Kuma, configure um monitor HTTP(s) para:

```text
http://quickpizza:3333/health
```

O intervalo de verificação registrado para o monitor é de 20 segundos. Configure também um tempo limite de resposta adequado e habilite a notificação do Discord para avisos de indisponibilidade e recuperação.

O webhook é secreto: configure-o somente na interface do Uptime Kuma. Não o inclua neste README, em arquivos versionados ou em capturas de tela.

## Cenários de teste

### 1. Indisponibilidade

Pare somente o serviço QuickPizza:

```bash
docker compose stop quickpizza
```

Aguarde o Uptime Kuma detectar a falha. Confira o histórico do monitor e o alerta de indisponibilidade no Discord.

### 2. Recuperação

Inicie novamente a aplicação:

```bash
docker compose start quickpizza
```

Aguarde o Uptime Kuma detectar a recuperação e confira o histórico e a notificação no Discord.

### 3. Teste de carga com Apache JMeter

O plano de teste está em `teste.jmx`. Ele configura 150 usuários virtuais, 10 repetições por usuário e requisições HTTP para `/health`.

Execute o teste em modo de linha de comando, não pela interface gráfica:

```bash
PASTA_RESULTADOS="$HOME/resultados-jmeter-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$PASTA_RESULTADOS"

~/apache-jmeter-5.6.3/bin/jmeter \
  -n \
  -t ~/devops-quickpizza/teste.jmx \
  -l "$PASTA_RESULTADOS/resultados.jtl" \
  -e \
  -o "$PASTA_RESULTADOS/relatorio-html"
```

Durante o teste, acompanhe os gráficos de CPU, memória e rede no Grafana. O teste deve ser analisado considerando o tempo de resposta, a quantidade de erros HTTP e se houve indisponibilidade.

Uma execução acompanhada neste projeto completou 1.500 requisições, sem erros HTTP, com tempo médio de 5 ms, máximo de 538 ms e vazão aproximada de 25,1 requisições por segundo. Essa execução testou o endpoint `/health`; os resultados descrevem esse endpoint, não todas as funcionalidades da aplicação.

## Evidências

Organize as capturas por serviço, por exemplo:

```text
screenshots/
├── grafana/
├── uptime-kuma/
├── discord/
└── jmeter/
```

Inclua capturas do dashboard durante o teste de carga, do monitor e histórico do Uptime Kuma, dos alertas de indisponibilidade e recuperação no Discord e do plano e resultado do JMeter.

Antes de compartilhar as capturas, confira que nenhuma senha ou URL de webhook aparece nelas.

## Arquivos principais

- `docker-compose.yml`: serviços, rede, volumes, portas e limites.
- `quickpizza/Dockerfile`: construção da imagem QuickPizza.
- `prometheus/prometheus.yml`: alvos e intervalo de coleta.
- `grafana/dashboards/`: dashboard exportado.
- `.env.example`: exemplo de variáveis sem segredos.
- `teste.jmx`: plano de teste de carga.

## Segurança

O `.env` local, senhas e webhooks não devem ser enviados ao GitHub. O repositório deve conter apenas exemplos sem valores secretos.
