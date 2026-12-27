![StentorSound](imagens/capa.png)

# StentorSound

**Toque sons no jogo ou na chamada pelo seu próprio microfone, sem cabo virtual.** Quem fala com você ouve a sua voz e os sons juntos, no Discord, no jogo ou em qualquer programa que use o microfone.

**[⬇ Baixar a versão mais recente](https://github.com/SdinizF/StentorSound-publish/releases/latest)** · Windows 11 (64 bits) · Português e inglês · [English below](#english)

## O que ele faz
- **Biblioteca de sons** com categorias, capas, favoritos e uma tecla para cada som.
- **Smart Play**: aperta o Push to talk do jogo por você enquanto o som toca.
- **Overlay**, **Chat Wheel** e **Soundboard**: escolha e toque os sons sem sair do jogo.
- **Escutar**: ouça o som só no seu fone antes de mandar.
- Volume igual entre os sons e tratamento da sua voz (ruído, reforço).

![Biblioteca de sons](imagens/biblioteca.png)

| Soundboard | Chat Wheel |
|---|---|
| ![Soundboard aberta sobre a tela](imagens/soundboard.png) | ![Chat Wheel](imagens/chat-wheel.png) |

*Telas do modo de demonstração, com sons de exemplo. O programa não vem com sons: você adiciona os seus.*

## Como usar
1. Baixe o **StentorSound.zip** e extraia a pasta `StentorSound` para onde quiser. Não há instalador.
2. Abra o `StentorSound.exe`. Um guia curto prepara o microfone, adiciona os seus sons e faz um teste.

Tudo fica nessa pasta: o programa, os ajustes e os seus sons (em `Bibliotecas`). A única parte fora dela é o motor de áudio, que o Windows exige instalado nele; por isso ele pede permissão uma vez por microfone.

**Atualizar:** o programa avisa quando há versão nova e se atualiza sozinho se você aceitar.
**Desinstalar:** abra o `Desinstalar.exe`. Ele tira o motor do Windows e pergunta se você quer manter ou apagar os seus sons.

## Onde foi testado
- **Windows 11**, com os programas em janelas normais.
- **Dota 2**, em **janela sem borda**.

Outros jogos e versões do Windows podem funcionar, mas não foram testados.

## Limitação: tela cheia exclusiva
**O overlay pode não aparecer em jogos em tela cheia exclusiva** (*fullscreen*). Nesse modo o jogo controla a tela sozinho e o Windows não mostra outras janelas por cima. Isso vale para tudo o que o programa desenha sobre o jogo: Navegadores, Overlay, Chat Wheel e Soundboard.

**Solução:** nas opções de vídeo do jogo, escolha **janela sem borda** (*borderless window*). O jogo continua ocupando a tela inteira.

## Bom saber
- O programa **não tem assinatura digital**, então o Windows pode avisar que não reconhece o editor. Baixe somente desta página. O código SHA-256 de cada arquivo aparece ao lado dele na versão publicada.
- Jogos com anti-cheat podem ignorar o Push to talk simulado do Smart Play. Teste numa partida privada e respeite as regras do jogo.
- Ele consulta esta página para saber se há versão nova (dá para desligar) e não envia os seus sons nem os seus dados.

## Problemas e sugestões
No programa: **Configurações → Ajuda e diagnóstico → Relatar um problema**. Você lê o relatório antes de enviar. Ou abra uma [Issue](https://github.com/SdinizF/StentorSound-publish/issues). Tudo o que é enviado aqui é público.

## Autoria e direitos autorais
Criado por **SDF**. © 2026 SDF. **Todos os direitos reservados.** O uso é gratuito, mas o código-fonte não é aberto. Sem autorização por escrito do autor, não é permitido copiar, clonar, modificar, descompilar, vender, republicar ou redistribuir o programa, nem usar o nome ou o ícone dele em outro produto.

Os sons que você adiciona são de sua responsabilidade: use só os que você tem direito de usar.

 Veja a [licença de uso](LICENSE.md). Para indicar o StentorSound, passe o endereço desta página.

---

## English

**Play sounds in your game or call through your own microphone, with no virtual cable.** People hear your voice and the sounds together, in Discord, in the game or in any program that uses the microphone.

**[⬇ Download the latest version](https://github.com/SdinizF/StentorSound-publish/releases/latest)** · Windows 11 (64-bit) · English and Portuguese

**What it does:** a sound library with categories, covers, favorites and a key for each sound; **Smart Play**, which presses the game's Push to talk for you while the sound plays; **Overlay**, **Chat Wheel** and **Soundboard** to pick sounds without leaving the game; **Listen**, to hear a sound only on your headphones; even volume between sounds and voice processing.

**How to use it:** download **StentorSound.zip**, extract the `StentorSound` folder anywhere (there is no installer) and open `StentorSound.exe`. Everything stays in that folder, including your sounds (in `Bibliotecas`). Only the audio engine is installed in Windows, which asks for permission once per microphone.

**Tested on:** Windows 11 with regular windows, and Dota 2 in borderless window. Other games and Windows versions may work but have not been tested.

**Limitation, exclusive fullscreen:** the overlay may not appear over games running in exclusive fullscreen, because the game takes over the screen and Windows does not draw other windows on top. This applies to the Navigators, Overlay, Chat Wheel and Soundboard. Choose **borderless window** in the game's video settings instead.

**Updating:** the program tells you about new versions and updates itself if you accept. **Uninstalling:** open `Desinstalar.exe`; it removes the engine from Windows and asks whether to keep or delete your sounds.

**Good to know:** the program is **not digitally signed**, so Windows may warn that it does not recognize the publisher. Download it only from this page; each file's SHA-256 is shown next to it in the release. Games with anti-cheat may ignore the simulated Push to talk. The program checks this page for new versions (you can turn that off) and does not send your sounds or data.

**Problems:** in the program, **Settings → Help and diagnostics → Report a problem**, or open an [Issue](https://github.com/SdinizF/StentorSound-publish/issues). Everything sent here is public.

**Copyright:** created by **SDF**. © 2026 SDF. **All rights reserved.** Free to use, but not open source. You are responsible for the sounds you add. Without written permission from the author, you may not copy, clone, modify, decompile, sell, republish or redistribute the program. See the [terms of use](LICENSE.md). To recommend StentorSound, share the address of this page.
