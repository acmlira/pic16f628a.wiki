If you don't speak portuguese, all information in this spot can be found compiled  [here](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf).

> # _Set de instruções_
> _Todas as informações aqui estão compiladas no datasheet do microcontrolador e podem ser encontradas  [aqui](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf)._

## Tabela de instruções

| Mnemônico | Descrição | Ciclos de máquina | Flag no **STATUS** |
|--|--|--|--|
| ADDWF	f, d | d = W + f | 1 | C, DC, Z |
| ANDWF f, d | d = AND f com W | 1 | Z |
| CLRF f | f = B'00000000' | 1 | Z |
| CLRW | W = B'00000000' | 1 | Z |
| COMF f, d | Inverte os bits de f | 1 | Z |
| DECF f, d| d = f - 1 | 1 | Z |
| DECFSZ f, d| if((d = f - 1) == 0){pula uma linha} | 1(2) | Nenhum |
| INCF f, d | d = f + 1 | 1 | Z |
| INCFSZ f, d | if((d = f + 1) == 0){pula uma linha} | 1(2) | Nenhum |
| IORWF f, d | d = OR f com W | 1 | Z |
| MOVF f, d | d = f | 1 | Z |
| MOVWF | F = W | 1 | Nenhum |
| NOP | Consome 1 ciclo de máquina | 1 | Nenhum |
| RLF f, d | d = a rotação dos bits de f para esquerda | 1 | C |
| RRF f, d | d = a rotação dos bits de f para direita | 1 | C |

![](https://i.imgur.com/xolJ4AK.png)