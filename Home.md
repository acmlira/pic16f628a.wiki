Welcome to the **PIC16F68A repo Wiki**! If you don't speak portuguese, all information in this spot can be found compiled [here](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf).

> _Bem vindo a **Wiki do repo PIC16F628A**! Todas as informações aqui estão compiladas no datasheet do microcontrolador e podem ser encontradas [aqui](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf)._

# O que você vai encontrar aqui?

Praticamente você vai encontrar 3 coisas aqui:

## 1. Instruções

Aqui você vai encontrar detalhes sobre o [_set_ de instruções](https://github.com/acmlira/pic16f628a/wiki/Instruction-Set) do PIC16F628A e um [boilerplate](https://github.com/acmlira/pic16f628a/wiki/Boilerplate)(padrão) em linguagem **assembly**.

## 2. Hardware

Aqui você pode encontrar diversos detalhes sobre a [divisão de memória](https://github.com/acmlira/pic16f628a/wiki/Memory-division) do nosso micro. Os registradores de função especial ([SFR](https://github.com/acmlira/pic16f628a/wiki/SFR)) e as portas ([I/O](https://github.com/acmlira/pic16f628a/wiki/In-and-Out)) de entrada e saída. Além disso, tu pode consultar o [datasheet](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf) para entender o funcionamento dos **periféricos**.

## 3. Códigos de exemplo

- [Piscando um LED](https://github.com/acmlira/pic16f628a/wiki/Blinking-an-LED): um programa bem básico sobre como piscar um LED em uma frequência fixa que pode ser alterada com a interrupção externa
- [Piscando dois LEDs](https://github.com/acmlira/pic16f628a/wiki/Blinking-two-LEDs): aqui dois LEDs piscam com frequências diferentes e param ter estado lógico (LOW) ao pressionar um botão
- [Comunicação USART](https://github.com/acmlira/pic16f628a/wiki/USART-communication): um exemplo que trabalha todo o módulo serial do micro
