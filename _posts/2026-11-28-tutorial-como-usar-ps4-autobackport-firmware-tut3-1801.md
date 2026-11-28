---
layout: post
title: "Tutorial: Como usar o PS4 AutoBackport para compatibilizar jogos com firmwares antigos"
description: "Aprenda a modificar atualizações de jogos novos para funcionarem em firmwares como 5.05, 6.72 ou 9.00."
download: "https://github.com/RetroGame-0/PS4_Auto_Backport/releases"
date: 2026-11-28 18:01:29 -0300
categories: ps4 tutorial
---

Muitas vezes, jogos novos ou atualizações recentes exigem uma versão de firmware superior à que você possui no seu PS4 desbloqueado. O **PS4 AutoBackport** resolve esse problema modificando os binários e arquivos de configuração do jogo para que sejam aceitos por versões anteriores do sistema.

### Requisitos
* Computador com Windows 10 ou 11.
* Ferramenta **PS4 AutoBackport** baixada e extraída.
* O arquivo PKG da atualização do jogo (que você mesmo gerou a partir do seu backup original).
* As chaves (keys) do PS4 (geralmente incluídas na pasta do programa ou configuradas na primeira execução).

### Passo a Passo
1. **Abrir o Programa**: Execute o `PS4AutoBackport.exe` como administrador.
2. **Configurar Pastas**: No programa, aponte a pasta de entrada (**Input**) para onde está o seu PKG original e a pasta de saída (**Output**) para onde o novo arquivo será salvo.
3. **Selecionar Firmware Alvo**: No menu suspenso, escolha para qual firmware você deseja converter o jogo (ex: **5.05** para máxima compatibilidade).
4. **Processamento**: Clique no botão **Start**. O programa irá extrair o PKG, aplicar os patches de compatibilidade nos arquivos `.elf` e `.prx`, e remontar o pacote.
5. **Conclusão**: O processo pode demorar dependendo do tamanho do jogo e da velocidade do seu processador. Ao final, um novo arquivo PKG com o sufixo "Backported" será criado.
6. **Instalação**: Transfira este novo PKG para um drive USB e instale-o no seu PS4 via **Debug Settings > Game > Package Installer**.

### Avisos de Risco
* O backporting altera arquivos executáveis. Embora seguro para o console, alguns jogos podem apresentar bugs específicos ou tempos de carregamento alterados.
* Sempre instale primeiro o jogo base e depois a atualização modificada (backport).

### Solução de Problemas
* **Erro de Keys**: Se o programa fechar ou der erro de extração, verifique se o arquivo `ps4keys.txt` está na pasta correta.
* **O jogo fecha ao iniciar (Crash)**: Alguns jogos muito recentes utilizam funções de SDK que não podem ser revertidas. Nesses casos, a única solução é atualizar o console para o firmware 11.00 e usar o exploit correspondente.

## Download

[Baixar Tutorial: Como usar o PS4 AutoBackport para compatibilizar jogos com firmwares antigos (página oficial)](https://github.com/RetroGame-0/PS4_Auto_Backport/releases)

Fonte: <https://github.com/RetroGame-0/PS4_Auto_Backport>
