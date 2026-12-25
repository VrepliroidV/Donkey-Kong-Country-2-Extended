# Donkey Kong Country 2 Extended

Patch para **Donkey Kong Country 2: Diddy's Kong Quest** (Super Nintendo) que traz para o SNES o
chefe **Kerozene** e o **prólogo da história**, que só existiam na versão de Game Boy Advance. A
hack também tem **tradução para português do Brasil**, uma **tela de título nova**, inspirada na
versão beta do jogo, e uma cutscene nova com a fuga do K. Rool.

Hack feita por **VrepliroidV (Gabriel Calmon)**.

![Tela de título nova](images/titulo_aberto.png) ![Kerozene com as Kleevers](images/kerozene_kleevers.png)
![Fuga do K. Rool](images/krool_fuga.png) ![Cutscene da nave](images/cutscene_nave.png)

## Download

- [Donkey Kong Country 2 Extended.bps](https://github.com/VrepliroidV/Donkey-Kong-Country-2-Extended/raw/main/Donkey%20Kong%20Country%202%20Extended.bps) (recomendado)
- [Donkey Kong Country 2 Extended.ips](https://github.com/VrepliroidV/Donkey-Kong-Country-2-Extended/raw/main/Donkey%20Kong%20Country%202%20Extended.ips)
- [LEIAME - Donkey Kong Country 2 Extended.txt](https://github.com/VrepliroidV/Donkey-Kong-Country-2-Extended/raw/main/LEIAME%20-%20Donkey%20Kong%20Country%202%20Extended.txt)

Os dois patches dão a mesma ROM; use só um deles.

## Como aplicar

> **Atenção:** este patch **não funciona na ROM Rev 1 (v1.1)**; com ela, o jogo fica na tela preta.
> Use a primeira versão, a v1.0, sem "Rev 1" no nome e com CRC32 `006364DB`. Prefira o `.bps`, que
> confere a ROM antes de aplicar; o `.ips` não confere.

| | |
|---|---|
| ROM necessária | Donkey Kong Country 2 (USA) v1.0, original, sem header, 4 MB |
| CRC32 da ROM original | `006364DB` |
| CRC32 depois do patch | `D89E3895` (a ROM fica com 6 MB) |

1. Baixe o patch `Donkey Kong Country 2 Extended.bps` (recomendado) ou o
   `Donkey Kong Country 2 Extended.ips`.
2. Aplique na ROM original com um programa de patch, como o Floating IPS (Flips), o beat ou o
   ROM Patcher JS (no navegador).
3. Use sempre a ROM original sem modificações, nunca uma que já recebeu uma versão anterior do
   patch.

A ROM não está incluída neste repositório.

A hack foi testada no emulador Snes9x. Ainda não foi testada em console real. Como a ROM fica com
6 MB (ExHiROM), o emulador ou flashcart precisa aceitar esse formato.

## O que tem

### Tela de título nova

- O baú começa fechado, em uma cena escura, e depois abre, como na versão beta do jogo. As moedas
  de dentro são as da versão final.
- O letreiro antigo deu lugar à logo completa do Donkey Kong Country 2.

![Baú fechado](images/titulo_fechado.png) ![Baú aberto](images/titulo_aberto.png)

### Português do Brasil

- O francês foi substituído por **português do Brasil**: menus, nomes dos mundos e das fases,
  falas dos personagens, prólogo e créditos.
- O jogo começa em inglês. Para trocar, use a opção de idioma no canto de baixo, à direita, da tela
  de seleção de jogo.
- Alguns textos desenhados nos gráficos continuam em inglês, como o Game Over e as placas.
- O som já começa em **estéreo** (no original, começa em mono).

![Menu em português](images/menu_portugues.png)

### Luta contra o Kerozene

- O **Kerozene**, chefe da versão de Game Boy Advance, agora é enfrentado no SNES, com cores
  ajustadas para combinar com o castelo e a neblina do mapa no céu.
- Ele ataca com as Kleevers e com fogo, e dá para subir nos punhos dele.
- A fase Stronghold Showdown passa a se chamar **Kerozene Showdown** ("Duelo com Kerozene" em
  português).

![Kerozene cuspindo fogo](images/kerozene_fogo.png) ![A fase no mapa](images/kerozene_showdown.png)

### Prólogo da história

O prólogo do Game Boy Advance, refeito para o SNES com as cores corrigidas. Ele aparece ao começar
um jogo novo: o B avança o texto e o START pula a história.

![Cranky e Donkey Kong na praia](images/prologo_praia.png) ![A nave chega à ilha](images/prologo_nave.png)
![Donkey Kong capturado](images/prologo_cabine.png)

- A cabine da nave usa o cenário e os personagens do próprio Donkey Kong Country 2 de SNES.
- As músicas também são as do SNES: a do Funky's Flights na praia e a da nave do K. Rool da cabine
  até o fim.
- Os textos aparecem em inglês ou em português, conforme o idioma escolhido.

### Cutscene nova depois do Kerozene

- Com o Kerozene derrotado, a câmera mostra o K. Rool, que foge usando o jato do bacamarte.
- No mapa, a nave chega e o K. Rool sobe pela escada.
- Na muralha, os Kongs encontram o Donkey Kong amarrado, e ele é puxado para dentro da nave.
- De volta ao mapa, os Kongs já estão na entrada de The Flying Krock.

![K. Rool subindo para a nave](images/mapa_nave.png) ![Kongs em The Flying Krock](images/mapa_krock.png)

### Música de morte restaurada

A música de morte do K. Rool, que ficou sem uso na ROM original, volta a tocar quando os Kongs
morrem em K. Rool Duel e em Krocodile Kore.

## Termos de uso

- Esta hack é distribuída para uso pessoal, como patch BPS / IPS.
- **É proibido modificá-la** e **é proibido postar versões modificadas** dela em qualquer lugar
  (sites, fóruns, YouTube, redes sociais, outros repositórios), por menor que seja a mudança.
  Não há exceções.
- **É proibido reaproveitar o conteúdo dela** (código, gráficos, sons, telas, textos) em outros
  projetos.
- **É proibido vender**, de nenhuma forma (ROMs, cartuchos repro, coletâneas).
- Para divulgar, compartilhe o link desta página em vez de reenviar o patch.

## Sugestões e ajuda

Tem uma ideia ou quer ajudar em alguma coisa? Abra uma
[issue](https://github.com/VrepliroidV/Donkey-Kong-Country-2-Extended/issues) neste repositório com
a sua sugestão, em vez de modificar a hack (não envie versões modificadas nem pull requests). O
autor, Repliroid do Futuro, lê todas as issues: o que ele aproveitar entra na hack, com os devidos
créditos para quem sugeriu.

## Créditos

- Hack: VrepliroidV (Gabriel Calmon).
- Donkey Kong Country 2 (SNES e Game Boy Advance), incluindo o Kerozene, o prólogo, os gráficos, as
  músicas e os sons originais: Rare e Nintendo.
- Donkey Kong e todos os personagens pertencem à Nintendo. Este é um projeto de fã, gratuito e sem
  fins lucrativos, sem ligação com a Nintendo ou com a Rare.

## About (English)

Patch for **Donkey Kong Country 2: Diddy's Kong Quest** (Super Nintendo). It brings the **Kerozene**
boss fight and the **story prologue** from the Game Boy Advance version to the SNES. It also adds:

- a new title screen inspired by the beta version, with a chest that opens, and the full game logo;
- a **Brazilian Portuguese** translation, which replaces French (the game starts in English; the
  language option is on the file select screen);
- a new cutscene after the boss, with K. Rool's escape and his airship;
- K. Rool's unused death music, restored in K. Rool Duel and Krocodile Kore;
- stereo sound by default.

Stronghold Showdown is now called Kerozene Showdown.

> **Important:** this patch **does not work with the Rev 1 (v1.1) ROM**, which only gives a black
> screen. Use the first release, v1.0, without "Rev 1" in its name and with CRC32 `006364DB`. The BPS
> is the safer choice because it checks the ROM before patching; the IPS does not.

Apply the BPS (recommended) or the IPS to an unmodified, headerless Donkey Kong Country 2 (USA) v1.0
ROM (4 MB, CRC32 `006364DB`). The patched ROM is 6 MB, CRC32 `D89E3895`. Tested on Snes9x, not yet on
real hardware. The ROM is not included.

## Terms of use (English)

- This hack is shared for personal use, as a BPS / IPS patch.
- **Modifying it is forbidden**, and so is **posting modified versions** of it anywhere (websites,
  forums, YouTube, social media, other repositories), however small the change. There are no
  exceptions.
- **Reusing its content** (code, graphics, sounds, screens, texts) in other projects is
  forbidden.
- **Selling it is forbidden** in any form (ROMs, repro carts, bundles).
- To share it, please link to this page instead of re-uploading the patch.

## Suggestions and help (English)

Have an idea or want to help with something? Open an
[issue](https://github.com/VrepliroidV/Donkey-Kong-Country-2-Extended/issues) in this repository with
your suggestion instead of modifying the hack (do not send modified versions or pull requests). The
author, Repliroid do Futuro, reads every issue: what he uses goes into the hack, with proper credit
to whoever suggested it.
