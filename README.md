# install-arch

Instalador interativo do **Arch Linux** para ser executado diretamente da `archiso` (mídia de instalação oficial). O script automatiza desde o particionamento do disco até a configuração inicial do sistema, com etapas guiadas e confirmações para operações destrutivas.

> O projeto é distribuído sob a licença [MIT](LICENSE).

---

## Sumário

- [Recursos](#recursos)
- [Requisitos](#requisitos)
- [Uso rápido](#uso-rápido)
- [Fluxo de instalação](#fluxo-de-instalação)
- [Modos de particionamento](#modos-de-particionamento)
- [Pacotes instalados](#pacotes-instalados)
- [Configurações aplicadas](#configurações-aplicadas)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Menu final](#menu-final)
- [Aviso importante](#aviso-importante)
- [Solução de problemas](#solução-de-problemas)

---

## Recursos

- Detecta automaticamente se o boot é **UEFI** ou **BIOS** (via `/sys/firmware/efi`).
- Impede a seleção do próprio disco da archiso e de dispositivos inadequados (`loop`, `zram`, `sr`, etc.).
- Particiona o disco em **GPT**, no modo **manual** (com `fdisk`) ou **automático** (com `sfdisk`).
- Formata e monta a partição raiz (`ext4`), swap e, no caso de UEFI, a partição EFI (`FAT32`).
- Instala um sistema limpo com `pacstrap` — não copia a archiso.
- Instala microcódigo de CPU de acordo com o fabricante (`intel-ucode` ou `amd-ucode`).
- Configura locale, teclado, fuso horário, hostname, usuário, senha, sudo, rede, sincronização de hora e GRUB.
- Gera o `fstab` com `genfstab -U`.
- Menu final para ver credenciais, entrar em `chroot`, desligar ou reiniciar.

---

## Requisitos

- Mídia de instalação do Arch (**archiso**) mais recente, inicializada no modo desejado (UEFI ou BIOS).
- Executar como **root** — a archiso já inicia com esse privilégio.
- Acesso à internet **ou** a um mirror local do Arch Linux.
- Utilitários presentes na archiso: `pacstrap`, `genfstab`, `arch-chroot`, `sfdisk`, `fdisk`, `lsblk`, `wipefs`, entre outros.

O script aborta imediatamente se não estiver rodando como root, se `pacstrap` não existir ou se o fuso horário informado for inválido.

---

## Uso rápido

```bash
chmod +x install-arch
./install-arch
```

Para usar um **mirror local** no lugar do mirrorlist padrão:

```bash
MIRROR_URL='http://10.0.0.103/$repo/os/$arch' ./install-arch
```

O mirror precisa servir os repositórios no formato `$repo/os/$arch` (por exemplo `core/os/x86_64`, `extra/os/x86_64`).

Exemplo com mais opções:

```bash
SWAP_SIZE=4G EXTRA_PKGS='vim git' LOCALE=pt_BR.UTF-8 ./install-arch
```

---

## Fluxo de instalação

1. **Verificações iniciais** — root, `pacstrap`, timezone válido, `/mnt` desmontado e aviso caso a archiso não seja detectada.
2. **Ambiente live** — carrega o mapa de teclado, valida o locale e ativa o NTP.
3. **Mirror e repositórios** — usa `MIRROR_URL` se definido; caso contrário tenta o `reflector` para ordenar os mirrors por velocidade; em seguida roda `pacman -Sy`.
4. **Escolha do disco** — lista os discos, valida a entrada, bloqueia o disco da archiso e exige a digitação de `SIM` para confirmar a destruição dos dados.
5. **Particionamento** — manual ou automático (veja abaixo).
6. **Instalação do sistema** — `pacstrap` instala os pacotes base, kernel, microcódigo e utilitários.
7. **`fstab`** — gerado com UUIDs via `genfstab -U`.
8. **Identidade** — solicita hostname, login, nome completo e senha (com confirmação).
9. **Configuração em chroot** — script interno aplica timezone, locale, teclado, sudo, usuário, serviços e GRUB.
10. **Finalização** — desmonta `/mnt`, sincroniza os discos e abre o menu final.

---

## Modos de particionamento

O script usa **GPT** nos dois casos.

### Automático

| Modo | Partição 1 | Partição 2 | Partição 3 |
| --- | --- | --- | --- |
| UEFI | EFI (`512M`, FAT32, montada em `/boot/efi`) | swap (`SWAP_SIZE`) | raiz (`ext4`, restante do disco) |
| BIOS | BIOS boot (`2M`, tipo `21686148-...`) | swap (`SWAP_SIZE`) | raiz (`ext4`, restante do disco) |

O tamanho da swap é controlado por `SWAP_SIZE` (padrão `1G`) e deve seguir o formato `<número><K|M|G>`, por exemplo `512M`, `2G`, `4G`.

### Manual

Abre o `fdisk` para você criar as partições. Layout sugerido:

- **UEFI**: partição EFI (`>= 512M`, tipo "EFI System"), swap (opcional) e raiz (tipo "Linux filesystem").
- **BIOS**: partição BIOS boot (`>= 1M`, tipo "BIOS boot"), swap (opcional) e raiz.

Depois é preciso informar o número de cada partição. O script pergunta se deseja formatar EFI/swap como FAT32/swap; a partição raiz **sempre** é formatada como `ext4` (a confirmação é obrigatória).

> A montagem ocorre em `/mnt` e a partição EFI em `/mnt/boot/efi`.

---

## Pacotes instalados

Sempre instalados:

```
base archlinux-keyring linux linux-firmware mkinitcpio e2fsprogs tzdata
sudo zsh nano grub networkmanager wpa_supplicant
```

Adicionais conforme o caso:

- **UEFI**: `efibootmgr`, `dosfstools`
- **Intel**: `intel-ucode`
- **AMD**: `amd-ucode`
- **EXTRA_PKGS**: pacotes extras informados pelo usuário

---

## Configurações aplicadas

Dentro do `chroot`, o script:

- Define `/etc/localtime` a partir do `TIMEZONE` e ajusta o relógio de hardware.
- Gera o locale em `/etc/locale.gen` (inclui `en_US.UTF-8` como fallback), roda `locale-gen` e escreve `/etc/locale.conf`.
- Define o mapa de teclado do console em `/etc/vconsole.conf`.
- Habilita `Color` e `ParallelDownloads` no `pacman.conf`.
- Escreve `/etc/hostname` e `/etc/hosts`.
- Gera o `machine-id` com `systemd-machine-id-setup`.
- Bloqueia a senha do usuário `root` (`passwd -l root`).
- Cria `/etc/sudoers.d/10-wheel` com acesso sudo para o grupo `wheel` e `timestamp_timeout=0`.
- Cria o usuário (shell `zsh`, grupo `wheel`), define nome completo e senha.
- Habilita `NetworkManager`, `systemd-timesyncd` e `fstrim.timer`.
- Regenera as chaves SSH do host, se `ssh-keygen` estiver disponível.
- Instala o GRUB (`x86_64-efi` em UEFI ou `i386-pc` em BIOS), aplica o tema Starfield se disponível, define `GRUB_TIMEOUT=5` e gera `/boot/grub/grub.cfg`.
- Executa `mkinitcpio -P` para reconstruir os initramfs.

---

## Variáveis de ambiente

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `MIRROR_URL` | vazio | URL do mirror do pacman. Se vazio, usa/refina o mirrorlist da archiso. |
| `TIMEZONE` | `America/Sao_Paulo` | Fuso horário do sistema (deve existir em `/usr/share/zoneinfo`). |
| `LOCALE` | `pt_BR.UTF-8` | Locale principal do sistema. |
| `KEYMAP` | `br-abnt2` | Mapa de teclado do console. |
| `SWAP_SIZE` | `1G` | Tamanho da swap no particionamento automático. |
| `EXTRA_PKGS` | vazio | Pacotes extras separados por espaço. |

Exemplos:

```bash
# Mirror local
MIRROR_URL='http://10.0.0.103/$repo/os/$arch' ./install-arch

# Mais swap e pacotes adicionais
SWAP_SIZE=4G EXTRA_PKGS='vim git' ./install-arch
```

---

## Menu final

Após a conclusão, o script exibe o hostname e o login e oferece:

- **Ver login** / **Ver senha**
- **Entrar no sistema (chroot)** — remonta `/mnt` (e a EFI, se aplicável) e abre um shell
- **Desligar** / **Reiniciar**
- **Sair**

---

## Aviso importante

**O disco selecionado será apagado por completo.** Todas as partições e dados serão destruídos. Faça backup antes de continuar e confira duas vezes o disco informado. A operação pede a digitação explícita de `SIM` como confirmação final.

Se `/mnt` já estiver montado, o script aborta para evitar sobrescrever uma instalação existente.

> Versões antigas copiavam o sistema da archiso com `cp -ax`, o que gerava uma instalação não confiável (hooks da archiso, kernel/initramfs e GRUB podiam ficar incorretos). A versão atual usa `pacstrap`, garantindo uma instalação real do Arch Linux.

---

## Solução de problemas

| Sintoma | Verificação |
| --- | --- |
| `pacstrap não encontrado` | Certifique-se de ter iniciado pela archiso. |
| `Falha ao sincronizar os repositórios` | Confira a conexão ou o `MIRROR_URL`; teste `ping archlinux.org`. |
| `Timezone inválido` | Informe um valor existente em `/usr/share/zoneinfo`, ex.: `America/Sao_Paulo`. |
| `Locale não suportado` | Use um locale presente em `/usr/share/i18n/SUPPORTED`, ex.: `pt_BR.UTF-8`. |
| `/mnt já está montado` | Desmonte com `umount -R /mnt` antes de executar o script. |
| `Partição ... não encontrada` | No modo manual, confirme os números informados e rode `udevadm settle`. |

O script encerra com uma mensagem de erro indicando a linha onde a falha ocorreu (graças ao `trap` de `ERR`).
