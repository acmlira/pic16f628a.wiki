> # _Piscando dois LEDs_
> _Praticamente um "Hello World!" 2_

![Diagrama do circuito](https://i.imgur.com/q8YUGbQ.png?2)

## O que nós queremos?

Veja:

![Sinal de saída no pino RB6](https://i.imgur.com/TWL6z5L.png?1)

O botão deve trabalhar como um **on/off**. Os timers não devem salvar o contexto antes do evento. Requisitos:

 - Sinal azul: 0.5 *Hz*
 - Sinal vermelho: 0.25 *Hz*
 - Usar interrupção externa, e dos timers 0 e 1

## Código (HIGHLIGHTS)

Veja o código [aqui](https://github.com/acmlira/pic16f628a/blob/master/Examples/Blinking%20two%20LEDs/blinking_two_leds.asm)