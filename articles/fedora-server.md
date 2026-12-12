---
title: Serveur Fedora
type: WIKI
categories:
  - system
description: Mise en place d'un serveur avec GPU sous Fedora.
author: Flavien PERIER <perier@flavien.io>
date: 2021-11-23 18:00
---

## Objectifs

- Le premier objectif va être d'installer [Podman](https://podman.io/) avec [nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-container-toolkit) afin de pouvoir utiliser la puissance de calcul de la carte graphique dans un conteneur [Jupyter](https://jupyter.org/) conteneurisé avec l'image [flavienperier/jupyter](https://hub.docker.com/r/flavienperier/jupyter).

- Le second objectif est de bénéficier d'une machine virtuelle [KVM](https://www.linux-kvm.org/page/Main_Page) avec single GPU Passthrough, pour faire tourner un Windows sur lequel pourront s'exécuter des jeux.

## Configuration matérielle

Le serveur est doté d'un [AMD Ryzen 9 5900X](https://www.amd.com/fr/products/cpu/amd-ryzen-9-5900x), d'une [Nvidia RTX-3080Ti](https://www.nvidia.com/fr-fr/geforce/graphics-cards/30-series/rtx-3080-3080ti/) ainsi que de 32 Go de RAM.

## OS

Pour ce type de serveur, les distributions basées sur [RedHat](https://www.redhat.com/) sont relativement avantageuses. En effet, cette famille de distribution Linux étant destinée aux entreprises, elles bénéficient de nombreux avantages en termes de virtualisation et de conteneurisation.

Cependant, il peut être dommage de ne pas bénéficier des dernières mises à jour du kernel quand on souhaite avoir une infrastructure performante. On oublie donc [RHEL](https://www.redhat.com/fr/technologies/linux-platforms/enterprise-linux) (de toute façon, pas de nécessité de support), [RockyLinux](https://rockylinux.org/) ou [CentOS](https://www.centos.org/).

La distribution qui semble donc la plus appropriée pour cette installation est [Fedora Server](https://fedoraproject.org/fr/server/).

## Installation

Toutes les commandes de cette documentation sont à exécuter en tant que root. L'utilisateur principal est admin.

Pour une mise à jour de l'OS vers une nouvelle version de Fedora :

```bash
dnf system-upgrade download --releasever=45
dnf system-upgrade reboot
```

## Nommage du serveur

Pour donner un nom à une machine, il suffit d'exécuter la commande :

```bash
echo "flavien-server" > /etc/hostname
```

## Base

Installation des drivers Nvidia et configuration minimale du serveur :

```bash
curl -s https://sh.flavien.io/shell.sh | bash -

rm -f /etc/yum.repos.d/cuda-fedora*
dnf config-manager addrepo --from-repofile=https://developer.download.nvidia.com/compute/cuda/repos/fedora45/x86_64/cuda-fedora45.repo
dnf config-manager addrepo --from-repofile=https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo

dnf clean all
dnf install kernel-devel kernel-headers
dnf install cuda-toolkit nvidia-open
dnf remove plymouth*
```

## SELinux

SELinux est un élément de sécurité ajouté aux systèmes RedHat. En théorie, l'installation fonctionnerait au global avec SELinux d'actif, mais de nombreux problèmes de stabilité peuvent survenir. C'est pourquoi nous allons désactiver la partie blocage de ce composant, tout en conservant la partie monitoring.

```bash
sed -i "s/SELINUX=enforcing/SELINUX=permissive/" /etc/selinux/config
```

## fichier SWAP

Par défaut, Fedora utilise une mécanique nommée zRam qui permet de compresser la mémoire plutôt que de l'écrire dans le disque. C'est assez malin et globalement beaucoup plus rapide que du SWAP. Cependant, avec cette mécanique, on ne peut pas mettre autant de SWAP que de mémoire, ce qui peut malheureusement être pratique quand on veut traiter de très gros volumes de données (mais qui aura un impact très important sur les performances). Sur cette machine, zRam va donc être désinstallé et un fichier de SWAP va être rajouté. Comme la machine possède beaucoup de mémoire, cette solution ne devrait pas dégrader les performances pour la majorité des usages.

```bash
dnf remove zram-generator

# For btrfs
truncate -s 0 /var/swapfile
chattr +C /var/swapfile

fallocate -l 32G /var/swapfile
chmod 600 /var/swapfile
mkswap /var/swapfile
swapon /var/swapfile
echo "/var/swapfile sw swap sw   0 0" | tee -a /etc/fstab
```

Par défaut, le système va commencer à utiliser le SWAP à partir de 40% d'occupation de la mémoire. Vu la taille du SWAP installé ici (et le fait que la machine possède quand même 32 Go de RAM), la valeur va être remontée à 80% afin que le système utilise le SWAP le moins souvent possible.

```bash
echo "vm.swappiness=20" | tee /etc/sysctl.d/99-swappiness.conf
sysctl -p
```

## Création du réseau bridge

Pour la suite de l'installation, les machines virtuelles vont toutes utiliser un réseau de type bridge. C'est-à-dire qu'elles auront une IP sur le même réseau que l'hyperviseur.

```bash
dnf install bridge-utils

echo "net.ipv4.conf.default.arp_filter = 1" | tee -a /etc/sysctl.conf
sysctl -p

nmcli connection add ifname br0 type bridge con-name br0
nmcli connection add type bridge-slave ifname enp6s0 master br0
nmcli connection modify br0 bridge.stp no
nmcli connection up br0

shutdown -r now
```

## Connexion SSH

Pour accéder au serveur à distance, il est important de commencer par créer une clé SSH afin de s'y connecter.

Depuis une machine client (autre que le serveur), il faut utiliser les commandes suivantes afin de générer les clés :

```bash
SERVER_IP=192.168.X.X

ssh-keygen -f ~/.ssh/flavien-server -t mldsa44-ed25519
ssh-copy-id -i ~/.ssh/flavien-server admin@$SERVER_IP

cat << EOL >> ~/.ssh/config
Host flavien-server
    HostName $SERVER_IP
    User admin
    Port 22
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
    IdentityFile ~/.ssh/flavien-server
    AddKeysToAgent yes
    IdentitiesOnly yes
EOL
```

Par la suite, il faut modifier la configuration du serveur ssh avec la commande :

```bash
cat << EOL > /etc/ssh/sshd_config
Port 22
PubkeyAuthentication yes
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM yes
PrintMotd no
PermitRootLogin no
PermitEmptyPasswords no
LoginGraceTime 30
AcceptEnv LANG LC_*
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512

X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no
PermitTunnel no
GatewayPorts no

Subsystem       sftp    /usr/libexec/openssh/sftp-server
EOL
systemctl reload sshd
```

## Wake-on-LAN

La configuration [Wake-on-LAN](https://fr.wikipedia.org/wiki/Wake-on-LAN) permet à un ordinateur d'être démarré par le réseau. Une fois en place, le seul prérequis pour pouvoir allumer un ordinateur dont le WoL est actif est de posséder son adresse MAC et d'être sur le même réseau que lui.

Une partie de la carte réseau de la machine écoutera donc constamment le réseau même quand l'ordinateur est éteint. Si elle reçoit un paquet contenant les octets FF FF FF FF FF FF suivi de 16 répétitions de l'adresse MAC, le reste de la machine va démarrer (magic packet).

Il faut au préalable activer le démarrage par le réseau dans le BIOS de la machine (configuration différente d'un constructeur à l'autre).

Puis au niveau de Linux, mettre les configurations suivantes :

```bash
ethtool -s enp6s0 wol g
echo 'DEVICE=enp6s0
TYPE=Ethernet
ONBOOT=yes
ETHTOOL_OPTS="wol g"' | tee /etc/sysconfig/network-scripts/ifcfg-enp6s0
```

## Podman

[Podman](https://podman.io/) est une alternative à Docker qui permet de gérer des conteneurs sans avoir besoin d'un démon s'exécutant en arrière-plan. Contrairement à Docker, Podman s'exécute sans privilèges root et utilise une architecture daemonless, ce qui améliore la sécurité et la stabilité du système. Podman est particulièrement bien intégré aux distributions basées sur RedHat comme Fedora.

Dans notre cas, nous allons également installer nvidia-container-toolkit pour permettre aux conteneurs d'accéder à la puissance de calcul de la carte graphique NVIDIA. Cela sera particulièrement utile pour exécuter des charges de travail liées à l'intelligence artificielle ou au calcul scientifique dans des conteneurs.

Installation de Podman et de nvidia-container :

```bash
dnf install podman podman-compose nvidia-container-toolkit

nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml

cat << EOL > /etc/nvidia-container-runtime/config.toml
disable-require = false
#swarm-resource = "DOCKER_RESOURCE_GPU"
#accept-nvidia-visible-devices-envvar-when-unprivileged = true
#accept-nvidia-visible-devices-as-volume-mounts = false

[nvidia-container-cli]
#root = "/run/nvidia/driver"
#path = "/usr/bin/nvidia-container-cli"
environment = []
debug = "/var/log/nvidia-container-toolkit.log"
#ldcache = "/etc/ld.so.cache"
load-kmods = true
no-cgroups = true
#user = "root:video"
ldconfig = "@/sbin/ldconfig"

[nvidia-container-runtime]
#debug = "/var/log/nvidia-container-runtime.log"
EOL
```

### Quadlet

Quadlet est une technologie intégrée à Podman permettant à des conteneurs d'être managés par systemd. Ainsi, les conteneurs peuvent être gérés comme des démons classiques.

#### Jupyter

Jupyter est un environnement permettant de faire de la data-science en Python.

Les étapes suivantes vont devoir se faire avec un utilisateur non root :

```bash
mkdir -p $HOME/.config/containers/systemd
mkdir -p $HOME/.config/containers/volumes/jupyter

echo '
[Unit]
Description=Jupyter notebook
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/flavienperier/jupyter:latest
ContainerName=jupyter
AutoUpdate=registry
PublishPort=8080:8080
Volume=%h/.config/containers/volumes/jupyter:/data:Z
Environment=JUPYTER_PASSWORD=password
AddDevice=nvidia.com/gpu=all

[Service]
Restart=always

[Install]
WantedBy=default.target' | tee /home/admin/.config/containers/systemd/jupyter.container

loginctl enable-linger

systemctl --user daemon-reload
systemctl --user enable jupyter
systemctl --user start jupyter
```

Enfin, il va falloir ouvrir le port 8080 sur firewalld (cette fois-ci avec l'utilisateur root) :

```bash
echo '<service>
  <short>Jupyter</short>
  <description>Jupyter service</description>
  <port protocol="tcp" port="8080"/>
</service>' | tee /etc/firewalld/services/jupyter.xml
firewall-cmd --reload
firewall-cmd --permanent --add-service=jupyter
```

## Ollama

[Ollama](https://ollama.com/) est une technologie permettant d'exécuter des modèles de langages avec des templates. L'architecture de l'application s'inspire globalement de Docker, ce qui rend pertinent son installation au niveau de l'hyperviseur et non sur un sous-système conteneurisé / virtualisé.

Il existe dans les repos de fedora une version ancienne de Ollama, mais cette dernière ne permet pas de faire tourner de modèle à jour. Il est donc préférable d'utiliser une version plus récente.

```bash
curl -fsSL https://ollama.com/install.sh | sh

mkdir -p /var/lib/ollama
groupadd ollama
useradd -g ollama -M -d /var/lib/ollama ollama
chown ollama: /var/lib/ollama

echo '[Unit]
Description=Ollama Service
After=network-online.target

[Service]
ExecStart=/usr/local/bin/ollama serve
User=ollama
Group=ollama
Restart=always
RestartSec=3
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Environment="OLLAMA_HOST=0.0.0.0:11434"

[Install]
WantedBy=default.target' | tee /etc/systemd/system/ollama.service

systemctl daemon-reload
systemctl enable --now ollama

ollama pull llama4:16x17b
ollama pull qwen3-coder-next:latest

echo '<service>
  <short>Ollama</short>
  <description>Ollama service</description>
  <port protocol="tcp" port="11434"/>
</service>' | tee /etc/firewalld/services/ollama.xml
firewall-cmd --reload
firewall-cmd --permanent --add-service=ollama
```

## KVM & GPU Passthrough

Pour installer la base de KVM :

```bash
dnf install @virtualization
dnf install libvirt virt-install qemu-kvm libvirt-devel virt-top libguestfs-tools

systemctl enable --now libvirtd

usermod -a -G libvirt admin
usermod -a -G kvm admin
setfacl -m g:qemu:rx /home/admin
```

Le GPU Passthrough est une technique qui permet de donner à une machine virtuelle un accès direct et exclusif à une carte graphique physique. Contrairement à la virtualisation graphique standard où les performances sont limitées, le GPU Passthrough offre des performances natives, ce qui est essentiel pour des applications exigeantes comme les jeux vidéo ou le machine learning.

Dans notre configuration, nous allons mettre en place un "Single GPU Passthrough", ce qui signifie que nous allons utiliser la même carte graphique à la fois pour l'hôte et pour la machine virtuelle, mais pas simultanément. Lorsque la VM démarre, le système hôte libère la carte graphique qui est ensuite attachée à la VM. Lorsque la VM s'arrête, la carte est réattachée à l'hôte.

Cette configuration nécessite plusieurs étapes :
- Activer les technologies IOMMU dans le BIOS et dans les paramètres du noyau Linux 
- Configurer GRUB pour préparer le système à cette utilisation
- Mettre en place des hooks libvirt qui détacheront/réattacheront automatiquement la carte graphique

Pour que le GPU Passthrough puisse fonctionner :

```bash
echo 'GRUB_TIMEOUT=3
GRUB_DISTRIBUTOR=Fedora
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="rhgb quiet amd_iommu=on amd_iommu=pt iommu=1 rd.driver.blacklist=nouveau modprobe.blacklist=nouveau nvidia-drm.modeset=1 initcall_blacklist=simpledrm_platform_driver_init"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true' | tee /etc/default/grub

grub2-mkconfig -o /boot/grub2/grub.cfg

mkdir -p /etc/libvirt/hooks
echo '#!/bin/bash

GUEST_NAME="$1"
HOOK_NAME="$2"
STATE_NAME="$3"

source "/etc/libvirt/hooks/kvm.conf"

EXIT=1

for VM in $GPU_VMS
do
    if [ "$VM" == "$GUEST_NAME" ]
    then
        EXIT=0
    fi
done

if [ "$EXIT" -eq 1 ]
then
    exit 0
fi

if [ "$HOOK_NAME" == "prepare" ] && [ "$STATE_NAME" == "begin" ]
then
    echo "Start GPU vm $GUEST_NAME" >&2

    # Stop services using the GPU
    systemctl stop ollama || exit 1
    nvidia-smi -pm 0 || exit 1
    systemctl stop nvidia-persistenced.service || exit 1
    systemctl stop kmsconvt@tty1.service || exit 1

    # Unbind framebuffer consoles
    for console in /sys/class/vtconsole/vtcon*
    do
        if grep -qi "frame buffer" "$console/name"
        then
            echo 0 > "$console/bind" || exit 1
        fi
    done

    # Unbind EFI framebuffer if present
    if [ -L /sys/bus/platform/drivers/efi-framebuffer/efi-framebuffer.0 ]
    then
        echo efi-framebuffer.0 \
            > /sys/bus/platform/drivers/efi-framebuffer/unbind || exit 1
    fi

    sleep 5

    # Unload Nvidia drivers
    modprobe -r nvidia_uvm || exit 1
    modprobe -r nvidia_drm || exit 1
    modprobe -r nvidia_modeset || exit 1
    modprobe -r nvidia || exit 1

    # Libvirt handles PCI detach with managed="yes"

    # Load VFIO kernel modules
    modprobe vfio || exit 1
    modprobe vfio_pci || exit 1
    modprobe vfio_iommu_type1 || exit 1
fi

if [ "$HOOK_NAME" == "release" ] && [ "$STATE_NAME" == "end" ]
then
    echo "Stop GPU vm $GUEST_NAME" >&2

    # Libvirt handles PCI reattach with managed="yes"

    # Load Nvidia drivers
    modprobe nvidia || exit 1
    modprobe nvidia_modeset || exit 1
    modprobe nvidia_drm || exit 1
    modprobe nvidia_uvm || exit 1

    # Rebind EFI framebuffer if present and currently unbound
    if [ -d /sys/bus/platform/devices/efi-framebuffer.0 ] &&
       [ ! -L /sys/bus/platform/devices/efi-framebuffer.0/driver ]
    then
        echo efi-framebuffer.0 \
            > /sys/bus/platform/drivers/efi-framebuffer/bind
    fi

    # Rebind framebuffer consoles
    for console in /sys/class/vtconsole/vtcon*
    do
        if grep -qi "frame buffer" "$console/name"
        then
            echo 1 > "$console/bind"
        fi
    done

    # Start services
    systemctl start nvidia-persistenced.service
    nvidia-smi -pm 1
    systemctl start kmsconvt@tty1.service
    systemctl start ollama
fi' | tee /etc/libvirt/hooks/qemu
chmod 750 /etc/libvirt/hooks/qemu

echo "GPU_VMS='vm-jeux'" > /etc/libvirt/hooks/kvm.conf
echo VIRSH_GPU_VIDEO=pci_0000_`lspci | grep -i nvidia | grep -i vga | cut -f1 -d ' ' | tr ':' '_' | tr '.' '_'` >> /etc/libvirt/hooks/kvm.conf
echo VIRSH_GPU_AUDIO=pci_0000_`lspci | grep -i nvidia | grep -i audio | cut -f1 -d ' ' | tr ':' '_' | tr '.' '_'` >> /etc/libvirt/hooks/kvm.conf
```

### XML de configuration de la VM Windows 11

La configuration de cette machine virtuelle est prévue pour le jeu. Dans le XML ci-dessous, un certain nombre d'optimisations ont pour but d'améliorer la performance du CPU vis-à-vis de la VM, mais également de dissimuler au mieux le fait qu'il s'agisse d'une machine virtuelle. En effet, les anti-cheats tels qu'[Easy Anti-Cheat](https://www.easy.ac/) peuvent essayer de bloquer les jeux dans des machines virtuelles. Ces optimisations devraient rendre la détection beaucoup plus compliquée.

Avec [virt-manager](https://virt-manager.org/), il est possible de configurer l'hyperviseur à distance à travers un tunnel SSH.

Tout d'abord, on va pouvoir autoriser qemu à utiliser le bridge :

```bash
echo "allow br0" | tee -a /etc/qemu/bridge.conf
```

Ensuite, on va pouvoir déclarer une interface réseau qemu (dans l'interface de l'hyperviseur) qui va se connecter à ce bridge :

```xml
<network>
  <name>bridge</name>
  <uuid>******</uuid>
  <forward mode="bridge"/>
  <bridge name="br0"/>
</network>
```

Ensuite, pour faire en sorte que cette interface démarre automatiquement, il est possible de taper la commande :

```bash
virsh net-autostart bridge
```

Enfin, voici un exemple de configuration pour une VM de jeux sous Windows 11 :

```xml
<domain type="kvm">
  <name>vm-jeux</name>
  <uuid>******</uuid>
  <metadata>
    <libosinfo:libosinfo xmlns:libosinfo="http://libosinfo.org/xmlns/libvirt/domain/1.0">
      <libosinfo:os id="http://microsoft.com/win/11"/>
    </libosinfo:libosinfo>
  </metadata>
  <memory unit="KiB">20971520</memory>
  <currentMemory unit="KiB">20971520</currentMemory>
  <memoryBacking>
    <source type="memfd"/>
    <access mode="shared"/>
  </memoryBacking>
  <vcpu placement="static">16</vcpu>
  <iothreads>2</iothreads>
  <cputune>
    <vcpupin vcpu="0" cpuset="12"/>
    <vcpupin vcpu="1" cpuset="13"/>
    <vcpupin vcpu="2" cpuset="14"/>
    <vcpupin vcpu="3" cpuset="15"/>
    <vcpupin vcpu="4" cpuset="16"/>
    <vcpupin vcpu="5" cpuset="17"/>
    <vcpupin vcpu="6" cpuset="18"/>
    <vcpupin vcpu="7" cpuset="19"/>
    <emulatorpin cpuset="0-1"/>
    <iothreadpin iothread="1" cpuset="0-1"/>
    <iothreadpin iothread="2" cpuset="2-3"/>
  </cputune>
  <os firmware="efi">
    <type arch="x86_64" machine="pc-q35-9.2">hvm</type>
    <firmware>
      <feature enabled="yes" name="enrolled-keys"/>
      <feature enabled="yes" name="secure-boot"/>
    </firmware>
    <loader readonly="yes" secure="yes" type="pflash" format="qcow2">/usr/share/edk2/ovmf/OVMF_CODE_4M.secboot.qcow2</loader>
    <nvram template="/usr/share/edk2/ovmf/OVMF_VARS_4M.secboot.qcow2" templateFormat="qcow2" format="qcow2">/var/lib/libvirt/qemu/nvram/vm-jeux_VARS.fd</nvram>
    <boot dev="hd"/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <hyperv mode="custom">
      <relaxed state="on"/>
      <vapic state="on"/>
      <spinlocks state="on" retries="8191"/>
      <vpindex state="on"/>
      <runtime state="on"/>
      <synic state="on"/>
      <stimer state="on">
        <direct state="on"/>
      </stimer>
      <reset state="on"/>
      <vendor_id state="on" value="Asus"/>
      <frequencies state="on"/>
      <reenlightenment state="on"/>
      <tlbflush state="on"/>
      <ipi state="on"/>
      <evmcs state="off"/>
    </hyperv>
    <kvm>
      <hidden state="on"/>
    </kvm>
    <vmport state="off"/>
    <smm state="on"/>
  </features>
  <cpu mode="host-passthrough" check="none" migratable="on">
    <topology sockets="1" dies="1" clusters="1" cores="8" threads="2"/>
    <cache mode="passthrough"/>
    <feature policy="require" name="topoext"/>
  </cpu>
  <clock offset="localtime">
    <timer name="rtc" tickpolicy="catchup"/>
    <timer name="pit" tickpolicy="delay"/>
    <timer name="hpet" present="no"/>
    <timer name="hypervclock" present="yes"/>
  </clock>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <pm>
    <suspend-to-mem enabled="no"/>
    <suspend-to-disk enabled="no"/>
  </pm>
  <devices>
    <emulator>/usr/bin/qemu-system-x86_64</emulator>
    <disk type="block" device="disk">
      <driver name="qemu" type="raw" cache="none" io="native" discard="unmap"/>
      <source dev="/dev/disk/by-id/nvme-***"/>
      <target dev="sda" bus="sata"/>
      <address type="drive" controller="0" bus="0" target="0" unit="0"/>
    </disk>
    <controller type="usb" index="0" model="qemu-xhci" ports="15">
      <address type="pci" domain="0x0000" bus="0x02" slot="0x00" function="0x0"/>
    </controller>
    <controller type="pci" index="0" model="pcie-root"/>
    <controller type="pci" index="1" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="1" port="0x10"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x0" multifunction="on"/>
    </controller>
    <controller type="pci" index="2" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="2" port="0x11"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x1"/>
    </controller>
    <controller type="pci" index="3" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="3" port="0x12"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x2"/>
    </controller>
    <controller type="pci" index="4" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="4" port="0x13"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x3"/>
    </controller>
    <controller type="pci" index="5" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="5" port="0x14"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x4"/>
    </controller>
    <controller type="pci" index="6" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="6" port="0x15"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x5"/>
    </controller>
    <controller type="pci" index="7" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="7" port="0x16"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x6"/>
    </controller>
    <controller type="pci" index="8" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="8" port="0x17"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x7"/>
    </controller>
    <controller type="pci" index="9" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="9" port="0x18"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x0" multifunction="on"/>
    </controller>
    <controller type="pci" index="10" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="10" port="0x19"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x1"/>
    </controller>
    <controller type="pci" index="11" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="11" port="0x1a"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x2"/>
    </controller>
    <controller type="pci" index="12" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="12" port="0x1b"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x3"/>
    </controller>
    <controller type="pci" index="13" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="13" port="0x1c"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x4"/>
    </controller>
    <controller type="pci" index="14" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="14" port="0x1d"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x5"/>
    </controller>
    <controller type="pci" index="15" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="15" port="0x1e"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x03" function="0x6"/>
    </controller>
    <controller type="pci" index="16" model="pcie-to-pci-bridge">
      <model name="pcie-pci-bridge"/>
      <address type="pci" domain="0x0000" bus="0x03" slot="0x00" function="0x0"/>
    </controller>
    <controller type="sata" index="0">
      <address type="pci" domain="0x0000" bus="0x00" slot="0x1f" function="0x2"/>
    </controller>
    <interface type="network">
      <mac address="52:54:00:**:**:**"/>
      <source network="bridge"/>
      <model type="e1000e"/>
      <address type="pci" domain="0x0000" bus="0x01" slot="0x00" function="0x0"/>
    </interface>
    <input type="mouse" bus="ps2"/>
    <input type="keyboard" bus="ps2"/>
    <tpm model="tpm-crb">
      <backend type="emulator" version="2.0"/>
    </tpm>
    <audio id="1" type="none"/>
    <hostdev mode="subsystem" type="pci" managed="yes">
      <source>
        <address domain="0x0000" bus="0x0a" slot="0x00" function="0x0"/>
      </source>
      <address type="pci" domain="0x0000" bus="0x05" slot="0x00" function="0x0"/>
    </hostdev>
    <hostdev mode="subsystem" type="pci" managed="yes">
      <source>
        <address domain="0x0000" bus="0x0a" slot="0x00" function="0x1"/>
      </source>
      <address type="pci" domain="0x0000" bus="0x06" slot="0x00" function="0x0"/>
    </hostdev>
    <watchdog model="itco" action="reset"/>
    <memballoon model="virtio">
      <address type="pci" domain="0x0000" bus="0x04" slot="0x00" function="0x0"/>
    </memballoon>
  </devices>
</domain>
```

## [Cockpit](https://cockpit-project.org/)

Cockpit est une interface web préinstallée sur Fedora Server permettant de manager notre serveur à distance. Certains modules sont déjà préinstallés (comme celui permettant de gérer [SELinux](https://selinuxproject.org/)), mais d'autres peuvent être installés afin de gérer Podman, KVM et quelques autres aspects du système directement depuis l'interface. Pour ce faire :

```bash
dnf install cockpit-machines cockpit-podman

systemctl restart cockpit
```

## Sources

- [Arch Wiki - QEMU](https://wiki.archlinux.org/title/QEMU)
- [How to Install or Upgrade Nvidia Drivers on Rocky Linux 8](https://www.linuxcapable.com/how-to-install-or-upgrade-nvidia-drivers-on-rocky-linux-8/)
- [Comprehensive guide to performance optimizations for gaming on virtual machines with KVM/QEMU and PCI passthrough](https://mathiashueber.com/performance-tweaks-gaming-on-virtual-machines/)
- [Howto do QEMU full virtualization with bridged networking](https://ahelpme.com/linux/howto-do-qemu-full-virtualization-with-bridged-networking/)
- [Creating a Windows 10 kvm VM on the AMD Ryzen 9 3900X using Qemu 4.0 and VGA Passthrough](https://www.heiko-sieger.info/creating-a-windows-10-vm-on-the-amd-ryzen-9-3900x-using-qemu-4-0-and-vga-passthrough/)
- [Fedora single gpu passtrough](https://github.com/eretl/fedora-single-gpu-passtrough)
- [Ubuntu 18.04 VFIO GPU passthrough with a single GPU (onboard automatically disables itself)](https://gist.github.com/TomFaulkner/389e8e2e9525e11afe2e775355954cdf)
- [Passthrough Helper for Manjaro](https://github.com/pavolelsig/passthrough_helper_manjaro)
- [Single GPU Passthrough (VFIO) for Nvidia + Ryzen CPU [Arch-based]](https://www.reddit.com/r/VFIO/comments/ir58fi/single_gpu_passthrough_vfio_for_nvidia_ryzen_cpu/)
- [Installing Tensorflow on Fedora 34](https://rickycorte.medium.com/installing-tensorflow-on-fedora-34-6d2f97651e60)
- [cgroup issue with Nadia container runtime on Debian testing](https://github.com/NVIDIA/nvidia-docker/issues/1447)
- [Docker plugin for Cockpit](https://github.com/mrevjd/cockpit-docker)
- [Bridged Host-VM Network](https://briantward.github.io/bridge-host-vm/)
- [Enabling the RPM Fusion repositories](https://docs.fedoraproject.org/en-US/quick-docs/setup_rpmfusion/)
- [Easy-RSA](https://wiki.archlinux.org/title/Easy-RSA)
- [Installing Kernel from Koji](https://docs.fedoraproject.org/en-US/quick-docs/kernel-installing-from-koji/)
- [Installing Podman and the NVIDIA Container Toolkit](https://docs.nvidia.com/ai-enterprise/deployment/rhel-with-kvm/latest/podman.html)
- [Installing the NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
