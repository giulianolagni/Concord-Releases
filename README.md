<div align="center">

# Concord

**Voz, tela em 60 fps e cinema com os amigos, num app leve pro Windows.**

[![Versão](https://img.shields.io/github/v/release/giulianolagni/Concord-Releases?label=Vers%C3%A3o&color=2ea043&style=for-the-badge)](https://github.com/giulianolagni/Concord-Releases/releases/latest)
[![Windows 10 / 11 (64-bit)](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-b34646?style=for-the-badge)](https://github.com/giulianolagni/Concord-Releases/releases/latest)

### [⬇️ Baixar a última versão](https://github.com/giulianolagni/Concord-Releases/releases/latest)

</div>

---

## O que é

- 🎙️ **Voz em grupo em alta qualidade** — Opus estéreo, supressão de ruído RNNoise e volume individual por pessoa.
- 🖥️ **Compartilhamento de tela até 1440p / 60 fps** — com modo turbo na placa de vídeo (NVENC, AMF, QuickSync).
- 🎬 **Modo Cinema** — assista junto, com as câmeras dos amigos no canto do vídeo.
- 🎵 **Música e diversão na sala** — Spotify, bot de música do YouTube, quadro branco e atividades em grupo.
- 🚫 **Sem conta, sem cadastro e sem anúncio.**

## Como instalar

Baixe o instalador do seu sistema na [última release](https://github.com/giulianolagni/Concord-Releases/releases/latest):

- **Windows:** `Concord-Setup-<versão>.exe` (instala apenas para o seu usuário, sem pedir administrador). Como o instalador não tem assinatura paga, o Windows pode mostrar *"O Windows protegeu o computador"*: clique em **Mais informações > Executar assim mesmo**. Na primeira chamada, clique em **Permitir** se o Firewall do Windows perguntar.
- **macOS:** arquivo `.dmg`. Como não é notarizado, na primeira vez clique com o botão direito no app e escolha **Abrir** (depois confirme em **Abrir**).
- **Linux:** `.AppImage` (dê permissão de execução e rode) ou `.deb` para distribuições baseadas em Debian/Ubuntu.

## Entrar pelo celular

- No **Servidor próprio**, abra `http://<endereço-do-servidor>/mobile` no navegador do celular para entrar na call e no chat. Em **Entrar pelo celular** no app, você encontra o link e um **QR Code** para escanear.
- Dá para instalar o cliente como app (PWA) pela opção **Adicionar à tela inicial**.
- No modo **Grupo online**, o cliente também pode ser aberto pela URL pública do cliente web, mostrada no mesmo modal.

## Como funciona

- Voz e vídeo vão direto de PC para PC (P2P), sem passar por servidor central.
- O código do grupo funciona como senha: basta criar um grupo ou colar o código dos amigos.
- Atualizações automáticas leves dentro do próprio app.

## Requisitos e dúvidas rápidas

- **Sistema:** Windows 10 ou 11 (64-bit), macOS e Linux (64-bit).
- **"Sem conexão direta" para algum amigo?** A operadora está bloqueando P2P direto — basta configurar um servidor TURN gratuito em **Configurações > Conexão**.
