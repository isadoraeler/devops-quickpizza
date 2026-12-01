# QuickPizza: ambiente de observabilidade

Projeto final da disciplina **DevOps Tools**. O ambiente executa a aplicação QuickPizza em containers Docker e acompanha suas métricas e disponibilidade.

## Componentes

- **QuickPizza:** aplicação web.
- **cAdvisor:** coleta métricas dos containers.
- **Prometheus:** consulta e armazena as métricas a cada 15 segundos.
- **Grafana:** apresenta os indicadores no dashboard QuickPizza.
- **Uptime Kuma:** verifica se a aplicação responde por HTTP e registra mudanças de estado.
- **Discord:** recebe alertas de indisponibilidade e recuperação configurados no Uptime Kuma.
- **Apache JMeter:** gera requisições HTTP para o teste de carga.

## Pré-requisitos

- Docker Engine com o comando `docker compose`.
- Portas `3000`, `3001`, `3333`, `8080` e `9090` disponíveis.
- Para executar o teste de carga: Java 8 ou superior e Apache JMeter 5.6.3.

## Iniciar o ambiente

Execute os comandos a partir da raiz do repositório.

O Uptime Kuma usa o volume externo `monitoramento_kuma-dados`. Em uma instalação nova, crie o volume antes de iniciar os containers:

```bash
docker volume create monitoramento_kuma-dados
```

Se o volume já existir, o comando o mantém. Em outra máquina, o volume começa sem os monitores e o histórico da VM; configure o monitor pela interface do Uptime Kuma.

Crie o arquivo local de variáveis e inicie os serviços:

```bash
cp .env.example .env
docker compose config
docker compose up -d --build
docker compose ps
```

O arquivo `.env` é local e não deve ser enviado ao Git. Sem ele, o Compose usa os valores padrão definidos no projeto.

Confira se a aplicação responde:

```bash
curl -i http://localhost:3333/health
```

A resposta esperada é HTTP `200`.

## Endereços dos serviços

| Serviço | Endereço | Uso |
|---|---|---|
| QuickPizza | http://localhost:3333 | Aplicação |
| Grafana | http://localhost:3000 | Dashboard |
| Prometheus | http://localhost:9090 | Métricas e alvos de coleta |
| cAdvisor | http://localhost:8080 | Métricas dos containers |
| Uptime Kuma | http://localhost:3001 | Monitor HTTP e histórico |

## Configurar o Grafana

Em uma instalação nova:

1. Entre no Grafana. No primeiro acesso, altere a senha padrão.
2. Abra **Connections → Data sources** e adicione **Prometheus**.
3. Informe `http://prometheus:9090` como URL do servidor.
4. Salve e teste a conexão.
5. Importe o JSON do dashboard em `grafana/dashboards/`.

O Grafana usa o nome `prometheus` porque os serviços se comunicam pela rede Docker.

## Métricas do dashboard

O cAdvisor coleta métricas dos containers. O Prometheus consulta o cAdvisor e armazena os dados; o Grafana consulta o Prometheus para gerar os painéis.

O dashboard apresenta:

- **CPU:** taxa de uso do processador pelo container.
- **Memória RAM:** memória de trabalho utilizada.
- **Rede:** bytes recebidos (**Entrada**) e transmitidos (**Saída**) por segundo.
- **Atividade:** o painel usa `time() - container_last_seen`. O valor representa o tempo desde a última observação do cAdvisor, não o tempo total de execução do container.

O arquivo `prometheus/prometheus.yml` define a coleta a cada 15 segundos e os alvos do Prometheus e do cAdvisor. Para conferir o estado dos alvos, abra http://localhost:9090/targets e verifique se aparecem como **UP**.

## Configurar o monitor e os alertas

No Uptime Kuma, crie um monitor do tipo **HTTP(s)** com os seguintes dados:

| Campo | Valor |
|---|---|
| Apelido | QuickPizza Health |
| URL | `http://quickpizza:3333/health` |
| Intervalo | 20 segundos |

Use `quickpizza` como host porque esse é o nome do serviço na rede Docker. Dentro de um container, `localhost` aponta para o próprio container.

Configure a integração com o Discord na área de notificações do Uptime Kuma e associe-a ao monitor. O webhook é secreto e não deve aparecer no README, nos arquivos versionados ou nas capturas.

## Cenários de disponibilidade

### Indisponibilidade

```bash
docker compose stop quickpizza
```

Aguarde o Uptime Kuma identificar a falha. Confira a mudança de estado, o registro no histórico e o alerta no Discord.

### Recuperação

```bash
docker compose start quickpizza
```

Aguarde o Uptime Kuma reconhecer a resposta HTTP `200`. Confira a mudança de estado, o histórico e o alerta de recuperação no Discord.

## Teste de carga com Apache JMeter

O plano `teste.jmx` configura:

- 150 usuários virtuais (threads).
- Ramp-up de 60 segundos.
- 10 repetições por usuário, totalizando 1.500 requisições.
- Requisição `GET /health` para `localhost:3333`.

Para executar o teste em modo de linha de comando:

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

O comando salva o arquivo JTL e o relatório HTML na pasta criada dentro de `$HOME`. O relatório HTML incluído no repositório está em `relatorio_html/index.html` e foi gerado a partir de `resultado_ok.jtl`.

### Resultados do relatório HTML incluído

A execução registrada ocorreu em **30/11/2026, das 20:56 às 20:57**:

| Medida | Resultado |
|---|---:|
| Requisições | 1.500 |
| Falhas HTTP | 0 (0%) |
| Tempo médio | 9,76 ms |
| Mediana | 2 ms |
| p90 | 28 ms |
| p95 | 40 ms |
| p99 | 100 ms |
| Máximo | 159 ms |
| Vazão média | 25,26 requisições/s |

Todas as requisições concluíram sem falha. A mediana de 2 ms mostra que pelo menos metade das respostas foi rápida; os percentis e o máximo mostram que algumas respostas demoraram mais. O teste foi feito contra `/health`, um endpoint leve, então os resultados não representam o custo de todas as funcionalidades da aplicação.

A captura do Grafana mostra outra janela, aproximadamente entre 21:10 e 22:05, com um pico perto de 21:58. Ela parece corresponder a uma execução posterior ao relatório HTML acima. Os resultados de execuções diferentes não devem ser apresentados como se fossem do mesmo teste. Para correlacionar um único teste, incluam o JTL e o relatório HTML da execução mostrada no Grafana, ou capturem o Grafana no intervalo da execução de `resultado_ok.jtl`.

## Evidências

As capturas e os relatórios estão organizados nestes locais:

```text
screenshots/
├── grafana/
├── kuma/
└── discord/

evidencias-devops-relatorio/
relatorio_html/
resultado_ok.jtl
teste.jmx
```

As evidências incluem o dashboard do Grafana, o monitor do Uptime Kuma em queda e recuperação, as notificações do Discord e o relatório do JMeter. O arquivo `teste.jmx` registra a configuração do plano.

## Arquivos principais

- `docker-compose.yml`: serviços, rede e volumes.
- `quickpizza/Dockerfile`: construção da imagem da aplicação.
- `prometheus/prometheus.yml`: alvos e intervalo de coleta.
- `grafana/dashboards/`: dashboard exportado.
- `.env.example`: exemplo das variáveis locais, sem segredos.
- `teste.jmx`: plano do Apache JMeter.
- `resultado_ok.jtl`: resultados usados no relatório HTML.
- `relatorio_html/index.html`: relatório HTML do JMeter.

## Encerrar o ambiente

```bash
docker compose down
```

Esse comando encerra os containers, mas mantém os volumes nomeados. Evite remover os volumes se quiser preservar os dados do Prometheus, Grafana e Uptime Kuma.

## Segurança

Não versione `.env`, senhas, tokens ou webhooks. O `.env.example` deve conter apenas nomes de variáveis e valores de exemplo. Revise as capturas antes de adicioná-las ao Git.
