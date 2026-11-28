---
layout: post
title: "Tutorial: Como instalar Linux no PS4 (Firmware 11.00) via PPPwn"
description: "Transforme seu PlayStation 4 em um computador completo instalando distros Linux no FW 11.00."
download: "https://ps4linux.com/downloads/"
date: 2026-11-28 15:01:51 -0300
categories: ps4 tutorial
---

Com o advento do exploit PPPwn, agora é possível rodar distribuições Linux como Ubuntu, Fedora e PSXITArch no firmware 11.00. Isso permite usar o PS4 para navegar na web, usar ferramentas de escritório e até rodar jogos de PC via Steam (com limitações).

### Requisitos
*   **Console:** PS4 no firmware 11.00 desbloqueado via PPPwn.
*   **Armazenamento:** Pendrive ou SSD USB 3.0 de pelo menos 16GB (recomendado 64GB+ para melhor performance).
*   **Arquivos Necessários:**
    *   `bzImage` (Kernel específico para o seu modelo de PS4).
    *   `initramfs.cpio.gz`.
    *   Imagem da distro Linux escolhida (arquivo `.tar.xz`).
    *   **Payload do Linux:** Arquivo `.bin` para carregar o Linux via PPPwn.

### Passo a Passo
1.  **Preparação do USB:** Formate seu dispositivo USB em **FAT32**. 
2.  **Cópia de Arquivos:** Copie o `bzImage` e o `initramfs.cpio.gz` para a raiz do USB. Renomeie a imagem da distro para `ps4linux.tar.xz` e coloque-a também na raiz.
3.  **Configuração do Exploit:** No seu carregador de PPPwn (como o PPPwn_cpp ou PPPwnUI), substitua o `stage2.bin` ou o payload padrão pelo **Linux Loader Payload** específico para firmware 11.00.
4.  **Boot Inicial:** Insira o USB no PS4 e execute o exploit PPPwn pelo PC.
5.  **Interface de Instalação:** O console deve reiniciar em uma tela preta com letras brancas (Rescue Shell). Se você estiver instalando pela primeira vez, digite `install-ps4linux` e aperte Enter.
6.  **Aguarde:** O sistema irá formatar a partição Linux no USB e extrair os arquivos. Isso pode levar de 5 a 20 minutos dependendo da velocidade do seu drive.
7.  **Finalização:** Após a instalação, o PS4 reiniciará na interface gráfica do Linux.

### Avisos de Risco
*   O processo não afeta o sistema original (Orbis OS) do PS4, pois tudo roda a partir do USB. No entanto, o uso intenso de Linux pode aquecer o console; monitore as temperaturas.
*   **Nunca** remova o USB enquanto o Linux estiver rodando para evitar corrompimento de dados.

### Solução de Problemas
*   **Não passa dos 'pinguins':** O kernel selecionado (`bzImage`) pode não ser compatível com o seu Southbridge (Baikal, Belize, etc). Tente uma versão diferente do kernel.
*   **Erro de montagem de unidade:** Verifique se o seu USB está formatado corretamente em FAT32 para o boot inicial.

## Download

[Baixar Tutorial: Como instalar Linux no PS4 (Firmware 11.00) via PPPwn (página oficial)](https://ps4linux.com/downloads/)

Fonte: <https://ps4linux.com/ps4-linux-documentation-how-to-install-load/>
