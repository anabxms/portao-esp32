# Portão ESP32

Projeto com ESP32 (PlatformIO + Arduino framework): sensor ultrassônico mede a distância de um objeto e aciona um LED branco (próximo) ou amarelo (distante) de acordo com a leitura.

## Hardware
- ESP32
- Sensor ultrassônico (trigger no pino 4, echo no pino 5)
- LED branco (pino 19) e LED amarelo (pino 21)

## Rodando

```
pio run -t upload
pio device monitor
```

Lib usada: [`ericksimoes/Ultrasonic`](https://registry.platformio.org/libraries/ericksimoes/Ultrasonic).
