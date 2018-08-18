All information can be found [here](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf)

> # _Divisão de memória_
> _Todas as informações podem ser encontradas no [datasheet](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf)_

## Memória de programa
PIC16F628A tem um contador de programa (**PC**) de 13-bit e é capaz de endereçar um espaço de memória de 8K x 14. O diagrama a seguir contém o mapa de memória e a pilha do contador de programa:

![](https://imgur.com/Ldhkysg.png) 

**Observação**: aqui prestamos atenção nos vetores de Reset e de Interrupção

## Memória de dados

A memória deste microcontrolador, é divida em 4 bancos:

![](https://imgur.com/dgXCaJz.png) 

**Observação**: apenas 2 bancos são utilizados (0 e 1) os outros dois são apenas espelhamentos
