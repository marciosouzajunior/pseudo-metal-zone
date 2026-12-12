# Revisão V1.1 — acoplamento e montagem

Data: 2026-12-12.

## Alteração aplicada

C_OUTPUT_COUPLING continua com 1 µF, agora especificado como filme/poliéster ou bipolar. O estágio de clipping e o volume são referenciados a GND; não há tensão DC positiva garantida para justificar eletrolítico polarizado comum nessa posição. O símbolo já era Device:C, não polarizado; README, BOM e footprint antigo eram inconsistentes com essa escolha.

Mantido o footprint CP radial D5/P2mm da V1 e toda a geometria da placa. Conferir o espaço do capacitor escolhido e adaptar seus terminais com isolamento e fixação. Para filme, a marca + da serigrafia não determina orientação. Não é necessário cortar trilhas para essa substituição.

No esquema e na PCB, as redes antes e depois dos capacitores agora têm nomes diferentes: INPUT no jack e INPUT_BUFFER no buffer; VOL_WIPER no cursor do volume e OUTPUT no jack. A PCB já mantinha os capacitores fisicamente em série. A mudança corrige a lógica e elimina as duas solicitações indevidas de ligação através deles. Não acrescentar pontes nesses capacitores.

## Montagem e limites

- Montar obrigatoriamente o jumper JMP_9V_A → JMP_9V_B para alimentar o pino 8 do RC4558.
- Manter C_POWER_FILTER e C_VREF_FILTER de 100 µF, com positivo em +9V e VREF respectivamente e negativo em GND.
- Conferir alimentação, VREF e ausência de curto antes de inserir o CI, conforme README.
- Não houve ensaio de bancada da placa nesta revisão; as medições históricas não comprovam polarização ou vida útil do eletrolítico anterior.

## Evidências

O README e a BOM, inclusive no commit inicial 9f5eecc, especificavam 1 µF eletrolítico na saída. O esquema e o PDF usavam símbolo não polarizado. A revisão anterior não identificou essa inconsistência nem documentou a validação DC necessária.

O cobre do Gerber existente foi comparado com a exportação da PCB revisada por comandos de desenho e dimensões das aberturas. A geometria permanece igual; só os atributos de rede mudaram. Os Gerbers existentes não foram substituídos, preservando a referência da placa V1. Este documento não comprova qual arquivo foi usado na fabricação física.

O PDF do esquema foi regenerado com as redes corrigidas. Alguns designadores físicos da V1 continuam sem o sufixo 1 presente no esquema; isso é uma diferença anterior preservada, e a correspondência de pads foi conferida considerando essa diferença.

## Verificação da revisão

- Todos os pads elétricos da PCB conferidos contra a netlist revisada.
- Posições e dimensões dos pads, furos e segmentos de trilha preservadas; cobre do Gerber conferido sem alteração geométrica.
- DRC: dois avisos de serigrafia anteriores e uma conexão pendente, correspondente ao jumper obrigatório de alimentação. As duas solicitações indevidas através dos capacitores foram eliminadas.
- ERC: duas ocorrências anteriores de alimentação não declarada como acionada, sem novas ocorrências. Não equivale a ERC limpo.

A [Nichicon](https://www.nichicon.com/getmedia/d6d540b9-2d08-42e7-8d62-a4085f6e1fbd/applicationguidelines.pdf) recomenda evitar tensão reversa nos eletrolíticos polarizados e usar bipolar quando ela puder ocorrer.
