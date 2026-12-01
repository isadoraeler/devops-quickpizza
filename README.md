# QuickPizza sob observação

Este repositório reúne a aplicação QuickPizza e os recursos usados para acompanhar seu funcionamento na atividade de DevOps Tools.

## Colocar o ambiente no ar

Requisitos: Docker Engine, Docker Compose e portas 3000, 3001, 3333, 8080 e 9090 livres. Para os testes de carga, também é necessário Java 8 ou superior e Apache JMeter 5.6.3.

Na raiz do projeto, crie o arquivo local de variáveis na primeira execução e inicie os serviços:

```bash
cp .env.example .env
docker compose config
docker compose up -d --build
```

O `.env` é local e não deve ser enviado ao Git. Sem ele, o Compose usa os valores padrão definidos no projeto.

Confira os containers e a resposta da aplicação:

```bash
docker compose ps
curl -i http://localhost:3333/health
```

A resposta esperada para `/health` é HTTP 200.

## Onde acessar

- QuickPizza: http://localhost:3333
- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- cAdvisor: http://localhost:8080
- Uptime Kuma: http://localhost:3001

No primeiro acesso ao Grafana, defina a senha da conta. Se precisar configurar a fonte de dados manualmente, use `http://prometheus:9090`. O dashboard exportado está em `grafana/dashboards/`.

## De onde vêm os dados

O cAdvisor observa os containers e publica métricas. O Prometheus consulta o cAdvisor a cada 15 segundos e guarda as séries no volume persistente. O Grafana consulta o Prometheus e apresenta os painéis.

O dashboard QuickPizza acompanha:

- **CPU:** taxa de uso do container.
- **Memória:** memória de trabalho utilizada.
- **Rede:** bytes recebidos e enviados por segundo.
- **Atividade:** tempo desde a última observação do container pelo cAdvisor.

As consultas de rede são separadas: `container_network_receive_bytes_total` representa entrada; `container_network_transmit_bytes_total` representa saída. No painel, identifique as linhas como **Entrada** e **Saída**.

## Acompanhar disponibilidade e alertas

No Uptime Kuma, o monitor HTTP verifica:

```text
http://quickpizza:3333/health
```

O intervalo configurado é de 20 segundos. O Uptime Kuma mantém o histórico de mudanças de estado e envia notificações ao Discord quando a aplicação fica indisponível ou se recupera.

O webhook do Discord deve ser cadastrado diretamente no Uptime Kuma. Ele é secreto e não deve aparecer neste repositório, no README ou nas capturas de tela.

## Reproduzir os cenários

### Indisponibilidade

```bash
docker compose stop quickpizza
```

Aguarde a verificação do Uptime Kuma. Confira a mudança de estado, o alerta no Discord e o evento no histórico.

### Recuperação

```bash
docker compose start quickpizza
```

Aguarde o Uptime Kuma reconhecer a recuperação e confira a notificação e o histórico.

### Carga com JMeter

O plano `teste.jmx` usa 150 usuários virtuais, 10 repetições por usuário e faz requisições HTTP para `/health`. Para executar em modo de linha de comando a partir da raiz do projeto:

```bash
PASTA="$HOME/quickpizza-carga-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$PASTA"

~/apache-jmeter-5.6.3/bin/jmeter \
  -n \
  -t teste.jmx \
  -l "$PASTA/resultados.jtl" \
  -e \
  -o "$PASTA/relatorio-html"
```

Durante a execução, acompanhe CPU, memória e rede no Grafana. O comando guarda os resultados e o relatório HTML na pasta criada em `$HOME`.

Em uma execução acompanhada, o teste concluiu 1.500 requisições, sem erros HTTP. O tempo médio foi de 5 ms, o máximo de 538 ms e a vazão aproximada de 25,1 requisições por segundo. Essa execução mediu o endpoint `/health`; os valores descrevem esse endpoint.

## Evidências e arquivos do projeto

Organize as capturas para que cada evidência seja fácil de localizar:

```text
screenshots/
├── grafana/
├── uptime-kuma/
├── discord/
└── jmeter/
```

Inclua imagens do dashboard durante a carga, do monitor e histórico do Uptime Kuma, dos alertas de queda e recuperação e da configuração e resultado do JMeter.

Arquivos principais:

- `docker-compose.yml`: definição dos serviços e da rede.
- `quickpizza/Dockerfile`: construção da imagem da aplicação.
- `prometheus/prometheus.yml`: alvos e intervalo de coleta.
- `grafana/dashboards/`: definição exportada do dashboard.
- `.env.example`: exemplo das variáveis locais.
- `teste.jmx`: plano do JMeter.

Os dados do Grafana, do Prometheus e do Uptime Kuma devem ficar em volumes nomeados definidos no Compose. `docker compose down` para o ambiente sem apagar esses volumes.

## Encerrar o ambiente

```bash
docker compose down
```

## Segurança

Não versione `.env`, senhas, tokens ou webhooks. O `.env.example` deve conter apenas nomes de variáveis e valores de exemplo, sem segredos.
