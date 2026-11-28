---
layout: post
title: "Tutorial: Como usar o PPPwn com ESP32-S3 para Autodesbloqueio"
description: "Aprenda a configurar o microcontrolador ESP32-S3 para automatizar o jailbreak 11.00."
download: ""
date: 2026-11-28 15:01:06 -0300
categories: ps4 tutorial
---

Com o avanço do exploit **PPPwn**, o uso de microcontroladores tornou-se a forma mais prática de desbloquear o PS4 no firmware 11.00 sem precisar de um PC ou celular. O **ESP32-S3** é um dos dispositivos mais recomendados devido ao seu baixo custo e suporte a USB nativo.

### Pré-requisitos:
- Um módulo ESP32-S3 (com porta USB).
- Cabo Ethernet e adaptador USB para Ethernet (se o módulo não tiver porta RJ45).
- Firmware específico do projeto PPPwn-ESP32.

### Passo a Passo:
1.  **Flash do Firmware:** Utilize a ferramenta *ESP32 Flash Download Tool* para gravar o binário do PPPwn no seu dispositivo.
2.  **Conexão:** Conecte o ESP32 ao PS4 via cabo Ethernet (usando os adaptadores necessários).
3.  **Configuração no PS4:** Vá em Configurações > Rede > Configurar conexão à internet. Escolha 'Cabo de Rede (LAN)' e selecione 'Personalizado'. Em PPPoE, coloque qualquer nome e senha.
4.  **Execução:** O ESP32 detectará a tentativa de conexão e iniciará o ataque automaticamente. O processo leva entre 1 a 3 minutos para injetar o GoldHEN.

Este método é permanente no hardware; basta ligar o PS4 e o dispositivo fará o trabalho sempre que o console for iniciado.

Fonte: <https://github.com/p0033/PPPWN-ESP32-S3>
