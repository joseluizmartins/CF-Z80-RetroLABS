# CF-Z80 — RetroLABS

[English](README.md) · **Português**

**Um disco rígido de cartão CompactFlash para computadores Z80 antigos, que se instala no soquete do processador, sem modificar a máquina.**

JL Martins · Luiz Pacheco · 2026

---

## O que é

A CF-Z80 é uma pequena placa que entra no lugar do processador Z80 de um computador dos anos 1980. O Z80 original vai num soquete em cima da placa, e um cartão CompactFlash passa a fazer o papel de disco rígido.

Com ela, uma máquina sem drive (ou com drives cansados) ganha armazenamento rápido e confiável e pode dar boot do sistema operacional direto do cartão. As imagens de disquete dos jogos e programas cabem no cartão.

## Por que ela existe

Quem restaura computadores antigos no Brasil tem pouca opção de armazenamento moderno:

- As soluções importadas são caras e, em algumas máquinas, obrigam a trocar a ROM original.
- Outras placas conhecidas são raras por aqui, e algumas já saíram de linha.
- Disquetes e drives envelhecem, e as peças estão cada vez mais difíceis de achar.

A CF-Z80 nasceu para ser **acessível, feita com peças fáceis de encontrar, e respeitosa com a máquina original**.

## A filosofia: intervenção mínima e reversível

- **Nenhum fio soldado na placa-mãe.** A placa se encaixa no soquete do Z80.
- **A ROM original fica onde está.** A placa pode apresentar a sua própria ROM por cima da original enquanto está instalada, e a original continua intacta.
- **Para voltar ao original, basta tirar a placa** e devolver o Z80 ao soquete.
- Em algumas máquinas, a placa preserva até a tela de abertura de fábrica.

## CP/M onde antes não cabia

Outra ideia do projeto é levar o **CP/M** a máquinas que, para rodá-lo, precisariam de uma intervenção grande no hardware: expansão de memória, mudança no mapa de memória, modificações profundas na placa-mãe.

A **Rev D** foi criada para isso. Ela traz **memória RAM própria**, e assim a máquina ganha o espaço de que o CP/M precisa sem que se mexa nela. Vale a mesma regra de sempre: tirou a placa, a máquina volta a ser o que era.

## Em quais máquinas funciona

| Situação | Máquinas |
| --- | --- |
| **Funcionando, testada na máquina real** | Prológica CP-300 · Digitus DGT-100 / DGT-1000 |
| **A caminho** (mesma família das testadas) | TRS-80 Model I e Model III · Prológica CP-500 · Sysdata JR III Plus · Dismac D-8000 |
| **Em desenvolvimento** (funcionando em emulador) | Altos 5-15 · Polymax Poly 901 (versão nacional do Altos ACS8000) · Prológica Sistema 600 · Intertec SuperBrain · Ringo R-470 |
| **Primeiros testes** | Microdigital TK-90X (família ZX Spectrum) |
| **No futuro** | Família ZX81 · outros compatíveis com o ZX Spectrum · Prológica Sistema 700 · família Altos ACS8000 (ACS8000-1, ACS8000-2 e ACS8000-10) |

Para receber a placa, a máquina precisa ter o Z80 num soquete, e não soldado direto na placa-mãe.

## Sistemas operacionais

Conforme a máquina, a placa dá boot pelo cartão com:
- **LDOS / LS-DOS** e **DIGIDOS**, na linha TRS-80 e nos compatíveis nacionais;
- **CP/M**, nos Altos (família ACS8000 e 5-15), no Polymax e na família SuperBrain;
- e os programas de cada máquina, na linha Sinclair (ZX81 e Spectrum).

## Ferramentas

O projeto também disponibiliza:
- um **gerenciador de imagens** para montar e organizar o conteúdo do cartão no PC, inclusive a partir das imagens de disquete usadas no Gotek;
- um **navegador de arquivos no estilo do XTREE**, que roda na própria máquina, com uma versão para cada sistema operacional, para navegar pelas partições e pelos arquivos do cartão.

## Situação do projeto

O primeiro lote está sendo montado à mão. A placa principal já funciona na máquina real, e há versões menores para caber dentro do gabinete do TRS-80 e do Ringo. A Rev D, com RAM própria, está em desenvolvimento.

## Quem faz

**JL Martins** (José Luiz Martins) é técnico de eletrônica e especialista em restauração de hardware antigo, autor de *Manutenção em Sistemas Z80 — Teoria e Prática*. Trabalha sob o selo **RetroLABS**.

**Luiz Pacheco** é coautor do projeto.

---

*Este repositório apresenta o projeto. Os arquivos técnicos (esquemas, lógica e firmware) não estão publicados aqui.*

*Os nomes de produtos e marcas citados pertencem aos seus donos e servem apenas para indicar compatibilidade.*
