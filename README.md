# Placa com nRF52840

Placa de circuito impresso para o microcontrolador nRF52840, com antena impressa e ligação SWD para programação. Desenhada em KiCad.

![Vista 3D da placa](imagens/placa-3d.png)

## Características

| | |
|---|---|
| Microcontrolador | nRF52840-QIAA (aQFN-73) |
| Dimensões | 50 × 40 mm, duas camadas |
| Alimentação | 3,3 V |
| Cristais | 32 MHz e 32,768 kHz |
| Antena | Impressa na placa |
| Programação | SWD, conector de 5 pinos (VDD, SWDIO, SWDCLK, RESET, GND) |

O maior desafio foi levar as pistas até aos terminais do microcontrolador e manter o plano de massa contínuo, sem ilhas de cobre isoladas.

## Pastas

- `kicad/`: esquema e placa editáveis
- `docs/`: esquema em PDF
- `fabrico/`: Gerbers, furação, posição dos componentes e lista de materiais

## Estado

Projeto académico de desenho. Este repositório não inclui resultados de fabrico nem de testes. Antes de a mandar fabricar, é preciso validar a parte de radiofrequência e a adaptação da antena.

## Autores

Echarme Kaya e Daizi Monteiro. Sistemas Embebidos, Licenciatura em Engenharia Eletrotécnica e das Telecomunicações, EST, Castelo Branco, 2026/2027.
