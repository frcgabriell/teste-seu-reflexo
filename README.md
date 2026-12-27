# Teste seu Reflexo

Jogo de tempo de reação feito para a bancada de Engenharia Elétrica da Unochapecó no Mundo das Profissões, em 19 de setembro de 2026.

**[Jogar agora](https://frcgabriell.github.io/teste-seu-reflexo/)** (precisa de teclado; no celular não funciona)

## Como jogar

1. Aperte **Espaço** para começar a rodada.
2. Espere aparecer **AGORA!**. A espera é sorteada, de 3 a 8 segundos.
3. Aperte sua tecla o mais rápido que conseguir: **Espaço** é o jogador 1 e **Enter** é o jogador 2.

Quem aperta antes da hora queima a largada e encerra a rodada. Os melhores tempos ficam no ranking, salvo no próprio navegador.

## O que aconteceu no evento

O plano era jogar com botões e LEDs ligados a um Arduino. No dia, a placa desconectou do notebook e não voltou. Para a bancada não parar, passei o jogo para o teclado ali mesmo, e foi assim que ele rodou.

Muita gente jogou, e teve quem fosse chamar os amigos. Essa versão está guardada na tag [`v1.0`](https://github.com/frcgabriell/teste-seu-reflexo/tree/v1.0).

O Arduino volta na versão 2.0.

## O que tem aqui

| Pasta | Conteúdo | Situação |
|---|---|---|
| `web/` | O jogo: uma página só, em HTML, CSS e JavaScript, sem biblioteca | Usado no evento |
| `arduino/` | Programa da placa, com botões e LEDs | Compila, mas ainda não rodou em uma placa |
| `cad/` | Peças da bancada em OpenSCAD e STL, e o esquema do circuito | Projeto para a versão com Arduino |

## Rodar no seu computador

```
cd web
python3 -m http.server 8000
```

Depois abra `http://localhost:8000`. Não precisa de internet.

## Ligação do Arduino (versão 2.0)

| Componente | Pino |
|---|---|
| LED do jogador 1, com resistor de 220 Ω | 8 |
| Botão do jogador 1 | 2 |
| LED do jogador 2, com resistor de 220 Ω | 9 |
| Botão do jogador 2 | 3 |
| Botão de começar | 6 |

A outra perna de cada botão vai no GND, porque o programa usa o pull-up interno da placa. A página atual não conversa com o Arduino; a última versão que fazia isso, por Web Serial, está no commit [`0584446`](https://github.com/frcgabriell/teste-seu-reflexo/tree/0584446).
