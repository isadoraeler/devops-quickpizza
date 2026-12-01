# QuickPizza: ambiente de observabilidade

Projeto final da disciplina **DevOps Tools**. O ambiente executa a aplicação QuickPizza em containers Docker e acompanha seu consumo de recursos e disponibilidade.

## Componentes

- **QuickPizza:** aplicação web monitorada.
- **cAdvisor:** coleta métricas dos containers.
- **Prometheus:** consulta e armazena as métricas a cada 15 segundos.
- **Grafana:** apresenta os indicadores em um dashboard.
- **Uptime Kuma:** verifica a disponibilidade HTTP da aplicação e registra as mudanças de estado.
- **Discord:** recebe alertas de indisponibilidade e recuperação configurados no Uptime Kuma.
- **Apache JMeter:** gera requisições HTTP para o teste de carga.

## Pré-requisitos

- Docker Engine com o comando `docker compose`.
- Portas `3000`, `3001`, `3333`, `8080` e `9090` disponíveis.
- Para executar o teste de carga: Java 8 ou superior e Apache JMeter 5.6.3.

## Iniciar o ambiente

Execute os comandos a partir da raiz do repositório.

O Uptime Kuma usa um volume Docker externo. Em uma instalação nova, crie esse volume antes de iniciar os serviços:

```bash
docker volume create monitoramento_kuma-dados
```

Se o volume já existir, o comando o mantém. Em outra máquina, ele começa vazio; será necessário configurar novamente o monitor e as notificações do Uptime Kuma.

Crie o arquivo local de variáveis e inicie os serviços:

```bash
cp .env.example .env
docker compose config
docker compose up -d --build
docker compose ps
```

O arquivo `.env` é local e não deve ser enviado ao Git. O Compose utiliza os valores padrão definidos no projeto quando o arquivo não existe.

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

1. Acesse o Grafana e configure a senha da conta.
2. Abra **Connections → Data sources** e adicione **Prometheus**.
3. Informe `http://prometheus:9090` como URL do servidor.
4. Salve e teste a conexão.
5. Importe o arquivo JSON localizado em `grafana/dashboards/`.

O endereço `prometheus:9090` funciona porque os serviços se comunicam pela rede Docker usando o nome do serviço.

## Dashboard e métricas

O cAdvisor coleta as métricas dos containers. O Prometheus consulta o cAdvisor e armazena os dados; o Grafana consulta o Prometheus para exibi-los.

O dashboard **QuickPizza - Monitoramento** apresenta:

- **CPU:** taxa de uso do processador pelo container QuickPizza.
- **Memória RAM:** memória de trabalho utilizada pelo container.
- **Tráfego de rede:** bytes recebidos (**Entrada**) e transmitidos (**Saída**) por segundo.
- **Atividade:** tempo desde a última observação do container pelo cAdvisor. Esse indicador não representa o tempo total de execução do container.

A captura atual do dashboard está em `screenshots/grafana/grafana4.png`. No painel de rede, as duas séries estão identificadas como **Entrada** e **Saída**.

![Dashboard do Grafana com CPU, memória, rede e atividade da QuickPizza](screenshots/grafana/grafana4.png)

Na captura, a CPU apresenta um pico curto; a memória varia e permanece muito abaixo do limite configurado de 2 GB. O gráfico de rede mostra picos nas duas direções. O painel de atividade exibe o tempo desde a última observação do cAdvisor.

O arquivo `prometheus/prometheus.yml` define a coleta a cada 15 segundos e os alvos do Prometheus e do cAdvisor. Para conferir o estado dos alvos, acesse http://localhost:9090/targets e verifique se aparecem como **UP**.

## Configurar o monitor e as notificações

No Uptime Kuma, crie um monitor do tipo **HTTP(s)**:

| Campo | Valor |
|---|---|
| Apelido | QuickPizza Health |
| URL | `http://quickpizza:3333/health` |
| Intervalo | 20 segundos |

Use `quickpizza` como nome do host porque esse é o nome do serviço na rede Docker. Dentro de um container, `localhost` aponta para o próprio container.

Configure a integração com o Discord na área de notificações do Uptime Kuma e associe-a ao monitor. Confirme o funcionamento dos alertas de queda e recuperação. O webhook é secreto: não o inclua no README, em arquivos versionados ou em capturas de tela.

## Cenários de disponibilidade

### Indisponibilidade

Pare a aplicação:

```bash
docker compose stop quickpizza
```

Aguarde o Uptime Kuma identificar a falha. Confira a mudança de estado, o evento no histórico e o alerta de indisponibilidade no Discord.

### Recuperação

Inicie novamente a aplicação:

```bash
docker compose start quickpizza
```

Aguarde o Uptime Kuma reconhecer a resposta HTTP `200`. Confira a recuperação no monitor, o histórico e a notificação no Discord.

## Teste de carga com Apache JMeter

O plano `teste.jmx` configura:

- 150 usuários virtuais (threads).
- Ramp-up de 60 segundos.
- 10 repetições por usuário, totalizando 1.500 requisições.
- Requisição `GET /health` para `localhost:3333`.

Para executar o teste em modo de linha de comando, a partir da raiz do projeto:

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

O comando salva os resultados JTL e o relatório HTML na pasta criada dentro de `$HOME`. O relatório HTML incluído no repositório está em `relatorio_html/index.html` e foi gerado a partir de `resultado_ok.jtl`.

### Resultados do relatório JMeter incluído

A execução registrada ocorreu em **30/11/2026, entre 20h56 e 20h57**:

| Medida | Resultado |
|---|---:|
| Requisições | 1.500 |
| Falhas HTTP | 0 (0%) |
| Tempo médio | 9,76 ms |
| Mediana | 2 ms |
| Percentil 90 (p90) | 28 ms |
| Percentil 95 (p95) | 40 ms |
| Percentil 99 (p99) | 100 ms |
| Tempo máximo | 159 ms |
| Vazão média | 25,26 requisições/s |

Todas as requisições dessa execução foram concluídas sem falha. A mediana de 2 ms indica que pelo menos metade das respostas foi rápida; os percentis e o máximo mostram que algumas demoraram mais. O teste consultou `/health`, um endpoint leve, então esses resultados não representam o custo de todas as funcionalidades da aplicação.

**Nota sobre a correlação dos gráficos:** a captura atual do Grafana mostra o intervalo aproximado entre 21h10 e 22h05, com um pico perto de 21h58. O relatório JMeter incluído corresponde a uma execução anterior, entre 20h56 e 20h57. Portanto, a captura demonstra os indicadores no Grafana, mas não deve ser descrita como sendo da mesma execução do relatório JMeter.

## Evidências

As capturas de tela estão organizadas em:

```text
screenshots/
├── grafana/
├── kuma/
└── discord/
```

O relatório e os arquivos do teste estão em:

```text
evidencias-devops-relatorio/
relatorio_html/
resultado_ok.jtl
teste.jmx
```

O PDF com as evidências está em `evidencias-devops-relatorio/devops-quickpizza-relatorio.pdf`. Revise as imagens para garantir que não exponham o webhook ou outros dados secretos.

## Arquivos principais

- `docker-compose.yml`: serviços, rede e volumes.
- `quickpizza/Dockerfile`: construção da imagem da aplicação.
- `prometheus/prometheus.yml`: alvos e intervalo de coleta.
- `grafana/dashboards/`: arquivo JSON do dashboard.
- `.env.example`: modelo das variáveis locais, sem segredos.
- `teste.jmx`: plano de teste do Apache JMeter.
- `resultado_ok.jtl`: resultados usados no relatório HTML.
- `relatorio_html/index.html`: relatório HTML do JMeter.

## Encerrar o ambiente

```bash
docker compose down
```

Esse comando encerra os containers, mas mantém os volumes nomeados. Não use `docker compose down -v` se quiser preservar os dados do Prometheus, Grafana e Uptime Kuma.

## Segurança

Não versione `.env`, senhas, tokens ou webhooks. O `.env.example` deve conter apenas nomes de variáveis e valores de exemplo. Antes de enviar capturas ao Git, confira se nenhum segredo está visível.
