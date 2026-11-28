---
layout: post
title: "Tutorial: Como converter jogos de PS1 para PKG com o PS-Classics-fPKG-Builder"
description: "Transforme seus discos de PlayStation 1 em aplicativos instaláveis para rodar nativamente no PS4."
download: "https://github.com/SvenGDK/PS-Classics-fPKG-Builder/releases"
date: 2026-11-28 15:01:50 -0300
categories: ps4 tutorial
---

O **PS-Classics-fPKG-Builder** é uma ferramenta desenvolvida pelo dev SvenGDK que permite converter imagens de jogos de PS1 (e também PS2/PSP) para o formato PKG. Esses arquivos podem ser instalados em qualquer PS4 desbloqueado, aproveitando o emulador oficial interno da Sony.

### Requisitos
*   **Console:** PS4 desbloqueado com GoldHEN ou similar.
*   **PC:** Windows (testado no Windows 10/11).
*   **Arquivos do Jogo:** Imagem do jogo em formato `.BIN` (PS1).
*   **Imagens:** Um ícone (512x512) e um fundo (1920x1080) em formato PNG ou JPG.

### Passo a Passo
1.  **Preparação:** Abra o programa `PS-Classics-fPKG-Builder.exe` no PC.
2.  **Seleção do Jogo:** Clique no botão de seleção de arquivo e localize o seu arquivo `.BIN` do PS1.
3.  **Configuração de Metadados:**
    *   O programa tentará detectar o **Title ID** automaticamente. Se não detectar, você precisará inserir manualmente (ex: SLUS-01234).
    *   Insira o nome do jogo que aparecerá no menu do PS4.
4.  **Customização Visual:** Adicione o ícone (Icon) e a imagem de fundo (Background) nos campos indicados.
5.  **Ajustes do Emulador:** Na aba de configurações, você pode escolher presets de emulação. Para iniciantes, o padrão costuma funcionar bem.
6.  **Criação do PKG:** Clique em `Create fPKG`. Escolha a pasta de destino e aguarde o processo terminar.
7.  **Instalação:** Copie o arquivo `.pkg` gerado para um pendrive formatado em exFAT. No PS4, vá em `Settings` > `GoldHEN` > `Debug Settings` > `Package Installer` e instale o jogo.

### Avisos de Risco
*   Nem todos os jogos de PS1 são 100% compatíveis com o emulador oficial do PS4. Alguns podem apresentar bugs gráficos ou de áudio.
*   Jogos com múltiplas faixas de áudio (CDDA) podem precisar de arquivos `.cue` corretamente configurados para que a música funcione.

### Solução de Problemas
*   **O PKG não instala:** Verifique se o seu PS4 está realmente com o HEN ativado.
*   **Tela preta ao iniciar:** Tente recriar o PKG usando um Title ID diferente ou verifique a integridade da imagem `.BIN` original.

## Download

[Baixar Tutorial: Como converter jogos de PS1 para PKG com o PS-Classics-fPKG-Builder (página oficial)](https://github.com/SvenGDK/PS-Classics-fPKG-Builder/releases)

Fonte: <https://www.psx-place.com/threads/ps-classics-fpkg-builder-easily-create-ps1-ps2-psp-fpkgs-for-ps4-ps5.44521/>
