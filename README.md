# ATM-1018 — Internet Terminal da Asia Total

Documentação aberta de um computador brasileiro praticamente desconhecido: o **ATM-1018**, o "Internet Terminal" da **Asia Total** (asiatotal.net / asiatotal.com.br).

> **English summary:** The ATM-1018 is a low-cost keyboard-shaped internet computer that was supposed to be distributed in Brazil in the dial-up era, sponsored by companies whose logos appear on its 10 quick-access hotkeys. Families would subscribe to an internet service and receive the computer. It apparently never reached the public in any significant numbers, and almost no information about it exists online. I found a lot of ~20 units, all with low serial numbers, and I am documenting the machine here. If you know anything about it — especially the audio driver — please open an issue!

## O que era esse computador?

O ATM-1018 **não é um computador industrial**. É um computador doméstico de baixo custo, feito para famílias de baixa renda acessarem a internet na época da internet discada.

O modelo de negócio era o seguinte: a família assinava um serviço de internet e recebia o computador, patrocinado pelas empresas cujos logotipos aparecem nos **10 botões de acesso rápido** (hotkeys) no canto da máquina:

- iG
- Brasil Telecom
- FIAT
- Submarino
- Unibanco
- Patagon
- Pão de Açúcar
- CAIXA
- Itaú Seguros
- (e o logotipo da própria Asia Total)

Lembro de ter visto propaganda dele por volta de **2004**. Um amigo encontrou um lote à venda na internet, reconheci a máquina e comprei o lote inteiro: cerca de **20 unidades**, todas com numeração de série baixa (as unidades fotografadas aqui são a **nº 34** e a **nº 103**; outra unidade do lote é a nº 70).

Não encontrei fotos nem informações sobre ele na internet. A distribuição seria no Brasil, e há informações de que ele também iria para o **México, Rússia e outros países** — o manual que acompanha a máquina é trilíngue (português, espanhol e inglês), o que reforça essa ideia — mas não encontrei propaganda de nenhum outro país.

## Especificações (do manual e da máquina)

- **Formato:** computador inteiro dentro de uma carcaça em forma de teclado, plástico translúcido branco, estilo iMac da época
- **Processador/placa:** AMD Geode GX1-233 com chipset NSC/Geode CS5530A
- **Super I/O:** National Semiconductor PC97317 (PC97317-IBW/VUL)
- **Memória RAM:** 32 MB SDRAM PC-100 (expansível até 128 MB, segundo o manual)
- **Memória flash:** 16 MB (expansível até 64 MB, segundo o manual)
- **Sistema operacional original:** Windows CE 3.0 (em inglês), com Internet Explorer e Office
- **Modem:** interno 56K V.90, com suporte a ADSL/ISDN
- **Rede:** Ethernet (LAN)
- **Vídeo:** VGA (monitor), saída de vídeo composto (TV) e S-Video — o codificador de TV é um CH7006
- **Áudio:** saída de som estéreo e entrada de microfone (ver "O problema do driver de som" abaixo)
- **Portas:** impressora (paralela), serial/smart card, LAN, linha telefônica, monitor VGA, microfone, saída de som, S-Video, vídeo composto, fonte 12V DC, USB e conector de floppy
- **Teclado e mouse:** PS/2 (o mouse original é translúcido azul, de bolinha)
- **Extras:** 10 hotkeys dos patrocinadores, indicador LCD, selo "Microsoft Windows Powered"
- **Fonte:** 12V DC, 2.0A (modelo INDA FSP024-1ADA21)
- **Fabricação:** Made in Taiwan. O prefixo MAC da placa aponta para a Pan-International como OEM

## O problema do driver de som

O maior mistério da máquina: **não consigo encontrar o driver de áudio**. Sem ele, não consigo fazer o som funcionar no Windows 95, e nenhuma busca na internet retornou qualquer driver, manual de serviço ou documentação técnica da placa.

**Se você sabe de alguma coisa — driver, manual, propaganda, ou se você RECEBEU um desses na época — por favor abra uma issue neste repositório ou comente nos vídeos.** Qualquer informação ajuda a reconstruir essa história.

Enquanto o driver não aparece, a minha solução foi montar uma **Covox na porta paralela (LPT1/378h)** e escrever software para ela. Projetos de código aberto que nasceram nessa máquina:

- [FCE Ultra com som Covox](https://github.com/virbickas/fceu-covox) — emulador de Nintendinho para MS-DOS
- [Covox36](https://github.com/virbickas/covox36-mame) — MAME 0.36 para MS-DOS com som Covox
- [Menu do Nintendinho](https://github.com/virbickas/menu-nes-retrotrecos) — menu estilo cracktro para os emuladores

Com isso a maquininha roda MS-DOS puro, emuladores e jogos com som pela Covox.

## Vídeos

- [ATM-1018: o computador que o Brasil nunca viu — Internet Terminal da Asia Total](https://www.youtube.com/watch?v=u_vYsR9Kbkg) (18:30) — a máquina por fora e por dentro, Windows CE, a placa, a Covox e jogos rodando
- [Abrindo um ATM-1018 novo na caixa](https://www.youtube.com/watch?v=_xUiOTD8bpQ) (6:07) — unboxing de uma unidade nova

## O que saiu na época

- Matéria da Folha de S.Paulo: https://www1.folha.uol.com.br/folha/informatica/ult124u19314.shtml
- Site da Asia Total arquivado no Wayback Machine: https://web.archive.org/web/20070501000000/http://www.asiatotal.net/

## Fotos

A pasta [`fotos/`](fotos/) tem fotos em alta resolução da máquina, da caixa, do manual trilíngue, do mouse, da fonte e da placa-mãe — incluindo os chips identificados (Geode GX1/CS5530A, Super I/O PC97317) e as etiquetas de série.

## O que vem a seguir

- Mais fotos em alta resolução e documentação da placa
- Dump da BIOS (já feito, a publicar)
- Continuar a busca pelo driver de som e por qualquer documentação oficial

---

*Documentação mantida por Thyago Virbickas (Lord Virbickas), da [RETROTrecos](https://retrotrecos.lojaintegrada.com.br) — computadores antigos e impressão 3D. "Não importa o que vc tem, mas sim o que os outros não tem!"*
