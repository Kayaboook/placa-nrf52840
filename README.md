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

O que era pedido está em [docs/enunciado.md](docs/enunciado.md). Este era o exercício opcional do trabalho, e a antena também era opcional: decidimos fazer os dois.

## Como foi feito

**1. Esquema.** O circuito junta o nRF52840, os condensadores de desacoplamento, os dois cristais, o conector de alimentação e o de programação SWD.

![Esquema elétrico](imagens/esquema.png)

**2. Disposição.** Os condensadores ficaram à volta do microcontrolador e a antena junto ao bordo de cima, com um furo de fixação em cada canto.

**3. Pistas e massa.** Foi a parte mais difícil. Os terminais do microcontrolador estão muito próximos, e foi preciso ajustar pistas e zonas de cobre para não deixar ilhas isoladas e manter o terminal central ligado à massa. Usámos as duas camadas e vias para as ligar.

![Pistas nas duas camadas](imagens/pistas.png)

**4. Fabrico.** Exportámos os Gerbers, a furação com e sem metalização, a lista de materiais e a posição dos componentes.

## Pastas

- `kicad/`: esquema e placa editáveis
- `docs/`: esquema em PDF
- `fabrico/`: Gerbers, furação, posição dos componentes e lista de materiais

## Estado

Projeto académico de desenho. Este repositório não inclui resultados de fabrico nem de testes. Antes de a mandar fabricar, é preciso validar a parte de radiofrequência e a adaptação da antena.

## Autores

Echarme Kaya e Daizi Monteiro. Sistemas Embebidos, Licenciatura em Engenharia Eletrotécnica e das Telecomunicações, EST, Castelo Branco, 2026/2027.
