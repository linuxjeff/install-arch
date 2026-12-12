# install-arch

Instalador interativo do Arch Linux para ser executado a partir da archiso.

## O que o script faz

- Detecta automaticamente UEFI ou BIOS.
- Particiona o disco escolhido em GPT, no modo manual ou automático.
- Formata e monta raiz, swap e partição EFI.
- Instala o sistema com `pacstrap` (sistema limpo, com kernel, initramfs e GRUB).
- Configura locale (pt_BR), teclado, timezone, hostname, usuário, sudo,
  NetworkManager, sincronização de hora e GRUB.
- Exibe um menu final para ver login/senha, entrar em chroot, desligar, reiniciar ou sair.

## Requisitos

- Iniciar pela archiso mais recente.
- Acesso à internet ou a um mirror local do Arch.
- Executar como root (a archiso já inicia como root).

## Uso

```bash
chmod +x install-arch
./install-arch
```

Usando um mirror local:

```bash
MIRROR_URL='http://10.0.0.103/$repo/os/$arch' ./install-arch
```

O mirror precisa servir os repositórios do Arch no formato `$repo/os/$arch`.

## Variáveis de ambiente

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `MIRROR_URL` | vazio | Mirror do pacman. Se vazio, usa o mirrorlist da archiso. |
| `TIMEZONE` | `America/Sao_Paulo` | Fuso horário do sistema. |
| `LOCALE` | `pt_BR.UTF-8` | Locale principal. |
| `KEYMAP` | `br-abnt2` | Mapa de teclado do console. |
| `SWAP_SIZE` | `1G` | Tamanho da swap no particionamento automático. |
| `EXTRA_PKGS` | vazio | Pacotes extras, separados por espaço. |

Exemplo:

```bash
SWAP_SIZE=4G EXTRA_PKGS='vim git' ./install-arch
```

## Aviso

O disco selecionado será apagado por completo. Faça backup antes de continuar.

> A versão antiga copiava o sistema da archiso com `cp -ax`. Isso não gera uma
> instalação confiável (hooks da archiso, kernel/initramfs e GRUB podiam ficar
> incorretos). Agora o script usa `pacstrap`, que instala um sistema Arch de fato.
