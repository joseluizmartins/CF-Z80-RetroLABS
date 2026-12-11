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

## Os computadores nacionais, em poucas palavras

Do fim dos anos 1970 ao começo dos anos 1990, a **reserva de mercado** limitou a importação de computadores no Brasil. Empresas nacionais como Prológica, Microdigital, Digitus, Dismac, Sysdata, Polymax e Ritas fizeram as suas versões de computadores estrangeiros conhecidos. Algumas eram licenciadas, muitas não, e quase todas traziam alguma coisa própria.

Por isso a lista abaixo tem nomes que um estrangeiro nunca ouviu, mas que por dentro são parentes próximos de máquinas famosas. A tabela mostra o equivalente estrangeiro de cada uma.

## Em quais máquinas funciona

**Situação:** ✅ funcionando, testada na máquina real · 🔜 a caminho (mesma família de uma testada) · 🧪 em desenvolvimento (funcionando em emulador, bancada a seguir) · 🔬 primeiros testes · 🕓 no futuro

### Família TRS-80

| Máquina | Fabricante | O que é | Situação |
| --- | --- | --- | --- |
| CP-300 | Prológica | Compatível com o TRS-80 Model III | ✅ |
| DGT-100 / DGT-1000 | Digitus | Compatível com o TRS-80 Model I | ✅ |
| CP-500 | Prológica | Compatível com o TRS-80 Model III, com monitor e drives embutidos | 🔜 |
| JR III Plus | Sysdata | Compatível com o TRS-80 | 🔜 |
| D-8000 | Dismac | Compatível com o TRS-80 Model I | 🔜 |
| TRS-80 Model I e Model III | Tandy / Radio Shack (EUA) | Os originais | 🔜 |

### Família Altos ACS8000

| Máquina | Fabricante | O que é | Situação |
| --- | --- | --- | --- |
| ACS8000-1, ACS8000-2, ACS8000-10 | Altos (EUA) | Os originais: computadores comerciais Z80 com CP/M | 🧪 |
| Poly 901 | Polymax | ACS8000-1 modificado, sem a controladora de disquete, feito para trabalhar numa rede MUX | 🧪 |
| Poly 201 DP | Polymax | Clone do ACS8000-2 | 🕓 |
| Altos 5-15 | Altos (EUA) | Máquina CP/M mais nova e compacta da Altos | 🧪 |

### Família Intertec SuperBrain

| Máquina | Fabricante | O que é | Situação |
| --- | --- | --- | --- |
| SuperBrain (QD 3.05 e 4.003) | Intertec (EUA) | O original: computador CP/M tudo-em-um | 🧪 |
| Sistema 600 | Prológica | Versão nacional do SuperBrain | 🧪 |
| Sistema 700 | Prológica | Também da família SuperBrain (aguardando a ROM ser encontrada) | 🕓 |

### Família Sinclair ZX81

| Máquina | Fabricante | O que é | Situação |
| --- | --- | --- | --- |
| Ringo R-470 | Ritas | Compatível com o ZX81, com recursos próprios | 🧪 |
| TK82C, TK83, TK85 | Microdigital | Compatíveis com o ZX81; o TK85 é o mais comum | 🕓 |
| CP-200 | Prológica | Compatível com o ZX81 | 🕓 |
| ZX81 / Timex Sinclair 1000 | Sinclair (Reino Unido) / Timex (EUA) | Os originais | 🕓 |

### Família Sinclair ZX Spectrum

| Máquina | Fabricante | O que é | Situação |
| --- | --- | --- | --- |
| TK-90X | Microdigital | Compatível com o ZX Spectrum 48K | 🔬 |
| TK-95 | Microdigital | Sucessor melhorado do TK-90X, também compatível com o Spectrum | 🕓 |
| ZX Spectrum 48K | Sinclair (Reino Unido) | O original | 🕓 |

Para receber a placa, a máquina precisa ter o Z80 num soquete, e não soldado direto na placa-mãe.

## Sistemas operacionais

Conforme a máquina, a placa dá boot pelo cartão com:
- **LDOS / LS-DOS**, na linha TRS-80, e **DIGIDOS**, o DOS da Digitus, nos DGT;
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
