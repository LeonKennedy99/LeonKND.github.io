---
layout: post
title: "Tutorial: Como usar o PPPwn_cpp para desbloquear o PS4 via Windows"
description: "Desbloqueie seu PS4 de forma mais rápida e leve usando a versão em C++ do exploit PPPwn."
download: "https://github.com/xfangfang/PPPwn_cpp/releases"
date: 2026-11-28 15:01:50 -0300
categories: ps4 tutorial
---

O **PPPwn_cpp** é uma reescrita em C++ do exploit PPPwn original (feito em Python). A principal vantagem desta versão é a velocidade de execução e a dispensa da instalação do ambiente Python no Windows, tornando o processo de jailbreak no firmware 11.00 muito mais estável e prático.

### Requisitos
*   **Console:** PS4 no firmware 9.00, 10.00, 10.01 ou 11.00.
*   **PC:** Computador com Windows e porta Ethernet (ou adaptador USB-Ethernet).
*   **Cabo:** Um cabo de rede LAN (Ethernet).
*   **Software:** Driver **Npcap** instalado no Windows (necessário para capturar pacotes de rede).
*   **Arquivos:** O executável do `pppwn_cpp` e os arquivos `stage1.bin` e `stage2.bin` correspondentes ao seu firmware.

### Passo a Passo
1.  **Preparação do PC:** Instale o **Npcap** no seu Windows. Durante a instalação, certifique-se de marcar a opção "Install Npcap in WinPcap API-compatible Mode".
2.  **Conexão Física:** Conecte o cabo de rede na porta LAN do PS4 e na porta do seu computador.
3.  **Configuração no PS4:**
    *   Vá em `Configurações` > `Rede` > `Configurar conexão à Internet`.
    *   Escolha `Usar cabo de rede LAN` > `Personalizado`.
    *   Em `Configurações de endereço IP`, selecione `PPPoE`.
    *   Digite qualquer coisa para o nome de usuário e senha (ex: `guest`).
    *   Mantenha o restante das opções (DNS, MTU, Proxy) como `Automático` ou `Não usar`.
    *   **Não** inicie o teste de conexão ainda.
4.  **Execução no Windows:** 
    *   Abra o prompt de comando (CMD) na pasta onde você extraiu o `pppwn.exe`.
    *   Use o comando: `pppwn.exe --interface "NomeDaSuaPlaca" --fw 1100 --stage1 stage1.bin --stage2 stage2.bin` (substitua o nome da interface e a versão do firmware conforme necessário).
5.  **Ativação:** No PS4, selecione `Testar conexão à Internet`. O programa no PC começará a enviar os pacotes.
6.  **Conclusão:** Se tudo der certo, você verá a mensagem "PPPwned" no console e o payload (como o GoldHEN) será carregado.

### Avisos de Risco
*   O exploit pode falhar nas primeiras tentativas ou causar o desligamento repentino do console (Kernel Panic). Se isso acontecer, retire o cabo, ligue o PS4 e tente novamente.
*   Certifique-se de estar exatamente no firmware 11.00 ou inferior.

### Solução de Problemas
*   **Erro de interface não encontrada:** Verifique o nome exato da sua placa de rede nas conexões de rede do Windows.
*   **Exploit travado em "Waiting for PADI":** Verifique se o cabo está bem conectado e se você selecionou PPPoE no PS4.

## Download

[Baixar Tutorial: Como usar o PPPwn_cpp para desbloquear o PS4 via Windows (página oficial)](https://github.com/xfangfang/PPPwn_cpp/releases)

Fonte: <https://github.com/xfangfang/PPPwn_cpp>
