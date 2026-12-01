# QuickPizza: ambiente de observabilidade

Projeto da disciplina **DevOps Tools**. O ambiente executa a aplicação QuickPizza em containers e acompanha seu uso de recursos e disponibilidade.

## Componentes

- **QuickPizza:** aplicação web, acessível na porta 3333.
- **cAdvisor:** coleta métricas dos containers.
- **Prometheus:** consulta e armazena métricas a cada 15 segundos.
- **Grafana:** apresenta os indicadores em um dashboard.
- **Uptime Kuma:** verifica se a QuickPizza responde por HTTP e mantém o histórico.
- **Discord:** recebe os avisos de indisponibilidade e recuperação configurados no Uptime Kuma.
- **Apache JMeter:** gera requisições para o teste de carga.

## Pré-requisitos

- Docker Engine com o comando `docker compose`.
- Portas `3000`, `3001`, `3333`, `8080` e `9090` livres.
- Para executar o teste de carga: Java 8 ou superior e Apache JMeter 5.6.3.

## Iniciar o ambiente

Execute os comandos a partir da raiz do repositório.

O Uptime Kuma usa o volume externo `monitoramento_kuma-dados`. Crie-o antes da primeira inicialização:

```bash
docker volume create monitoramento_kuma-dados
```

Esse comando preserva o volume se ele já existir. Em uma instalação nova, o Kuma iniciará sem os monitores e o histórico da outra máquina; configure o monitor novamente pela interface.

Crie o arquivo local de variáveis e inicie os serviços:

```bash
cp .env.example .env
docker compose config
docker compose up -d --build
docker compose ps
```

O `.env` é local e não deve ser enviado ao Git. Se não houver um `.env`, o Compose usará os valores padrão definidos nos arquivos do projeto.

Confira se a aplicação responde:

```bash
curl -i http://localhost:3333/health
```

A resposta esperada é HTTP `200`.

## Acessar os serviços

| Serviço | Endereço | Uso |
|---|---|---|
| QuickPizza | http://localhost:3333 | Aplicação |
| Grafana | http://localhost:3000 | Dashboard |
| Prometheus | http://localhost:9090 | Métricas e alvos de coleta |
| cAdvisor | http://localhost:8080 | Métricas dos containers |
| Uptime Kuma | http://localhost:3001 | Monitor HTTP e histórico |

## Configurar o Grafana

Em uma instalação nova, entre no Grafana e configure a fonte de dados Prometheus:

1. Abra **Connections → Data sources** e adicione **Prometheus**.
2. Em **Prometheus server URL**, informe `http://prometheus:9090`.
3. Salve e teste a conexão.
4. Importe o arquivo JSON do dashboard que está em `grafana/dashboards/`.

A URL da fonte de dados usa o nome `prometheus` porque o Grafana acessa o Prometheus pela rede Docker. No primeiro acesso, troque a senha padrão do Grafana.

## Métricas e dashboard

O cAdvisor coleta as métricas dos containers. O Prometheus consulta o cAdvisor e armazena os dados; o Grafana usa essas séries para desenhar o dashboard.

O dashboard QuickPizza contém painéis para:

- **CPU:** taxa de uso do processador pelo container.
- **Memória RAM:** memória de trabalho usada pelo container.
- **Rede:** bytes recebidos (**Entrada**) e transmitidos (**Saída**) por segundo.
- **Atividade:** tempo de execução do container conforme a métrica configurada no painel.

As consultas de rede são separadas: `container_network_receive_bytes_total` representa entrada e `container_network_transmit_bytes_total` representa saída. Se o container reiniciar, o tempo de atividade volta a contar a partir do novo início.

Para conferir a coleta, abra http://localhost:9090/targets e verifique se os alvos configurados estão como **UP**.

## Configurar o monitor e as notificações

Na interface do Uptime Kuma, crie um monitor do tipo **HTTP(s)** com estes dados:

| Campo | Valor |
|---|---|
| Apelido | QuickPizza Health |
| URL | `http://quickpizza:3333/health` |
| Intervalo | 20 segundos |

O endereço `quickpizza` é o nome do serviço na rede Docker. Não use `localhost` nessa URL: dentro do container, `localhost` apontaria para o próprio Kuma.

Configure a integração com Discord na área de notificações do Uptime Kuma e associe-a ao monitor. O webhook é secreto: não o inclua neste README, no repositório ou em capturas de tela.

## Executar os cenários de disponibilidade

### Indisponibilidade

```bash
docker compose stop quickpizza
```

Aguarde o Uptime Kuma detectar a falha. Confira a mudança de estado, o evento no histórico e o alerta no Discord.

### Recuperação

```bash
docker compose start quickpizza
```

Aguarde o Uptime Kuma detectar a resposta HTTP `200`. Confira o retorno ao estado ligado, o registro no histórico e o aviso de recuperação no Discord.

## Executar o teste de carga

O plano `teste.jmx` usa 150 usuários virtuais, 10 requisições por usuário e consulta o endpoint `/health`. A execução deve ser feita em modo de linha de comando.

A partir da raiz do repositório:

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

Durante a execução, acompanhe CPU, memória e rede no Grafana. O comando salva os resultados JTL e o relatório HTML na pasta criada dentro de `$HOME`.

Em uma execução registrada em **30/11/2026**, o teste concluiu 1.500 requisições, sem erros HTTP. O tempo médio foi de 5 ms, o máximo de 538 ms e a vazão aproximada de 25,1 requisições por segundo. Esses resultados correspondem ao padrão de carga e ao endpoint `/health` utilizados nessa execução; não representam necessariamente uma jornada completa pela aplicação.

## Evidências

Organize as capturas no repositório, sem exibir senhas ou o webhook:

```text
screenshots/
├── grafana/
├── uptime-kuma/
├── discord/
└── jmeter/
```

Inclua:

- Dashboard do Grafana durante o teste de carga.
- Monitor e histórico do Uptime Kuma durante a indisponibilidade e a recuperação.
- Alertas de queda e recuperação recebidos no Discord.
- Plano e resultado do teste do JMeter.

## Arquivos principais

- `docker-compose.yml`: serviços, rede e volumes.
- `quickpizza/Dockerfile`: construção da imagem da aplicação.
- `prometheus/prometheus.yml`: alvos e intervalo de coleta.
- `grafana/dashboards/`: dashboard exportado do Grafana.
- `.env.example`: exemplo de variáveis locais, sem segredos.
- `teste.jmx`: plano de teste do JMeter.

O Prometheus, Grafana e Uptime Kuma armazenam dados em volumes Docker. O comando `docker compose down` encerra os serviços, mas mantém os volumes. Evite remover os volumes se quiser preservar os dados.

## Encerrar o ambiente

```bash
docker compose down
```

## Segurança

Não versione `.env`, senhas, tokens ou webhooks. O `.env.example` deve conter apenas valores de exemplo. Revise as capturas antes de adicioná-las ao Git.
