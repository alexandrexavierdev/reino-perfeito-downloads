# Reino Perfeito — downloads

**Português** · [English](#english)

Aqui ficam os pacotes do **Reino Perfeito**, um MMORPG 2D em pixel art, grátis, para Windows e Linux de 64 bits.
Este repositório só guarda os pacotes prontos para jogar: o código do jogo não fica aqui.

Site oficial: **https://reinoperfeito.online** (também dá para jogar no navegador, sem instalar).

## Baixar

Abra a **[última versão](../../releases/latest)** e baixe o arquivo do seu sistema:

| Sistema | Arquivo |
|---|---|
| Windows 10 ou 11 (64 bits) | `ReinoPerfeito-Windows.zip` |
| Linux (64 bits; Ubuntu 24.04, Debian 13, Fedora 39 ou mais novos) | `ReinoPerfeito-Linux.tar.gz` |

### Windows

1. Clique com o botão direito no `.zip` > **Extrair tudo**.
2. Abra a pasta `ReinoPerfeito` e dê dois cliques em `ReinoPerfeito.exe`.
3. O jogo ainda não tem assinatura digital: se aparecer "O Windows protegeu o computador", clique em
   **Mais informações** > **Executar assim mesmo**.

### Linux

```bash
tar -xzf ReinoPerfeito-Linux.tar.gz
cd ReinoPerfeito
chmod +x ReinoPerfeito.x86_64   # só se precisar
./ReinoPerfeito.x86_64
```

Precisa de placa de vídeo com OpenGL 3.3.

## O jogo se atualiza sozinho

Baixe uma vez só. Ao abrir, o jogo procura a versão nova no site oficial, baixa, confere (SHA-256 e assinatura
digital) e reabre já atualizado. Só quando a base do jogo muda (raro) ele avisa para baixar o pacote de novo.

## Conferir o arquivo

Cada versão traz o `SHA256SUMS.txt`. Para conferir: `sha256sum -c SHA256SUMS.txt` (Linux) ou
`Get-FileHash ReinoPerfeito-Windows.zip` (PowerShell no Windows). Se o código for diferente, não abra: baixe de novo
daqui ou do site oficial.

---

## English

Here are the packages of **Reino Perfeito**, a free 2D pixel-art MMORPG for 64-bit Windows and Linux. This
repository only holds the ready-to-play packages: the game's source code is not here.

Official website: **https://reinoperfeito.online** (you can also play in the browser, without installing).

### Download

Open the **[latest release](../../releases/latest)** and download the file for your system:

| System | File |
|---|---|
| Windows 10 or 11 (64-bit) | `ReinoPerfeito-Windows.zip` |
| Linux (64-bit; Ubuntu 24.04, Debian 13, Fedora 39 or newer) | `ReinoPerfeito-Linux.tar.gz` |

**Windows:** right-click the `.zip` > **Extract All**, open the `ReinoPerfeito` folder and double-click
`ReinoPerfeito.exe`. The game has no digital signature yet: if "Windows protected your PC" shows up, click
**More info** > **Run anyway**.

**Linux:**

```bash
tar -xzf ReinoPerfeito-Linux.tar.gz
cd ReinoPerfeito
chmod +x ReinoPerfeito.x86_64   # only if needed
./ReinoPerfeito.x86_64
```

Needs a graphics card with OpenGL 3.3.

### The game updates itself

Download it once. When it opens, the game looks for the new version on the official website, downloads it, checks it
(SHA-256 and digital signature) and reopens already updated. Only when the game's base changes (rarely) it asks you
to download the package again.

### Check the file

Each release has a `SHA256SUMS.txt`. To check: `sha256sum -c SHA256SUMS.txt` (Linux) or
`Get-FileHash ReinoPerfeito-Windows.zip` (PowerShell on Windows). If the code is different, do not open it: download
it again from here or from the official website.
