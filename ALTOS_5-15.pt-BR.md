# CF-Z80 no Altos 5-15

[English](ALTOS_5-15.md) · **Português** · [Voltar à página principal](README.pt-BR.md)

**Situação: ✅ funcionando na máquina real (20 de dezembro de 2026).** O CP/M 2.2 dá boot pelo cartão CompactFlash, e o drive de disquete continua lá.

---

## O que você ganha

- **CP/M 2.2 (62K) com boot pelo cartão CompactFlash**: quatro drives de 8 MB, **A: a D:**.
- **A abertura original da Altos.** O MONITOR 7.02 da própria máquina aparece primeiro, como sempre, e depois o CP/M carrega do cartão em vez do disquete.
- **O drive de disquete continua funcionando** como drive **E:**. Na nossa bancada ele é um Gotek, então passar programas entre as imagens de disquete e o cartão é um único comando `PIP`, por exemplo `PIP A:=E:*.*`.
- **Nenhuma modificação na máquina.** Tirou a placa e devolveu o Z80, o 5-15 volta a ser o de fábrica. Há também uma chave que deixa a placa transparente, e o 5-15 dá boot pelo disquete como sempre, sem tirar nada.

## Como funciona (resumo)

A CF-Z80 entra no soquete do Z80 e leva o Z80 em cima dela. Ela acrescenta só três coisas:

| Na placa | O que faz |
| --- | --- |
| Uma interface de cartão CompactFlash | O cartão vira o disco rígido |
| Um chip de flash, a "ROM sombra" | Ao ligar, responde no lugar da EPROM de boot, roda o mesmo código do MONITOR 7.02 e depois carrega o CP/M do cartão |
| Um pequeno chip de lógica programável (CPLD) | Faz a ligação entre tudo e sai do caminho quando não é necessário |

Todo o resto é o hardware do próprio Altos:

| | Na CF-Z80? | Quem faz |
| --- | --- | --- |
| RAM | Não | A RAM do próprio Altos (os quatro bancos) |
| Portas seriais (console, impressora) | Não | Os controladores seriais do próprio Altos |
| Disquete | Não | A controladora de disquete e a DMA do próprio Altos, comandadas do mesmo jeito que a BIOS original da Altos faz |
| ROM de boot | Cópia sombra na flash | A EPROM original do MONITOR 7.02 fica no soquete. Assim que o CP/M começa, a máquina desliga a ROM de boot, e a ROM sombra sai junto |

Ou seja: não é um computador novo dentro do Altos. É o próprio Altos, com um disco rígido acrescentado pelo soquete do processador.

## O próximo: OASIS 5.6 (funcionando no nosso emulador)

**Situação: 🧪 roda no nosso emulador do 5-15, falta o teste na máquina real (24 de dezembro de 2026).**

O OASIS, o sistema multiusuário que também vinha no 5-15, agora dá boot pelo mesmo cartão CompactFlash. O cartão guarda os dois sistemas: uma posição das chaves da placa escolhe o CP/M, outra escolhe o OASIS.

- **O drive S do OASIS é o cartão**: o "OASIS 5.6 Boot Disk for Altos 5-15AD" original, com os programas e as contas.
- **O drive A do OASIS é o disquete de verdade**, no segundo drive do 5-15, como no sistema original. Copiar arquivos entre o cartão e um disquete é um `COPYFILE`.
- O OASIS original fica como era. Só a rotina de disquete foi trocada, para que o drive S vá para o cartão.

Estas telas vêm do nosso emulador, rodando a mesma flash e a mesma imagem de cartão que vão para a máquina real:

| | |
| --- | --- |
| ![Boot pela CF-Z80](images/altos515_oasis_1_boot_placa.png) | ![OASIS carregado do cartão, logon](images/altos515_oasis_2_logon.png) |
| Boot pelo MONITOR 7.02 original, depois o OASIS carrega do cartão | O OASIS 5.6 sobe e aceita o logon |
| ![FILELIST mostra S e A](images/altos515_oasis_3_filelist.png) | ![LIST de um arquivo no disquete](images/altos515_oasis_4_list_disquete.png) |
| `FILELIST`: o mesmo arquivo no drive S (cartão) e no drive A (disquete) | `LIST` de um arquivo lido do disquete |

## O que aprendemos no caminho

- **O 5-15 é exigente com a memória enquanto a ROM de boot está ligada.** O monitor original nunca lê a memória baixa antes de desligar a ROM de boot. O nosso primeiro código de boot lia, e a máquina ficava muda. A versão final dá boot pelo próprio monitor original e guarda a sua área de trabalho na parte da memória que está sempre disponível.
- **O adaptador do cartão precisa de alimentação própria.** Sem ela o cartão não responde.
- **O formato de disquete da Altos** (80 trilhas, 2 lados, 9 setores de 512 bytes, 720 KB) foi lido direto de uma imagem de um disco real do CP/M 2.20 da Altos, e o driver de disquete segue passo a passo a BIOS original da Altos.

## Próximos passos

- **Uma nova revisão da placa**, que cabe muito melhor na placa-mãe do 5-15.
- **O cartão CF no painel traseiro**: a **abertura de expansão JY** vai receber o cartão, para trocar de cartão sem abrir a máquina.
- **O segundo drive de disquete** como F: no CP/M (achamos como o 5-15 o seleciona trabalhando no OASIS).
- **O OASIS na máquina real** (já roda no emulador, veja acima).

## Por que isso importa para nós

Por meses não achamos uma controladora de disco rígido para este 5-15, e a demonstração do nosso sistema comercial em COBOL (RETROLABS ACME) no último evento de retrocomputação teve de rodar só com disquetes. Agora não mais.

---

*JL Martins · Luiz Pacheco · RetroLABS · 2026*

*Esta página apresenta o projeto. Os arquivos técnicos (esquemas, lógica e firmware) não estão publicados aqui. Altos, CP/M, OASIS e outros nomes pertencem aos seus donos e servem apenas para indicar compatibilidade.*
