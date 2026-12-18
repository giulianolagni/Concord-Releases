<div align="center">

# Concord

**Voz, tela em 60 fps e cinema com os amigos, num app leve para Windows, macOS e Linux.**

[![Versão](https://img.shields.io/github/v/release/giulianolagni/Concord-Releases?label=Vers%C3%A3o&color=2ea043&style=for-the-badge)](https://github.com/giulianolagni/Concord-Releases/releases/latest)
[![Windows 10 / 11 (64-bit)](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-b34646?style=for-the-badge)](https://github.com/giulianolagni/Concord-Releases/releases/latest)
[![macOS (Apple Silicon / Intel)](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-555555?style=for-the-badge)](https://github.com/giulianolagni/Concord-Releases/releases/latest)
[![Linux (64-bit)](https://img.shields.io/badge/Linux-64--bit-555555?style=for-the-badge)](https://github.com/giulianolagni/Concord-Releases/releases/latest)

### [⬇️ Baixar a última versão](https://github.com/giulianolagni/Concord-Releases/releases/latest)

</div>

---

## O que é

- 🎙️ **Voz em grupo em alta qualidade** — Opus estéreo, supressão de ruído RNNoise e volume individual por pessoa.
- 🖥️ **Compartilhamento de tela até 1440p / 60 fps** — com modo turbo na placa de vídeo (NVENC, AMF, QuickSync).
- 🎬 **Modo Cinema** — assista junto, com as câmeras dos amigos no canto do vídeo.
- 🎵 **Música e diversão na sala** — Spotify, bot de música do YouTube, quadro branco e atividades em grupo.
- 🚫 **Sem conta, sem cadastro e sem anúncio.**

## Qual arquivo baixar?

Todos os arquivos ficam na [última release](https://github.com/giulianolagni/Concord-Releases/releases/latest).

| Sistema | Arquivo | Observação |
| --- | --- | --- |
| Windows | `Concord-Setup-*.exe` | Instalador para Windows 10/11 (64-bit) |
| macOS (Apple Silicon, M1–M4) | `Concord-*-arm64.dmg` | Macs com chip da Apple |
| macOS (Intel) | `Concord-*-x64.dmg` | Macs com processador Intel |
| Linux (universal) | `Concord-*-x86_64.AppImage` | Funciona na maioria das distribuições (64-bit) |
| Linux (Debian/Ubuntu) | `Concord-*-amd64.deb` | Para instalar com o gerenciador de pacotes |
| Celular | Navegador / PWA | Não há instalador: veja [Entrar pelo celular](#entrar-pelo-celular) |

## Como instalar

### Windows

1. Baixe o `Concord-Setup-*.exe` e execute.
2. A instalação é só para o seu usuário, sem pedir administrador.
3. Como o instalador não tem assinatura paga, o Windows pode mostrar *"O Windows protegeu o computador"*: clique em **Mais informações > Executar assim mesmo**.
4. Na primeira chamada, clique em **Permitir** se o Firewall do Windows perguntar.

### macOS

1. Baixe o `.dmg` correspondente ao seu Mac (`arm64` para Apple Silicon, `x64` para Intel).
2. Como o app não é notarizado, na primeira vez clique com o botão direito no Concord e escolha **Abrir** (depois confirme em **Abrir**).

### Linux

- **AppImage:** dê permissão de execução e rode:
  ```sh
  chmod +x Concord-*-x86_64.AppImage
  ./Concord-*-x86_64.AppImage
  ```
- **Debian/Ubuntu (.deb):** instale pelo terminal:
  ```sh
  sudo apt install ./Concord-*-amd64.deb
  ```

### Celular

- Abra o endereço do servidor no navegador do celular (`/mobile`, no Servidor próprio) ou a URL pública do cliente web (Grupo online). Detalhes em [Entrar pelo celular](#entrar-pelo-celular).
- Para usar como app, escolha **Adicionar à tela inicial** no navegador.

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
