---
layout: post
title: "Tutorial: Como fazer backup (dump) de seus jogos originais com o GoldHEN Game Dumper"
description: "Transforme seus discos físicos ou jogos digitais em backups seguros no seu HD externo."
download: "https://github.com/SiSTR0/ps4-game-dumper/releases"
date: 2026-11-28 18:01:27 -0300
categories: ps4 tutorial
---

O **GoldHEN Game Dumper** é uma ferramenta essencial para quem deseja preservar sua biblioteca original. Ele permite copiar o conteúdo de um disco físico ou de um jogo digital instalado para um dispositivo USB externo, permitindo a posterior criação de arquivos fPKG.

### Requisitos
* PS4 com GoldHEN ativo.
* Dispositivo USB (HD Externo ou Pendrive) formatado em **exFAT** com espaço suficiente (jogos de PS4 podem variar de 10GB a 100GB+).
* O jogo original (mídia física no leitor ou digital já instalada no console).

### Passo a Passo
1. **Preparação**: Conecte o seu HD externo exFAT na porta USB do PS4.
2. **Configuração do Dumper**: Vá em **Configurações > GoldHEN** e procure pela opção **Game Dumper**.
3. **Modo de Cópia**: Selecione o modo de dump desejado. Geralmente, a opção **Dump Game Only** é a mais comum.
4. **Iniciar o Jogo**: Insira o disco (se for mídia física) e inicie o jogo normalmente.
5. **O Processo de Dump**: Assim que o jogo carregar o menu inicial, o GoldHEN detectará o jogo e começará a copiar os arquivos para o USB em segundo plano. Uma notificação aparecerá no canto superior esquerdo informando o início.
6. **Acompanhamento**: Você pode continuar no menu do jogo, mas não deve fechá-lo nem desligar o console. O progresso será exibido via notificações do sistema.
7. **Finalização**: Quando o processo terminar, uma notificação de conclusão aparecerá. O PS4 poderá ser configurado para desligar automaticamente após o término se essa opção estiver marcada nas configurações do dumper.
8. **Verificação**: Conecte o HD ao PC. Você verá uma pasta com o ID do jogo (ex: CUSAXXXXX) contendo todos os arquivos necessários.

### Avisos de Risco
* **Nunca** remova o dispositivo USB enquanto o dump estiver em andamento, pois isso pode corromper os arquivos e forçar a reinicialização do console.
* Certifique-se de que o console tenha ventilação adequada, pois o processo de dump exige uso intenso do HD e do processador.

### Solução de Problemas
* **O dump não começa**: Certifique-se de que o HD externo está em exFAT. O PS4 não reconhece NTFS para esta função.
* **Espaço insuficiente**: O dumper parará se o USB ficar cheio. Sempre use dispositivos com pelo menos 120GB de espaço livre para garantir.

## Download

[Baixar Tutorial: Como fazer backup (dump) de seus jogos originais com o GoldHEN Game Dumper (página oficial)](https://github.com/SiSTR0/ps4-game-dumper/releases)

Fonte: <https://github.com/SiSTR0/ps4-game-dumper>
