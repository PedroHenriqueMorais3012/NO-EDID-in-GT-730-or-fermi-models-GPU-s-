
   Passo 1 — Teste físico (tente isso primeiro)

   Em placas Fermi, esse erro é frequentemente causado por mau contato ou sensibilidade do circuito
   DDC (existe um relato com o exato mesmo chip 10de:0f02 que só foi resolvido reencaixando o
   cabo).

   1. Desligue o PC completamente (desligar, não reiniciar).
   2. Ligue o cabo HDMI diretamente na porta HDMI da GT 730 — sem adaptadores DVI/VGA, sem switch
      ou extensor.
   3. Desencaixe e encaixe firme o cabo nas duas pontas (na placa e no monitor). Se tiver outro
      cabo HDMI (de preferência curto), teste também.
   4. Inicie o Linux e veja se há imagem.

   Como verificar se funcionou:
   Como a numeração card0/card1 pode mudar dependendo de qual GPU inicia primeiro, use este comando
   para ver todas as portas:

   ```bash
     for f in /sys/class/drm/card*-*/status; do echo "$f: $(cat $f)"; done
   ```

   A porta HDMI da GT 730 deve aparecer como connected, e o arquivo edid dentro dessa mesma pasta
   deve passar de 0 para 256 bytes.

   ────────────────────────────────────────────────────────────────────────────────

   Passo 2 — Solução via software (se continuar sem imagem)

   Se o contato físico não resolver, podemos usar o recurso nativo do kernel  drm.edid_firmware : o
   Linux entrega o arquivo de EDID salvo diretamente para a GT 730, ignorando a falha de leitura do
   cabo.

   2.1. Instalar o arquivo de EDID no sistema

   ```bash
     sudo mkdir -p /lib/firmware/edid
     sudo cp ~/edid-backup/D-GR236.bin /lib/firmware/edid/D-GR236.bin
   ```

   2.2. Detalhe obrigatório no Arch Linux (initramfs)

   Seu /etc/mkinitcpio.conf usa o hook kms, o que carrega o driver de vídeo antes do sistema de
   arquivos montar. Para o kernel encontrar o arquivo logo no boot:
   1. Edite /etc/mkinitcpio.conf (com sudo) e deixe a linha FILES assim:
      ```conf
        FILES=(/lib/firmware/edid/D-GR236.bin)
      ```
   2. Reconstrua o initramfs:
      ```bash
        sudo mkinitcpio -P
      ```

   2.3. Testar sem alterar nada permanentemente (100% seguro)

   Antes de mudar a configuração do boot, teste uma única vez:
   1. Reinicie o PC. Na tela do GRUB, com o Arch destacado, aperte a tecla e (editar).
   2. Vá com as setas até o final da linha que começa com linux (a que contém root=PARTUUID=...
      loglevel=3 quiet).
   3. Dê um espaço no final dela e cole exatamente isto:
      ```text
        drm.edid_firmware=HDMI-A-3:edid/D-GR236.bin,DVI-I-1:edid/D-GR236.bin
      ```
   4. Aperte Ctrl + X (ou F10) para iniciar.

   │ Se funcionar, você terá imagem normalmente. Se não funcionar, basta reiniciar o PC: como o
   │ teste foi feito só na memória do menu do GRUB, nenhuma configuração permanente foi alterada.

   2.4. Tornar a correção permanente (somente se o teste funcionar)

   1. Edite /etc/default/grub e adicione o parâmetro dentro das aspas de
      GRUB_CMDLINE_LINUX_DEFAULT:
      ```bash
        GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet
      drm.edid_firmware=HDMI-A-3:edid/D-GR236.bin,DVI-I-1:edid/D-GR236.bin"
      ```
   2. Atualize o arquivo de boot do GRUB:
      ```bash
        sudo grub-mkconfig -o /boot/grub/grub.cfg
      ```

   ────────────────────────────────────────────────────────────────────────────────

   Passo 3 — Ajuste no Hyprland (opcional)

   Com o EDID sendo entregue, o Hyprland deve reconhecer o monitor na GT 730 automaticamente. Se
   quiser fixar a resolução nativa no seu ~/.config/hypr/hyprland.lua, edite o bloco hl.monitor
   (confira o nome exato da saída rodando hyprctl monitors):

   ```lua
     hl.monitor({
         output   = "HDMI-A-3",
         mode     = "1920x1080@60",
         position = "auto",
         scale    = "auto",
     })
   ```

   Resumo para o seu README no GitHub

   Para o seu guia ficar completo para outras pessoas (ou para você no futuro), inclua:
   • Hardware: GT 730 Fermi (GF108, ID 10de:0f02) + Monitor D-GR236.
   • Sintoma: Tela preta ao usar a saída da NVIDIA; dmesg mostra DDC responded, but no EDID.
   • Arquivos do repositório: O D-GR236.bin (ou um script que extrai com cat
     /sys/class/drm/card*-HDMI-A-*/edid > monitor.bin enquanto o monitor está na placa-mãe).
   • Solução: Ordem dos passos acima (reencaixar cabo → injetar EDID via drm.edid_firmware + FILES
     no mkinitcpio).
