# Whonix UTM ARM64 (Apple Silicon)

Imagens **Whonix 18.2.4.3** (Debian 13 Trixie, `arm64`) compiladas com `derivative-maker` para **UTM** em Macs Apple Silicon, já com os discos convertidos para **`.qcow2`** (corrigindo o erro `QEMU error: drive0, #block530: Invalid argument` no UTM 4.x / APFS) e com o socket interno Gateway↔Workstation restrito a `127.0.0.1:8010` (não fica exposto na rede local).

> Os arquivos `.utm.tar.gz` (~1,04 GB e ~1,38 GB) excedem o limite de 100 MB por arquivo do Git normal no GitHub, portanto estão hospedados na aba **Releases**:
> 👉 **[Baixar na Release `v18.2.4.3-arm64`](https://github.com/rafatcastro/whonix-utm-arm64/releases/tag/v18.2.4.3-arm64)**

## Imagens na Release `v18.2.4.3-arm64`

| Arquivo | Formato do disco | Tamanho | SHA-256 |
| --- | --- | --- | --- |
| `Whonix-Gateway-LXQt.utm.tar.gz` | `qcow2` | ~1.04 GB | `d1d2953d707f4e24bd7530fc35c5f41af41642b725fa9f99fddd290484ae3450` |
| `Whonix-Workstation-LXQt.utm.tar.gz` | `qcow2` | ~1.38 GB | `e1e523f7baf67afaaa4fac4544152bb625ac8fc472e642ffe54952d0a3d70aa0` |

## Como baixar e importar no UTM (macOS)

Salve fora de `~/Downloads` (ex.: em `~/whonix-utm`, ou mova para a pasta raiz do UTM via botão direito → *Move...* no app UTM):

```bash
mkdir -p ~/whonix-utm && cd ~/whonix-utm
gh release download v18.2.4.3-arm64 --repo rafatcastro/whonix-utm-arm64
shasum -a 256 -c SHA256SUMS.txt

tar -xzf Whonix-Gateway-LXQt.utm.tar.gz
tar -xzf Whonix-Workstation-LXQt.utm.tar.gz

open -a UTM Whonix-Gateway-LXQt.utm
open -a UTM Whonix-Workstation-LXQt.utm
```

## Como iniciar e usar

1. Inicie **primeiro** o **`Whonix-Gateway-LXQt`** em **`PERSISTENT Mode | USER Session`** e conecte ao Tor (ele abre o socket interno na porta `8010`).
2. **Mantenha o Gateway rodando aberto** (pode minimizar a janela) e inicie o **`Whonix-Workstation-LXQt`** em **`PERSISTENT Mode | USER Session`**.
3. Abra o **Tor Browser** na Workstation (**Menu → Internet → Tor Browser** ou `torbrowser` no terminal).

### Credenciais padrão e `sudo` (Whonix 18)
- **Uso diário (`USER Session`):** usuário `user`, senha `changeme` (`sudo` desativado por segurança).
- **Manutenção/instalação (`SYSMAINT Session` no GRUB):** usuário `sysmaint`, senha `changeme` (use apenas para `apt update` / instalar pacotes e depois reinicie para `USER Session`).
