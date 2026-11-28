# ESP32 · Monitoramento e Alerta de Superaquecimento com MQTT

Projeto final da disciplina **Sistemas em Tempo Real e Embarcados** (Ciência da Computação, CEUB).

O sistema embarcado simula o monitoramento de temperatura de ambientes críticos, como salas de servidores e laboratórios. Ele executa tarefas periódicas, aciona atuadores quando a temperatura passa do limite e se comunica com a nuvem por **MQTT sobre TLS**, enviando telemetria e recebendo comandos remotos.

▶️ **Simule no navegador:** [projeto no Wokwi](https://wokwi.com/projects/465743652297720833)

## Arquitetura

```text
 ┌──────────────┐  telemetria / alerta / status   ┌──────────────────┐
 │    ESP32     │ ──────────────────────────────▶ │  Broker MQTT     │
 │ sensor (sim) │                                 │  HiveMQ Cloud    │
 │ LED + buzzer │ ◀────────────────────────────── │  (TLS, 8883)     │
 └──────────────┘            comando              └──────────────────┘
```

**Hardware (simulado no Wokwi):** ESP32 DevKit C v4, LED com resistor (GPIO 2) e buzzer (GPIO 15).

## Escalonamento das tarefas

O `loop()` funciona como um executivo cíclico sem bloqueio, baseado em `millis()`, sem `delay()`:

| Tarefa | Período | O que faz |
|---|---|---|
| Controle | 100 ms | Compara a temperatura com o limite e aciona LED e buzzer |
| Sensor | 500 ms | Atualiza temperatura e umidade simuladas |
| Log local | 1 s | Escreve o estado do sistema no monitor serial |
| Telemetria | 2 s | Publica as leituras em JSON e, se houver alarme, um alerta |
| Reconexão MQTT | 5 s | Tenta reconectar ao broker quando a conexão cai |

## Tópicos MQTT

Prefixo: `ceub/str-embarcados/turma-a/grupo07/esp32-01/`

| Tópico | Direção | Exemplo de payload |
|---|---|---|
| `telemetria` | ESP32 → broker | `{"temperatura":31.5,"umidade":62.3,"limite":30.0,"alarme":true,"timestamp_ms":48000}` |
| `alerta` | ESP32 → broker | `{"alerta":"temperatura_alta"}` |
| `status` | ESP32 → broker | `{"status":"online"}` |
| `comando` | broker → ESP32 | `{"led":"on"}`, `{"led":"off"}`, `{"limite":35}` |

Pelo tópico `comando` dá para ligar ou desligar o LED remotamente e **alterar o limite de temperatura em tempo real**.

## Como executar

1. Abra o [projeto no Wokwi](https://wokwi.com/projects/465743652297720833), ou importe `sketch.ino`, `diagram.json` e `libraries.txt` em um projeto novo.
2. Configure o broker e as credenciais MQTT no início do `sketch.ino`.
3. Inicie a simulação e acompanhe o monitor serial.
4. Em um cliente MQTT (HiveMQ Web Client ou MQTT Explorer), assine `.../telemetria` e publique em `.../comando`.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `sketch.ino` | Firmware do ESP32 |
| `diagram.json` | Circuito do Wokwi |
| `libraries.txt` | Dependências (PubSubClient) |
| `SISTEMAS EMBARCADOS_ MQTT.pdf` | Relatório completo do projeto |
