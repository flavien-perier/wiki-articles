---
title: Environnement Manjaro
type: WIKI
categories:
  - system
description: Installation d'un environnement de développement sous Manjaro.
author: Flavien PERIER <perier@flavien.io>
date: 2020-09-30 18:00
---

Cet article traite de la mise en place d'un poste de développeur sous Manjaro. L'objectif consiste à avoir un système d'exploitation stable et sécurisé qui réponde à un maximum d'usages.

![Desktop](https://medias.flavien.io/articles/manjaro/desktop.webp)

![Desktop Neofetch](https://medias.flavien.io/articles/manjaro/desktop-neofetch.webp)

## Installation du système

Pour ma part, je me base sur la version minimale de la distribution [Manjaro](https://manjaro.org/products/download/x86) avec l'environnement [XFCE](https://xfce.org/). Cet environnement est plus léger que [Gnome](https://www.gnome.org/) ou [KDE](https://kde.org/), mais présente néanmoins tous les avantages d'un véritable gestionnaire de bureau. Malgré sa légèreté, il n'y a pas de compromis sur les fonctionnalités.

Quant au choix de Manjaro, il s'agit d'une distribution de type rolling, c'est-à-dire qu'elle est constamment mise à jour et qu'on n’aura donc pas de réinstallation complète du système à faire toutes les quelques années pour le passage à la version majeure suivante. Ce type de distribution est assez adapté à des configurations desktop, mais complètement inadapté à des configurations serveurs, car les paquets et le noyau du système d'exploitation étant constamment mis à jour vers les dernières versions, des instabilités peuvent fréquemment survenir. Inacceptable pour un système de production, mais rarement vraiment bloquant (du moins pas longtemps, jusqu’à la mise à jour suivante) sur un pc personnel.

L'autre avantage de Manjaro est qu'elle est basée sur la distribution [Arch Linux](https://archlinux.org/). Cette dernière disposant d'une communauté très importante mettant à jour un [wiki](https://wiki.archlinux.org/) réputé comme étant très complet. Cette source de documentation peut donc servir à se débloquer dans de très nombreuses situations. L'avantage de Manjaro par rapport à Arch, repose essentiellement sur le fait que les paquets sont un minimum testés avant d'être publiés. Manjaro est donc de manière générale un peu plus stable que Arch.

Le live cd de Manjaro permet d'installer très simplement la distribution à travers une interface. Cependant, elle ne gère pas bien un aspect qui me semble essentiel pour un pc portable : le chiffrement du disque avec [LUKS](https://fr.wikipedia.org/wiki/LUKS). C'est pourquoi j'ai développé un script qui permet d'installer soit un Arch Linux (en exécutant le script sur le livecd de Arch Linux), soit un Manjaro (en exécutant le script sur le live cd de Manjaro) avec la prise en charge de LUKS intégré. Ce script réalisera une installation avec uniquement les paquets minimaux.

```bash
sudo su
curl https://sh.flavien.io/arch.sh | bash
```

Si l'installation est faite sur un Arch Linux, il peut être nécessaire de se connecter à internet via la WiFi. Voici la procédure :

```bash
systemctl start iwd
iwctl
device list # liste les interfaces wifi détectées

station wlan0 scan
station wlan0 get-networks

station wlan0 connect "SSID_NAME"
```

### Mise à jour de Manjaro

Maintenant que Manjaro est installé, nous allons le mettre à jour grâce à l'un des gestionnaires de paquets intégrés de la distribution. Pour ma part, j'utilise `pacman`, qui est le gestionnaire de paquets de la distribution Arch. Il est relativement difficile à utiliser et très peu intuitif, c'est pour cette raison que les développeurs de la distribution Manjaro ont rajouté un outil permettant de simplifier son utilisation `pamac`. Pour les utilisateurs venant d'une distribution basée sur [Debian](https://www.debian.org/), ou [RedHat](https://www.redhat.com/), il semblera sans aucun doute plus intuitif.

La raison pour laquelle j'utilise néanmoins `pacman` est qu'il offre beaucoup plus de possibilités que sa surcouche. Ce wiki peut néanmoins être suivi en recopiant les commandes `pacman` et par la suite utiliser à titre personnel `pamac`. Ce dernier étant simplement une surcouche, cela ne devrait pas poser de problème de compatibilité.

#### Quelques commandes Pacman

- Mise à jour de tous les paquets système :

```bash
sudo pacman -Syyu
```

- Installation d'un paquet :

```bash
sudo pacman -S <package_name>
```

- Suppression d'un paquet :

```bash
sudo pacman -Rsn <package_name>
```

- Recherche de paquet dans les dépôts :

```bash
sudo pacman -Ss <package_name>
```

- Recherche de paquets installés :

```bash
pacman -Qs <package_name>
```

- Recherche de paquets orphelins :

```bash
sudo pacman -Qdt
```

- Nettoyage du cache pacman :

```bash
sudo pacman -Scc
```

### Gestionnaires de paquets

La plupart des outils disposant d'une interface qui vont être installés dans ce wiki sont installés grâce à [Flatpak](https://www.flatpak.org/). Il s'agit d'un gestionnaire de paquets qui permet d'installer des applications avec un système d'isolation. Cela va permettre de garantir un certain niveau de sécurité pour des applications possédant une GUI.

```bash
sudo pacman -S flatpak
flatpak remote-add --user flathub https://flathub.org/repo/flathub.flatpakrepo
```

Pour ceux qui voudraient utiliser leur système pour faire du pentest, il est possible d'installer les repos de [BlackArch](https://www.blackarch.org/). Grâce à ces derniers, il sera possible d'installer la plupart des outils disponibles sur d'autres distributions orientées sécurités telles que [KaliLinux](https://www.kali.org/).

```bash
curl -s https://blackarch.org/strap.sh | sudo bash -
```

À d'autres moments, il sera nécessaire d'utiliser des paquets provenant de la communauté (les [AUR d'Arch Linux](https://aur.archlinux.org/)). Pour ce faire, il faut installer `yay` qui est un gestionnaire de paquets qui prend la succession de `yaourt`. Il est cependant important de noter que les AUR sont optimisés pour Arch Linux et peuvent venir avec certaines instabilités sur une distribution comme Manjaro.

YAY n'est pas directement disponible sur les repos de Manjaro, mais on peut le trouver sur ceux de BlackArch. L'alternative est de compiler directement le projet.

```bash
sudo pacman -S blackarch/yay

yay -Syyu
```

### Installation des headers

Parfois, certains logiciels vont avoir besoin des headers Linux afin d'être compilés. Il est donc bon d'avoir la dernière version de ces derniers installés sur sa machine.

```bash
sudo pacman -S linux$(uname -r | cut -f1,2 -d. | tr -d ".")-headers
```

### Configuration du réseau

À l'installation, Manjaro utilise [NetworkManager](https://networkmanager.dev/) qui permet de gérer le réseau de manière automatique. Cependant, le DNS inscrit dans le fichier `resolve.conf` sera automatiquement remplacé par celui fourni par le DHCP.

Avec le code suivant, nous allons forcer l'utilisation des DNS [Cloudflare](https://www.cloudflare.com/fr-fr/dns), [Mullvad](https://mullvad.net/) et [OpenNIC](https://www.opennic.org/).

```bash
mkdir -p /etc/NetworkManager/conf.d
cat << EOL > /etc/NetworkManager/conf.d/90-dns.conf
[main]
dns=systemd-resolved
EOL

cat << EOL > /etc/systemd/resolved.conf
[Resolve]
DNS=1.1.1.1 194.242.2.2 94.247.43.254
FallbackDNS=1.0.0.1 152.53.15.127
EOL

rm -f /etc/resolv.conf
ln -s /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf

systemctl enable --now systemd-resolved
systemctl enable --now NetworkManager
```

### Configuration du Shell

Pour configurer mon shell, j'ai développé un script que je maintiens sur github : [linux-shell-configuration](https://github.com/flavien-perier/linux-shell-configuration).

Ce dernier introduit plusieurs raccourcis ainsi que des configurations pour les Shells [bash](https://www.gnu.org/software/bash/), [fish](https://fishshell.com/) et [zsh](https://www.zsh.org/).

Pour l'installer, il suffit de taper la ligne de commande :

```bash
curl -s https://sh.flavien.io/shell.sh | sudo bash -
```

### Apparence

Sans plus entrer dans les détails, j'utilise personnellement le thème [Sweet Dark](https://www.xfce-look.org/p/1253385/) avec le pack d'icônes [Sweet Rainbow](https://www.opendesktop.org/p/1284047/) ainsi que les polices de caractères de [JetBrains](https://www.jetbrains.com/lp/mono/) qui ont été pensées pour être optimisées pour le développement.

Pour mettre en place ma configuration, il suffit d'exécuter le script :

```bash
curl -s https://sh.flavien.io/desktop.sh | bash -
```

Le thème `Sweet Dark` étant un thème [GTK](https://www.gtk.org/), les applications développées avec [QT](https://www.qt.io/) ne sont pas compatibles. Étant donné que les applications QT que j'utilise passent toutes par flatpak, j'installe simplement le thème [Adwaita](https://www.gnomelibre.fr/tag/adwaita/) sur cet environnement.

```bash
flatpak install --user org.kde.KStyle.Adwaita
```

Pour rendre accessibles les thèmes, icônes et polices pour les applications flatpak il suffit de taper les commandes :

```bash
flatpak override --user --reset

flatpak override --user --filesystem=$HOME/.local/share/fonts
flatpak override --user --filesystem=$HOME/.fonts
flatpak override --user --filesystem=$HOME/.local/share/icons
flatpak override --user --filesystem=$HOME/.icons
flatpak override --user --filesystem=$HOME/.local/share/themes
flatpak override --user --filesystem=$HOME/.themes

flatpak override --user --env=GTK_THEME="Sweet-Dark-v40"
flatpak override --user --env=ICON_THEME="Sweet-Rainbow"
```

Pour les fonds d'écran, [voici ma liste hébergée sur ProtonDrive](https://drive.proton.me/urls/5F3HDWAH2W#2PufaLh9EyUV).

### Nommage des dossiers

Pour des questions d'habitude, il est souvent plus simple d'utiliser la convention de nommage des dossiers en anglais. Pour les renommer dans XFCE, il est possible d'utiliser les commandes suivantes :

```bash
echo "en_US" > ~/.config/user-dirs.locale

mv ~/Bureau ~/Desktop
mv ~/Documents ~/Documents
mv ~/Téléchargements ~/Downloads
mv ~/Musique ~/Music
mv ~/Images ~/Pictures
mv ~/Vidéos ~/Videos
mv ~/Public ~/Public
mv ~/Modèles ~/Templates

echo 'XDG_DESKTOP_DIR="$HOME/Desktop"
XDG_DOCUMENTS_DIR="$HOME/Documents"
XDG_DOWNLOAD_DIR="$HOME/Downloads"
XDG_MUSIC_DIR="$HOME/Music"
XDG_PICTURES_DIR="$HOME/Pictures"
XDG_VIDEOS_DIR="$HOME/Videos"
XDG_PUBLICSHARE_DIR="$HOME/Public"
XDG_TEMPLATES_DIR="$HOME/Templates"' | tee ~/.config/user-dirs.dirs
```

### Installation de l'antivirus

Pour garantir un niveau de sécurité minimal, la présence d'un antivirus est nécessaire (même sous Linux). [Clamav](https://www.clamav.net/) n'est pas forcément le plus performant du marché, mais il est très léger, configurable et très utilisé par la communauté Linux :

```bash
sudo pacman -S clamav

sudo freshclam 

sudo systemctl enable --now clamav-daemon
```

### Mise en place d'un pare-feu

Autre composante importante de la politique de sécurité, le pare-feu. L'objectif va être ici de limiter au strict minimum les interactions avec le réseau. Malheureusement, certains logiciels tels que Discord nécessitent de grandes plages d'ouverture de port, ce qui réduit la sécurité du système. Un compromis est de n'autoriser les connexions à ces plages de port qu'à l'utilisateur principal. Il ne faut donc pas hésiter à supprimer ces règles si les programmes auxquels elles se rapportent ne sont pas installés.

Pour faire cela, nous allons utiliser le pare-feu `nftables` intégré à la plupart des distributions Linux.

```bash
sudo pacman -S nftables

sudo su

cat << 'EOL' | sudo tee /etc/nftables.conf
#!/usr/sbin/nft -f

# Recreate only this table, Docker iptables-nft rules are left untouched.
destroy table inet filter

table inet filter {
    # Private networks
    define PRIVATE_NETS = { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 }

    chain input {
        type filter hook input priority filter; policy drop;

        # Allow already established connections, drop invalid
        ct state vmap { established : accept, related : accept, invalid : drop }

        # Allow loopback
        iifname "lo" accept

        # Drop TCP packets that are new and are not SYN
        tcp flags & (syn|ack|fin|rst) != syn ct state new drop

        # Drop SYN packets with suspicious MSS value
        ct state new tcp option maxseg size 1-535 drop
        ct state new tcp option maxseg missing drop

        # Block packets with bogus TCP flags
        tcp flags & (fin|syn|rst|psh|ack|urg) == 0 drop
        tcp flags & (fin|syn) == (fin|syn) drop
        tcp flags & (syn|rst) == (syn|rst) drop
        tcp flags & (fin|rst) == (fin|rst) drop
        tcp flags & (fin|ack) == fin drop
        tcp flags & (ack|urg) == urg drop
        tcp flags & (ack|psh) == psh drop
        tcp flags & (fin|syn|rst|psh|ack|urg) == (fin|syn|rst|psh|ack|urg) drop
        tcp flags & (fin|syn|rst|psh|ack|urg) == (fin|psh|urg) drop
        tcp flags & (fin|syn|rst|psh|ack|urg) == (syn|fin|psh|urg) drop
        tcp flags & (fin|syn|rst|psh|ack|urg) == (syn|rst|ack|fin|urg) drop

        # Drop IPv4 fragments (non-first fragments)
        ip frag-off & 0x1fff != 0 drop

        # Limit connections per source IP
        meta l4proto tcp ct count over 111 reject with tcp reset

        # Limit RST packets
        tcp flags & rst == rst limit rate 2/second burst 2 packets accept
        tcp flags & rst == rst drop

        # Open ports

        ## dhcp
        udp sport 67-68 udp dport 67-68 ip daddr $PRIVATE_NETS accept

        ## Steam (Remote Play)
        udp dport 27031-27036 accept
        tcp dport 27036 accept

        ## Synergy
        tcp dport 24800 ip daddr $PRIVATE_NETS accept

        # Drop other new TCP connections
        meta l4proto tcp ct state new drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;

        # Allow already established connections, drop invalid
        ct state vmap { established : accept, related : accept, invalid : drop }

        # Drop IPv4 fragments (non-first fragments)
        ip frag-off & 0x1fff != 0 drop

        # Docker & libvirt containers/VMs (they manage their own filtering rules)
        iifname { "docker*", "br-*", "virbr*", "veth*" } accept
        oifname { "docker*", "br-*", "virbr*", "veth*" } accept
    }

    chain output {
        type filter hook output priority filter; policy drop;

        # Allow already established connections
        ct state established,related accept

        # Allow loopback
        oifname "lo" accept

        # Allow PING to user
        icmp type echo-request meta skuid 1000 accept

        # Open ports

        ## dns
        udp dport 53 ip daddr { 1.1.1.1, 1.0.0.1, 194.242.2.2, 94.247.43.254, 152.53.15.127 } accept

        ## dhcp
        udp sport 67-68 udp dport 67-68 ip daddr $PRIVATE_NETS accept

        ## ntp
        udp dport 123 accept

        ## http/s
        tcp dport { 80, 443 } accept

        ## quic
        udp dport { 80, 443 } accept

        ## ssh
        tcp dport 22 meta skuid 1000 accept

        ## ftp
        tcp dport 21 meta skuid 1000 accept

        ## wol
        udp dport 7 meta skuid 1000 accept

        ## whoIs
        tcp dport 43 meta skuid 1000 accept

        ## mail (Outlook)
        tcp dport { 587, 993 } meta skuid 1000 accept

        ## vpn
        oifname { "tun*", "wg*", "proton*" } accept
        ### OpenVPN
        meta l4proto { tcp, udp } th dport 1194 accept
        ### WireGuard
        udp dport 51820 accept
        ### IKEv2
        udp dport { 500, 4500 } accept

        ## Discord
        tcp dport { 2053, 2083, 2087, 2096, 8443 } meta skuid 1000 accept
        udp dport 19294-19344 meta skuid 1000 accept
        udp dport 50000-50032 meta skuid 1000 accept

        ## Steam (Remote Play)
        udp dport 27000-27100 meta skuid 1000 accept

        ## Moonlight
        tcp dport { 47984, 47989, 48010 } meta skuid 1000 accept
        udp dport { 47998, 47999, 48000, 48002, 48010 } meta skuid 1000 accept

        ## Ollama
        tcp dport 11434 meta skuid 1000 accept

        ## Synergy
        tcp dport 24800 ip daddr $PRIVATE_NETS meta skuid 1000 accept

        # SMB (rules added dynamically by the smb script)
        jump smb
    }

    # SMB chain (rules added dynamically by the smb script)
    chain smb {
    }
}
EOL

sudo systemctl enable --now nftables
```

Enfin, nous allons ajouter quelques commandes :

- `firewall stop`: Pour désactiver la protection.
- `firewall start`: Pour réactiver la protection.
- `firewall input-stop`: Pour désactiver la protection pour le trafic entrant.
- `firewall output-stop`: Pour désactiver la protection pour le trafic sortant.
- `firewall full-start`: Pour recharger la configuration depuis le fichier.
- `firewall full-stop`: Pour vider complètement le pare-feu.
- `firewall allow-local`: Pour autoriser l'accès aux réseaux locaux pour l'utilisateur courant.

```bash
chmod 700 ~/bin

echo '#!/bin/bash

USER_ID=$(id -u)

case $1 in
start)
  sudo nft -f /etc/nftables.conf
;;
stop)
  sudo nft insert rule inet filter input accept
  sudo nft insert rule inet filter forward accept
  sudo nft insert rule inet filter output accept
;;
input-stop)
  sudo nft insert rule inet filter input accept
;;
output-stop)
  sudo nft insert rule inet filter output accept
;;
full-start)
  sudo nft -f /etc/nftables.conf
;;
full-stop)
  sudo nft flush ruleset
;;
allow-local)
  sudo nft add rule inet filter output meta l4proto { tcp, udp } ip daddr { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 } meta skuid $USER_ID accept
;;
*)
  echo "Usage: firewall (start|stop|input-stop|output-stop|full-start|full-stop|allow-local)"
  exit 1
;;
esac' | tee ~/bin/firewall

chmod 500 ~/bin/firewall
chmod 500 ~/bin
```

## Outils de développement

Je fais personnellement le choix d'installer mes différents outils directement au niveau de mon système et non pas dans des conteneurs Flatpak. S'agissant de mes outils de travail, je fais cela afin de réduire au maximum les désagréments que pourrait causer la non-accessibilité d'une ressource du système depuis un conteneur. Il est cependant possible d'installer la plupart de ces outils à travers Flatpak.

### [Mise](https://mise.jdx.dev/)

Mise (pour "mise en place") est un outil permettant de définir son environnement de dev de manière assez simple.

Son avantage principal est qu'il est possible de mettre un fichier `mise.toml` à la racine d'un projet et de préciser à l'intérieur la version des outils que l'on veut utiliser (par exemple la version de Node.js, de Java...). Quand on arrive dans le dossier à la suite d'un `cd`, Mise modifie automatiquement le `$PATH` et les variables d'environnement pour qu'on ait uniquement les versions des outils requises par le projet.

```bash
sudo pacman -S mise

# Java
mise use -g java@oracle-graalvm-25
mise use -g maven@latest
mise use -g mvnd@latest
mise use -g gradle@latest

# Node.js
mise use -g node@lts
mise use -g npm@latest

# Rust
mise use -g rust@stable

# Go
mise use -g go@latest
```

Pour que Mise soit capable de charger automatiquement les configurations des environnements en arrivant dans un dossier, il est nécessaire de l'ajouter à ses différents shells :

```bash
chmod u+w ~/.bashrc ~/.zshrc ~/.config/fish/config.fish
echo 'eval "$(/usr/bin/mise activate bash)"' >> ~/.bashrc
echo 'eval "$(/usr/bin/mise activate zsh)"' >> ~/.zshrc
echo '/usr/bin/mise activate fish | source' >> ~/.config/fish/config.fish
chmod u-w ~/.bashrc ~/.zshrc ~/.config/fish/config.fish
```

Pour mettre à jour les versions des outils gérés par Mise :

```bash
mise upgrade
```

Pour lister ce qui est installé avec Mise :

```bash
mise ls
```

### Outils [JetBrains](https://www.jetbrains.com/)

Disposant d'un pack [JetBrains](https://www.jetbrains.com/) complet, il m'est possible d'installer les différents IDEs de l'entreprise à partir de la [JetBrains toolbox](https://www.jetbrains.com/toolbox-app/). C'est à travers cette interface qu'il est par la suite possible d'installer [Intellij](https://www.jetbrains.com/idea/), [Clion](https://www.jetbrains.com/fr-fr/clion/), [PyCharm](https://www.jetbrains.com/pycharm/), [DataGrip](https://www.jetbrains.com/datagrip/)... et de les maintenir à jour.

```bash
sudo pacman -S gnome-keyring fakeroot
yay -S jetbrains-toolbox
```

Il est également possible d'utiliser GraalVM pour lancer ces différentes IDEs, ce qui aura un impact extrêmement positif sur leurs performances.

### [NeoVim](https://neovim.io/)

NeoVim est une version améliorée de l'IDE en ligne de commande [Vim](https://www.vim.org/) qui est lui-même une version évoluée de [VI](https://ex-vi.sourceforge.net/).

Tout comme Vim, NeoVim offre la possibilité d'être enrichi grâce à une mécanique de plugins.

Cependant, il peut être long et fastidieux de mettre en place un environnement et de trouver les plugins qui vont réellement nous faciliter la vie.

C'est pourquoi j'utilise personnellement un ensemble de plugins nommé LazyVim, qui permet d'ajouter à NeoVim de nombreuses fonctionnalités, de quoi en faire un véritable IDE.

```bash
sudo pacman -S neovim gcc

rm -Rf ~/.config/nvim
git clone -q --depth 1 -- https://github.com/LazyVim/starter ~/.config/nvim
```

### [VisualStudio code](https://code.visualstudio.com/)

Sur les dépôts pacman, il n'y a pas de trace de [Microsoft VisualStudio Code](https://code.visualstudio.com/). En revanche, on peut trouver un fork nommé [Code OSS](https://appimage.github.io/Code_OSS/) sur lequel les traceurs Microsoft ont été enlevés et les composants propriétaires remplacés (le logo par exemple). Ce fork est également compatible avec la plupart des extensions de l'IDE de base.

```bash
sudo pacman -S code

code --install-extension ms-azuretools.vscode-docker
code --install-extension ms-kubernetes-tools.vscode-kubernetes-tools

code --install-extension JetBrains.intellij-server
code --install-extension ms-vscode.hexeditor
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
code --install-extension redhat.vscode-xml
code --install-extension redhat.vscode-yaml
code --install-extension redhat.ansible
code --install-extension efoerster.texlab

code --install-extension arjun.swagger-viewer
code --install-extension janisdd.vscode-edit-csv
code --install-extension naumovs.color-highlight

code --install-extension k--kato.intellij-idea-keybindings
```

### [Claude Code](https://www.claude.com/product/claude-code)

Claude Code est l'agent d'aide au développement développé par [Anthropic](https://www.anthropic.com/). Il est actuellement l'outil de ce genre le plus avancé du marché. Son seul petit problème pourrait être son prix... Avec un abonnement à 20€ par mois on peut avoir un assistant assez vite limité, mais à partir de 100€ par mois on a accès à un assistant très avancé pouvant nous aider dans des tâches très complexes. 

```bash
sudo pacman -S debugedit
yay -S claude-code
claude install

sudo pacman -S socat
npm install -g @anthropic-ai/sandbox-runtime
```

Pour améliorer son usage de Claude Code, il peut être intéressant de rajouter différents plugins. Il existe différents types d'extensions pour cet outil :

- Les [LSP](https://fr.wikipedia.org/wiki/Language_Server_Protocol) (Language Server Protocol) : Il s'agit d'un type de module habituellement utilisé par les IDEs pour interpréter un langage. Utilisé dans Claude cela permet d'avoir une vérification syntaxique plus formelle :

```bash
claude plugin install kotlin-lsp@claude-plugins-official
claude plugin install jdtls-lsp@claude-plugins-official
claude plugin install typescript-lsp@claude-plugins-official
claude plugin install rust-analyzer-lsp@claude-plugins-official
claude plugin install gopls-lsp@claude-plugins-official
claude plugin install pyright-lsp@claude-plugins-official

sudo pacman -S typescript-language-server rust-analyzer gopls pyright
yay -S kotlin-lsp-bin jdtls
```

- Les [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) : Il s'agit d'un standard défini par Anthropic permettant à un agent IA de piloter un outil. Dans une entreprise, il peut par exemple être intéressant de laisser la possibilité à un agent de contrôler son serveur GitLab :

```bash
sudo pacman -S glab
claude mcp add --transport stdio gitlab -- glab mcp serve

claude plugin install playwright@claude-plugins-official
claude plugin install atlassian@claude-plugins-official
claude plugin install figma@claude-plugins-official
```

- Les [Skills](https://agentskills.io/) : Il s'agit d'un autre standard du monde de l'IA permettant de préenregistrer un context avec des prompts, des agents, des outils...

```bash
claude plugin install superpowers@claude-plugins-official
claude plugin install code-simplifier@claude-plugins-official
claude plugin install code-review@claude-plugins-official
claude plugin install frontend-design@claude-plugins-official
```

Dans la liste des outils on peut rajouter [Playwright](https://playwright.dev/). Il s'agit initialement d'un framework de test front, mais grâce à son MCP, claude va pouvoir contrôler un navigateur. Malheureusement ça va être compliqué à faire fonctionner avec un navigateur sandboxé par flatpak. On va donc installer un navigateur chromium directement sur l'OS pour que claude puisse facilement y accéder.

```bash
sudo pacman -S chromium
npm install -g playwright
npx playwright install chromium
npx @playwright/mcp install-browser chrome-for-testing
```

Ensuite, on peut ajouter un peu de configuration à Claude peut supporter de nombreux paramètres. Voici un exemple de configuration pour activer le sandboxing, réduire la télémétrie et limiter les interactions inutiles avec l'utilisateur :

```bash
echo '{
  "companyAnnouncements": [
    "flavien.io configuration"
  ],

  "spinnerTipsEnabled": true,

  "env": {
    "CLAUDE_CODE_NO_FLICKER": "1"
  },

  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "failIfUnavailable": true,
    "network": {
      "allowLocalBinding": true,
      "allowedDomains": [ 
        "figma.com",
        "*.figma.com",
        "registry.npmjs.org",
        "registry.yarnpkg.com",
        "repo.maven.apache.org",
        "proxy.golang.org",
        "sum.golang.org"
      ]
    },
    "excludedCommands": [
      "git *",
      "docker *",
      "podman *"
    ],
    "filesystem": {
      "allowWrite": [
        "~/.m2",
        "~/.npm"
      ]
    }
  },

  "enabledPlugins": {
    "kotlin-lsp@claude-plugins-official": true,
    "jdtls-lsp@claude-plugins-official": true,
    "typescript-lsp@claude-plugins-official": true,
    "rust-analyzer-lsp@claude-plugins-official": true,
    "gopls-lsp@claude-plugins-official": true,
    "pyright-lsp@claude-plugins-official": true,
    "playwright@claude-plugins-official": true,
    "superpowers@claude-plugins-official": true,
    "code-simplifier@claude-plugins-official": true,
    "code-review@claude-plugins-official": true,
    "frontend-design@claude-plugins-official": true
  },

  "permissions": {
    "allow": [
      "Bash(cd:*)",
      "Bash(ls:*)",
      "Bash(tree:*)",
      "Bash(find:*)",
      "Bash(touch:*)",
      "Bash(wc:*)",
      "Bash(echo:*)",
      "Bash(printf:*)",
      "Bash(grep:*)",
      "Bash(awk:*)",
      "Bash(sed:*)",
      "Bash(sort:*)",
      "Bash(uniq:*)",
      "Bash(jq:*)",
      "Bash(head:*)",
      "Bash(tail:*)",
      "Bash(git:*)",
      "Bash(docker:*)",
      "Bash(java:*)",
      "Bash(mvn:*)",
      "Bash(mvnd:*)",
      "Bash(node:*)",
      "Bash(npm:*)",
      "Bash(pnpm:*)",
      "Bash(yarn:*)",
      "Bash(python:*)",
      "Bash(python3:*)",
      "Bash(cargo:*)",
      "Bash(go:*)"
    ],
    "ask": [
      "Bash(dangerouslyDisableSandbox:true)"
    ],
    "deny": [
      "Read(//**/.env)",
      "Read(//**/.env.*)",
      "Read(~/.ssh/**)",
      "Bash(sudo:*)",
      "Bash(pacman:*)",
      "Bash(yay:*)",
      "Bash(dnf:*)",
      "Bash(yum:*)",
      "Bash(apk:*)",
      "Bash(apt:*)",
      "Bash(apt-get:*)",
      "Bash(dpkg:*)",
      "Bash(flatpak:*)",
      "Bash(docker-compose:*)"
    ]
  }
}' | tee ~/.claude/settings.json
```

Utilisant fish dans la vie de tous les jours, ma session Claude devrait se retrouver également obligé d'utiliser ce shell. Pour résoudre le problème, il suffit d'écrire un petit wrapper permettant d'obliger le lancement de Claude à travers zsh (qui est beaucoup mieux supporté par l'agent) :

```bash
# Create wrapper
chmod 700 ~/bin

echo '#!/bin/zsh

SHELL="/bin/zsh" zsh -lc "claude --permission-mode auto $@"
' | tee ~/bin/claude-zsh

chmod 500 ~/bin/claude-zsh
chmod 500 ~/bin

# Create alias
chmod 600 ~/.alias

echo 'alias claude="claude-zsh"' >> ~/.alias

chmod 400 ~/.alias
```

### [Open Code](https://opencode.ai/)

Un client open source permettant d'utiliser n'importe quel backend d'IA (ChatGPT, Gemini, Claude, Ollama...) pour effectuer des tâches de code. C'est un équivalent de Claude Code relativement compatible avec ce dernier dans l'ensemble (il interprète les fichiers Claude.md et utilise les agents de ce dernier).

```bash
sudo pacman -S opencode
```

Pour utiliser OpenCode avec un serveur Ollama local, il suffit de rajouter la configuration suivante :

```bash
mkdir -p ~/.config/opencode

echo '{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://192.168.1.XXX:11434/v1"
      },
      "models": {
        "llama4": {
          "name": "llama4:16x17b"
        },
        "qwen3-coder-next": {
          "name": "qwen3-coder-next:latest"
        }
      }
    }
  }
}' > ~/.config/opencode/opencode.json
```

De la même façon que pour claude-code, si on utilise opencode depuis un shell fish, on peut rencontrer des problèmes liés au fait que l'agent ne va pas utiliser bash ou zsh (et donc un shell qui respecte moins les standards POSIX).

```bash
# Create wrapper
chmod 700 ~/bin

echo '#!/bin/zsh

SHELL="/bin/zsh" zsh -lc "opencode $@"
' | tee ~/bin/opencode-zsh

chmod 500 ~/bin/opencode-zsh
chmod 500 ~/bin

# Create alias
chmod 600 ~/.alias

echo 'alias opencode="opencode-zsh"' >> ~/.alias

chmod 400 ~/.alias
```

### Android ADB

Pour ceux qui travaillent de près ou de loin avec [Android](https://www.android.com/), l'outil [ADB](https://developer.android.com/studio/command-line/adb) est indispensable.

```bash
sudo pacman -S android-tools android-udev
```

Le package contient deux commandes :

- `adb`: Qui permet de piloter son téléphone (accès aux logs, au shell, possibilité de déposer ou récupérer des fichiers, d'installer des apps...).
- `fastboot` Qui permet de piloter le secteur de boot du téléphone. C'est lui qu'on utilise notamment pour flasher un nouvel OS.

Quelques commandes utiles :

- `adb usb`: Permet de connecter son téléphone en USB.
- `adb shell`: Accès en ligne de commandes au téléphone.
- `adb logcat`: Accès aux logs du téléphone.
- `adb install app.apk`: Permet d'installer une application sur son téléphone depuis son pc.
- `adb pull remote/file local/file`: Permet de récupérer un fichier stocké sur le téléphone.
- `adb push local/file remote/file`: Permet de pousser un fichier stocké sur son pc.

### [Ansible](https://www.redhat.com/en/ansible-collaborative)

Ansible est un outil développé par RedHat permettant de faire de l'IaC (Infrastructure as Code). C'est-à-dire permettre de source contrôler la configuration de serveur et donc de la rendre reproductible.

Ansible a une philosophie basée sur les états, on ne va donc pas écrire de façon à dire "install nginx", mais plutôt "vérifie que nginx est bien installé". Ce qui signifie qu'Ansible ne refera pas une opération qui a déjà été faite et va donc limiter la plupart des erreurs liées au fait de rejouer un script qui a déjà été exécuté.

Pour l'installer rien de plus simple :

```bash
sudo pacman -S ansible
```

Pour exécuter un playbook ansible :

```bash
ansible-playbook playbooks/playbook.yml
```

## Installation de [Docker](https://www.docker.com/) et [Podman](https://podman.io/)

Pour installer Docker :

```bash
sudo pacman -S docker docker-buildx docker-compose

sudo mkdir -p /etc/docker
echo '{
  "firewall-backend": "nftables",
  "features": {
    "buildkit" : true
  }
}' | sudo tee /etc/docker/daemon.json

echo 'net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1' | sudo tee /etc/sysctl.d/99-docker-forward.conf
sudo sysctl --system

sudo systemctl enable --now docker

sudo groupadd docker

echo 'alias docker="sudo docker"' >> $HOME/.alias
```

Pour installer Podman :

```bash
sudo pacman -S podman

sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 $USER

podman system migrate
```

### Installation de [K3s](https://k3s.io/)


K3s est une implémentation légère de [Kubernetes](https://kubernetes.io/). Elle va permettre d'effectuer des tests directement depuis un environnement de développement.

```bash
curl -sfL https://get.k3s.io | sh -

sudo systemctl disable k3s
```

## Utilisation de [KVM](https://www.linux-kvm.org/page/Main_Page)

Avant de commencer, il est indispensable de vérifier au préalable que la virtualisation est activée au niveau du BIOS de la machine hôte. Si ce n'est pas le cas, il sera impossible d'utiliser [KVM](https://www.linux-kvm.org/page/Main_Page) (Kernel-based Virtual Machine).

Il existe dans l'univers Linux de nombreuses solutions de virtualisation. Cependant, le choix de KVM plutôt qu'une autre repose sur le fait qu'il s'agisse d'un hyperviseur de niveau 1, ce qui signifie qu'il est directement intégré au niveau du noyau du système d'exploitation. Cette solution est donc particulièrement efficace dans un environnement Linux.

```bash
sudo pacman -S virt-manager pipewire-jack qemu-full vde2 ebtables dnsmasq openbsd-netcat x11-ssh-askpass

sudo systemctl enable --now libvirtd.service

sudo usermod -a -G libvirt $USER
sudo usermod -a -G kvm $USER
```

Par la suite pour récupérer une image Windows, il faut se rendre sur [le site officiel de Microsoft](https://www.microsoft.com/en-us/software-download/windows11) et télécharger l'image ISO du système d'exploitation.

L'outil `virt-manager` va permettre de manager les différentes machines virtuelles à travers une interface. Il fournit également un certain nombre de profils déjà configurés pour faciliter la mise en place de Machines virtuelles avec des configurations complexes (comme c'est le cas d'un Windows 11 avec son TPM).

Pour installer facilement des Machines virtuelles en ligne de commande, il est aussi possible d'utiliser le script [Quickemu](https://github.com/quickemu-project/quickemu) avec la commande suivante :

```bash
yay -S quickemu
```

Par la suite pour créer une machine virtuelle MacOsX, il suffira de taper la commande :

```bash
quickget macos big-sur
quickemu --fullscreen --display spice --vm macos-big-sur.conf
```

### Partage de dossier

SMB avec son implémentation [Samba](https://www.samba.org/) est une solution qui peut s'avérer indispensable quand il s'agit de transférer des fichiers d'une machine à l'autre. Cependant, ce protocole très utilisé est très prisé par les hackers. Installer un serveur Samba directement sur sa machine hôte afin de partager des fichiers avec une machine virtuelle ne semble donc pas être une bonne solution. Une alternative plus sécurisée consiste simplement à utiliser une implémentation de Samba pour Docker. De cette façon, en cas de vulnérabilité, le système hôte n'est pas exposé, son arborescence non plus et pas même les utilisateurs.

Le script suivant permet d'exposer facilement le dossier `~/Public` sur un lecteur Samba (à travers un conteneur Docker pour plus de sécurité) :

```bash
chmod 700 ~/bin

echo '#!/bin/bash

case $1 in
start)
    sudo nft add rule inet filter smb udp dport { 137, 138 } accept
    sudo nft add rule inet filter smb tcp dport 139 accept
    sudo nft add rule inet filter smb meta l4proto { tcp, udp } th dport 445 accept

    sudo docker run --rm -d --name smb -p 137:137/udp -p 138:138/udp -p 139:139 -p 445:445 -p 445:445/udp -v $HOME/Public:/share/folder elswork/samba -u "1000:1000:$USER:$USER:password" -s "Public:/share/folder:rw:$USER"
    sudo docker logs smb
;;
stop)
    sudo nft flush chain inet filter smb

    sudo docker rm -f smb
;;
*)
    echo "Usage: smb (start|stop)"
    exit 1
;;
esac' | tee ~/bin/smb

chmod 500 ~/bin/smb
chmod 500 ~/bin
```

Avec ce script, il suffit de taper les commandes `smb start` ou `smb stop` afin d'activer ou désactiver le partage de fichier. De plus, le script va se charger d'ouvrir ou fermer dynamiquement les ports utilisés au niveau du firewall.

### Copie de disque

Les disques utilisés par Qemu sont par défaut au format `qcow2`, ce format a l'avantage d'adapter sa taille sur disque en fonction de ce qu'il va contenir. Cependant, dans le cas où on supprime des fichiers volumineux dans le disque virtuel, sa taille réservée sur le disque physique ne diminue pas. Il peut alors être bon de réécrire le disque afin de réoptimiser sa structure. Pour ce faire, il suffit d'utiliser la commande :

```bash
qemu-img convert -O qcow2 old.qcow2 new.qcow2
```

## Logiciels

### [KeePassXC](https://keepassxc.org/)

KeePassXC est pour moi un composant central dans mon architecture de sécurité. Non seulement il stocke la totalité des mots de passe de mes comptes, mais il contient aussi mes différentes clés pour mes connexions SSH (GitHub et GitLab comprises). Le lien de démarrage que je propose permet donc de rajouter au logiciel l'autorisation d'accéder aux clés SSH du système.

```bash
flatpak install --user org.keepassxc.KeePassXC

cat << EOL > ~/.local/share/applications/org.keepassxc.KeePassXC.desktop
[Desktop Entry]
Name=KeePassXC
GenericName=Password Manager
GenericName[fr]=Gestionnaire de mot de passe
Comment=Community-driven port of the Windows application “KeePass Password Safe”
Exec=/usr/bin/flatpak run --socket=ssh-auth --branch=stable --arch=x86_64 --command=keepassxc --file-forwarding org.keepassxc.KeePassXC @@ %f @@
Icon=keepassxc
StartupWMClass=keepassxc
StartupNotify=true
Terminal=false
Type=Application
Categories=Utility;Security;Qt;
MimeType=application/x-keepass2;
X-Flatpak=org.keepassxc.KeePassXC
EOL
```

### [Firefox](https://www.mozilla.org/fr/firefox/new/)

Par défaut, Manjaro utilise une version de Firefox installée directement sur l'os. Cela n'est pas réellement recommandé. C'est pourquoi nous allons la remplacer par une version Flatpak.

```bash
sudo pacman -Rsn firefox manjaro-browser-settings
flatpak install --user org.mozilla.firefox
```

### [Brave Browser](https://brave.com/)

Brave Browser est un énième navigateur basé sur [Chromium](https://www.chromium.org/). Cependant, contrairement à la plupart des alternatives, il est orienté vie privée. Malheureusement, certains sites (très rares) ne fonctionnent pas sur Firefox, il est donc toujours pertinent d'avoir un navigateur de la famille Chrome sous la main pour ce type de situation.

```bash
flatpak install --user com.brave.Browser
```

### [TorBrowser](https://www.torproject.org/)

Pour accéder au réseau Tor.

```bash
flatpak install --user org.torproject.torbrowser-launcher
```

### [W3m](http://w3m.sourceforge.net/)

Parfois, il peut être pratique de disposer d'un navigateur en ligne de commande. Pour du scripting, ou tout simplement pour rechercher : "comment réparer ses drivers Nvidia sous Linux".

```bash
sudo pacman -S w3m
```

### [ProtonMail](https://protonmail.com/)

Quand on utilise Linux, les notions de sécurité et de vie privée sont importantes. Donc, utiliser une boîte e-mail sécurisée ça l'est tout autant. Le ProtonMailBridge permet de se connecter de manière sécurisée à son compte ProtonMail avec un client lourd de messagerie telle que Thunderbird.

```bash
sudo pacman -S libfido2 gnome-keyring
flatpak install --user ch.protonmail.protonmail-bridge
```

Il est à noter que le ProtonMail Bridge peut démarrer en réduit. Pour ce faire, utilisez cette commande :

```bash
flatpak run --branch=stable --arch=x86_64 --command=protonmail-bridge ch.protonmail.protonmail-bridge  --no-window
```

### [ProtonVPN](https://protonvpn.com/)

Durant longtemps, il était possible d'utiliser un client ProtonVPN en ligne de commande. Malheureusement, cela n'est plus possible maintenant qu'il existe une interface. Cette dernière est néanmoins relativement pratique et disponible sur flathub.

```bash
sudo pacman -S openvpn openresolv libnatpmp
sudo wget "https://raw.githubusercontent.com/ProtonVPN/scripts/master/update-resolv-conf.sh" -O "/etc/openvpn/update-resolv-conf"
sudo chmod +x "/etc/openvpn/update-resolv-conf"
flatpak install --user com.protonvpn.www
```

Par défaut, le p2p ne va pas fonctionner en upload. La commande suivante va permettre de créer un mapping de port avec le serveur VPN. Il n'y aura plus qu'à donner le port dans la configuration de transmission pour pouvoir uploader.

```bash
while true ; do date ; natpmpc -a 1 0 udp 60 -g 10.2.0.1 && natpmpc -a 1 0 tcp 60 -g 10.2.0.1 || { echo -e "ERROR with natpmpc command \a" ; break ; } ; sleep 45 ; done
```

### [Thunderbird](https://www.thunderbird.net/fr/)

Pour les utilisateurs du ProtonMailBridge, il faut penser à désactiver la sécurité pour le SMTP entre Thunderbird et le bridge. Il semblerait que Thunderbird n'autorise plus du tout les certificats autosignés générés par le Bridge pour les messages sortants.

```bash
flatpak install --user org.mozilla.thunderbird_esr
```

### [Discord](https://discord.com/)

Discord est sûrement l'application de communication la plus populaire du moment. Elle est cependant développée en JavaScript dans un conteneur [Electron](https://www.electronjs.org/) et ne se soucie pas vraiment des utilisateurs Linux. Un patch du nom de [Vencord](https://vencord.dev/) a donc été développé par la communauté afin d'améliorer la performance de l'application et enlever plusieurs options de tracking.

```bash
flatpak install --user dev.vencord.Vesktop
```

Pour lancer Discord en mode réduit il est possible d'utiliser la ligne de commande suivante :

```bash
flatpak run --branch=stable --arch=x86_64 --command=startvesktop dev.vencord.Vesktop --start-minimized
```

### [Matrix](https://matrix.org/)

Matrix est un protocole de communication ouvert qui supporte aussi bien les conversations écrites qu'en audio/vidéo. Il existe plusieurs implémentations, mais la plus populaire est nommée Matrix (Il s'agit de l'implémentation officielle).

```bash
flatpak install --user im.riot.Riot
```

### [Eye of GNOME](https://github.com/GNOME/eog)

La visionneuse d'image de Gnome. Elle est plutôt simple à utiliser et affiche les métadonnées des images (heure, position GPS si disponible...).

```bash
flatpak install --user org.gnome.eog
```

### [Gimp](https://www.gimp.org/)

Le célèbre éditeur d'images bitmap très complet et très adapté pour la retouche de photo. Mon seul problème avec ce logiciel est son ergonomie.

```bash
flatpak install --user org.gimp.GIMP
```

### [Upscayl](https://github.com/upscayl/upscayl)

Logiciel permettant d'agrandir des images grâce à un modèle d'intelligence artificielle. Il a l'avantage de s'exécuter sur la carte graphique locale et non sur un serveur distant.

```bash
flatpak install --user org.upscayl.Upscayl
```

### [Krita](https://krita.org/)

Tout comme GIMP, Krita est un éditeur d'image au format bitmap. Ce logiciel est cependant plus adapté pour le dessin.

```bash
flatpak install --user org.kde.krita
```

### [Inkscape](https://inkscape.org/)

Un éditeur d'images vectorielles.

```bash
flatpak install --user org.inkscape.Inkscape
```

### [Blender](https://www.blender.org/)

Rien de tel que Blender pour créer de magnifiques modèles 3D.

```bash
flatpak install --user org.blender.Blender
```

### [VLC](https://www.videolan.org/)

Le célèbre lecteur de fichiers multimédias français.

```bash
flatpak install --user org.videolan.VLC
```

### [Audacity](https://www.audacityteam.org/)

Un logiciel simple et efficace pour enregistrer et éditer du son.

```bash
flatpak install --user org.audacityteam.Audacity
```

### [Soundux](https://github.com/Soundux/Soundux)

Soundux est un simple logiciel pour jouer des sons lors de conversations audio.

```bash
flatpak install --user io.github.Soundux
```

### [NextCloud](https://nextcloud.com/)

Pour ceux qui veulent déployer leur propre solution de stockage de fichier qui ne serait pas hébergée chez Google, Microsoft ou Amazon.

```bash
flatpak install --user com.nextcloud.desktopclient.nextcloud
```

### [LibreOffice](https://fr.libreoffice.org/)

Pack Office gratuit pour Linux... Pour les gros utilisateurs des outils Microsoft Word, Excel et PowerPoint, je ne peux cependant pas en toute bonne foi prétendre que LibreOffice égale Microsoft 365. Si ces logiciels sont vos outils de travail principaux, ne passez pas sous Linux et continuez d'utiliser Microsoft 365 sur votre Windows ou sur votre Mac.

```bash
flatpak install --user org.libreoffice.LibreOffice
```

### [Papers](https://apps.gnome.org/en/Papers/)

Un autre logiciel Gnome. Celui-ci permet simplement d'afficher des fichiers PDF. Il embarque notamment de la reconnaissance de caractères au sein des images. Ce qui permet de faire des copier-coller de documents photocopiés.

```bash
flatpak install --user org.gnome.Papers
```

### [Scribus](https://www.scribus.net/)

Scribus est un éditeur de PDF.

```bash
flatpak install --user net.scribus.Scribus
```

### [Calibre](https://calibre-ebook.com/)

Personnellement, je dispose d'une liseuse [Bookeen Diva HD](https://bookeen.com/products/diva-hd) (produit d'excellente qualité et française au demeurant). Afin de centraliser mon catalogue de livre acquis sur différentes plateformes, je les stocke au format epub sans DRM. Pour cela, j'utilise Calibre avec l'extension [DeDRM_tools](https://github.com/apprenticeharper/DeDRM_tools).

```bash
flatpak install --user com.calibre_ebook.calibre
```

### [FontForge](https://fontforge.org/)

Un éditeur de police de caractères.

```bash
flatpak install --user org.fontforge.FontForge
```

### [LanguageTool](https://languagetool.org/)

Étant dyslexique, il m'est assez difficile de pousser directement un texte sur internet sans l'avoir fait relire au préalable par un correcteur... Après de nombreuses années d'utilisation du logiciel [Antidote](https://www.antidote.info), j'ai dû me résoudre à utiliser d'autres solutions en raison de l'absence complète de support pour Linux.

LanguageTool est une solution comportant un backend en Java et des plugins à intégrer dans des applications.

Dans un premier temps, il va falloir [télécharger le backend en Java](https://dev.languagetool.org/http-server) et lui associer un utilisateur système :

```bash
export LANGUAGE_TOOL_DIR=/opt/LanguageTool
export LANGUAGE_TOOL_VERSION=20260127

sudo rm -Rf $LANGUAGE_TOOL_DIR

sudo mkdir -p $LANGUAGE_TOOL_DIR
wget https://internal1.languagetool.org/snapshots/LanguageTool-$LANGUAGE_TOOL_VERSION-snapshot.zip -O /tmp/LanguageTool.zip
sudo unzip -d $LANGUAGE_TOOL_DIR /tmp/LanguageTool.zip
sudo mv $LANGUAGE_TOOL_DIR/LanguageTool-*/* $LANGUAGE_TOOL_DIR
sudo rmdir $LANGUAGE_TOOL_DIR/LanguageTool-*
rm -f /tmp/LanguageTool.zip

wget https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_linux-x64_bin.tar.gz -O /tmp/graalvm.tar.gz
sudo tar xf /tmp/graalvm.tar.gz -C $LANGUAGE_TOOL_DIR
sudo mv $LANGUAGE_TOOL_DIR/graalvm-jdk* $LANGUAGE_TOOL_DIR/java
rm -f /tmp/graalvm.tar.gz

sudo groupadd LanguageTool
sudo useradd -g LanguageTool -M -d $LANGUAGE_TOOL_DIR LanguageTool

sudo chown -R LanguageTool: $LANGUAGE_TOOL_DIR
sudo chmod -R go-rwx $LANGUAGE_TOOL_DIR
```

Dans un second temps, il va falloir créer le service LanguageTool pour qu'il puisse être managé par systemd :

```bash
echo '[Unit]
Description=LanguageTool Service
After=network-online.target

[Service]
ExecStart=/opt/LanguageTool/java/bin/java -cp /opt/LanguageTool/languagetool-server.jar org.languagetool.server.HTTPServer --port 8081 --allow-origin "*"
User=LanguageTool
Group=LanguageTool
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
' | sudo tee /etc/systemd/system/LanguageTool.service

sudo systemctl daemon-reload
sudo systemctl enable --now LanguageTool
```

Enfin, il est possible de rajouter des extensions dans différents logiciels :

- [Firefox](https://addons.mozilla.org/fr/firefox/addon/languagetool/)
- [Thunderbird](https://addons.thunderbird.net/fr/thunderbird/addon/grammar-and-spell-checker/)

### [Pandoc](https://pandoc.org/)

Pandoc est un outil très puissant permettant de convertir de nombreux formats de fichier texte dans d'autres formats de fichier texte. Il est par exemple possible de transformer un fichier Markdown en document PDF en lui appliquant une feuille de style au format [LaTeX](https://www.latex-project.org/). Il est donc possible de rédiger des documents de qualité professionnelle simplement en Markdown et de les convertir plus tard dans le format que nous souhaitons exporter : pdf, doc, html, LaTeX, epub...

Je vois plusieurs avantages à cette solution par rapport au traditionnel Microsoft Word, mais le plus important à mon sens est le découpage du flux de travail. En effet, je considère que lors de la rédaction d'un document nous avons 3 grandes phases de travail : l'écriture du contenu, une phase de relecture durant laquelle nous pouvons corriger fautes d'orthographe et mauvaises tournures de phrases, et enfin la mise en page. Le problème avec Microsoft Word est que nous devons gérer ces 3 phases simultanément, ce qui a pour inconvénient de nous rendre moins efficaces sur chacune d'entre elles et résulte sur des documents de moindre qualité. La plupart des universitaires se sont donc tournés vers le format LaTeX, mais le problème reste similaire, avec ses nombreuses annotations ce format reste lourd et nous devons donc gérer la rédaction et une partie de la mise en page simultanément. Le meilleur compromis à mon sens est le Markdown qui est très léger en écriture et surtout très intuitif.

Ainsi avec les différents logiciels que j'utilise, je peux garantir un flux de travail efficace sur ces trois axes. Je commence par rédiger en Markdown le contenu de mon document dans un simple IDE (généralement Visual Studio Code ou VIM), puis je corrige les fautes en utilisant un logiciel de correction et enfin, j'utilise Pandoc pour la mise en page. J'ai créé [un projet GitHub](https://github.com/flavien-perier/pandoc-template) qui me sert de base pour les documents que je rédige. Il utilise la feuille de style LaTeX [Eisvogel](https://github.com/Wandmalfarbe/pandoc-latex-template) afin de mettre en forme mes documents Markdown dans le format PDF.

```bash
sudo pacman -Syyu pandoc pandoc-citeproc
sudo pacman -Syyu `pacman -Ss texlive | cut -f 1 -d " " | grep -v "^$"`
```

### [NewsFlash](https://gitlab.com/news-flash/news_flash_gtk)

NewsFlash est un simple lecteur de flux RSS.

```bash
flatpak install --user com.gitlab.newsflash
```

### [OBS](https://obsproject.com/)

Étant donné que les fonctionnalités de Stream de Discord ne fonctionnent qu'à moitié sous Linux (on a l'image, mais pas le son), il faut passer par de tierces solutions afin de pouvoir partager son écran.

OBS présente l'avantage de permettre de streamer sur de nombreuses plateformes tel que [Twitch](https://www.twitch.tv/), [YouTube](https://www.youtube.com/) ou [PeerTube](https://sepiasearch.org/).

```bash
flatpak install --user com.obsproject.Studio
```

### [Steam](https://store.steampowered.com/)

La célèbre plateforme de jeux. Actuellement, Valve (la société à l'origine de Steam) travaille afin de rendre les jeux vidéos plus accessibles sur les systèmes d'exploitation Linux. Ils ont actuellement leur propre distribution [SteamOS](https://store.steampowered.com/steamos) basée sur Arch, qui utilise leur technologie [ProtonDB](https://www.protondb.com/) (basée sur [Wine](https://www.winehq.org/)) afin de lancer des jeux Windows sur Linux.

```bash
flatpak install --user com.valvesoftware.Steam
```

Par la suite pour activer ProtonDb, il suffit de se rendre dans l'application puis: `Steam` > `Paramètres` > `Steam Play` > `Activer Steam Play pour tous les autres titres` > `Proton 6.3-8`.

### [Xpadneo](https://atar-axis.github.io/xpadneo/)

Par défaut, les [manettes de Xbox](https://www.microsoft.com/fr-fr/store/b/xboxcontrollers) ne fonctionnent pas en Bluetooth sur Manjaro (ainsi que sur de nombreuses autres distributions). Il est toujours possible de les faire fonctionner en filaire, mais ce n'est pas toujours d'un confort absolu. Le logiciel Xpadneo va simplement être là pour patcher ce problème et permettre d'utiliser une manette sans avoir besoin de la brancher.

```bash
sudo pacman -S dkms
yay -S xpadneo-dkms
```

### [Moonlight](https://moonlight-stream.org/)

Moonlight est un logiciel de streaming pour pouvoir récupérer le flux vidéo de la technologie de streaming Nvidia.

```bash
sudo pacman -S vulkan-validation-layers vulkan-tools vulkan-intel gamemode libde265
flatpak install --user com.moonlight_stream.Moonlight
```

Au niveau du serveur, il est possible d'utiliser la technologie de streaming du [Nvidia Shield](https://www.nvidia.com/fr-fr/shield/). Mais il semblerait que l'option la plus viable soit [Sunshine](https://github.com/LizardByte/Sunshine) qui est une réimplémentation open source du protocole.

### [AntiMicroX](https://github.com/AntiMicroX/antimicroX)

Logiciel permettant de faire le mapping des touches d'une manette de Xbox sur les touches d'un clavier.

```bash
flatpak install --user io.github.antimicrox.antimicrox
```

### [Synergy](https://symless.com/synergy)

Synergy est un logiciel permettant d'utiliser différents ordinateurs comme s'il s'agissait d'écrans. L'ordinateur principal (celui disposant d'un clavier et d'une souris) sera le serveur et tous les autres les clients.

Il s'agit d'une application payante, mais open source. Un fork populaire est [Barrier](https://github.com/debauchee/barrier). Cependant, ce dernier ne supporte pas Wayland et n'est plus maintenu. La meilleure solution est donc à mon sens de payer.

```bash
wget "https://api-functions.stage.a.symless.com/download-log?synergyVersion=3.0.79.1-rc3&operatingSystem=Linux&architecture=flatpak&downloadUrl=https%3A%2F%2Frc.symless.com%2Fsynergy3%2Fv3.0.79.1-rc3%2Fsynergy-linux_x64-libssl3-v3.0.79.1-rc3.flatpak&userId=1452232" -O /tmp/synerg.flatpak

flatpak install --user /tmp/synerg.flatpak
```

### [Solaar](https://pwr-solaar.github.io/Solaar/)

Un logiciel permettant de gérer les claviers et souris [Logitech](https://www.logitech.com/) (personnellement, j'utilise un clavier [MX Mechanical Mini](https://www.logitech.com/fr-fr/products/keyboards/mx-mechanical.html) avec une souris [MX Master 3](https://www.logitech.com/fr-fr/products/mice/mx-master-3s.910-006559.html)).

```bash
sudo pacman -S solaar
```

Recharger les règles du dongle s’il ne s’affiche pas dans l’interface, puis redémarrer le système :

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
sudo systemctl soft-reboot
```

### [Rio](https://rioterm.com/)

Rio est un émulateur de terminal développé en Rust, GPU-accéléré et compatible Wayland/X11, offrant toutes les fonctionnalités que l'on attend d'un terminal moderne (split, affichage d'images, etc.). Il est léger et surtout très configurable via un fichier `~/.config/rio/config.toml`.

```bash
sudo pacman -S rio
```

### [Tmux](https://github.com/tmux/tmux)

Tmux est un multiplexeur de terminaux bas niveau : il permet de gérer des onglets et des splits au sein d'un terminal. Le logiciel étant lui-même un démon, il est possible de fermer son émulateur de terminal et de retrouver sa session plus tard. Clairement l'un des meilleurs logiciels pour améliorer sa productivité en ligne de commande.

```bash
sudo pacman -S tmux
```

### [TLPUI](https://github.com/d4nj1/TLPUI)

Sur Linux [TLP](https://github.com/linrunner/TLP) est un démon permettant de gérer au mieux l'autonomie de sa machine. Sur Manjaro cet outil est préinstallé dans le système d'exploitation. TLPUI est tout simplement une interface pour cet outil.

```bash
sudo pacman -S tlp tlpui
sudo systemctl enable --now tlp
```

### [fwupd](https://fwupd.org/)

Fwupd est un démon permettant de maintenir à jour les firmwares des composants d'un pc.


```bash
sudo pacman -S fwupd
sudo systemctl enable --now fwupd
```

Pour rechercher les mises à jour, on utilise la commande :

```bash
fwupdmgr get-updates
```

Et pour effectuer la mise à jour :

```bash
fwupdmgr update
```

### [Kleopatra](https://www.openpgp.org/software/kleopatra/)

Une petite interface pour la gestion de nos clés privées OpenPGP.

```bash
flatpak install --user org.kde.kleopatra
```

### [Ghidra](https://ghidra-sre.org/)

Le puissant outil de reverse engineering de la NSA pour faire de l'analyse approfondie sur du code compilé.

```bash
flatpak install --user org.ghidra_sre.Ghidra
```

### [WireShark](https://www.wireshark.org/)

Un excellent analyseur de réseau pour ceux qui, comme moi, ne maîtrisent pas toute la puissance de `tcpdump`.

```bash
flatpak install --user org.wireshark.Wireshark
```

### [BurpSuite](https://portswigger.net/burp)

BurpSuite est un logiciel essentiel pour le pentesting. Il permet de créer un proxy http à travers lequel il sera possible d'intercepter les requêtes entre une application et son backend.

```bash
sudo pacman -S blackarch/burpsuite
```

### [MacChanger](https://www.kali.org/tools/macchanger/)

Un simple script permettant de changer d'adresse mac. Cela peut être relativement utile dans les lieux publics où une limite de temps d'utilisation est imposée.

```bash
sudo pacman -S macchanger
```

Par exemple pour obtenir une nouvelle adresse mac sur la carte `eth0` on peut taper :

```bash
macchanger -a eth0
```

Pour revenir à l'adresse de base :

```bash
macchanger -p eth0
```

Enfin dans certains cas (en général des scénarios d'attaque) il peut être utile de prendre une adresse mac spécifique :

```bash
macchanger --mac=XX:XX:XX:XX:XX:XX eth0
```

### [Nmap](https://nmap.org/)

Un outil permettant de scanner un réseau et de déterminer pour chaque machine trouvée quels sont les services exposés.

```bash
sudo pacman -S nmap
```

### [Magika](https://github.com/google/magika)

Magika est un outil développé par Google permettant d'identifier le type d'un fichier. Cet outil est bien plus puissant dans sa capacité d'identification que la commande `file` intégrée à la plupart des systèmes.

```bash
yay -S python-magika
```

### [Bruno](https://www.usebruno.com/)

Pour permettre aux développeurs back-end de tester les APIs REST qu'ils développent. Le logiciel est assez similaire à [Postman](https://www.postman.com/), mais offre en plus la possibilité de source-controller ses fichiers.

```bash
flatpak install --user com.usebruno.Bruno
```

### [Transmission](https://transmissionbt.com/)

Un client torrent complet.

```bash
flatpak install --user com.transmissionbt.Transmission
```

### [7zip](http://www.7-zip.org/)

Le `7z` est l'un, si ce n'est pas le format qui offre le meilleur taux de compression du moment, le rendant particulièrement efficace pour tout ce qui touche à l'archivage.

```bash
sudo pacman -S 7zip
```

Par la suite, pour créer une archive avec un taux de compression maximal utilisez la commande :

```bash
7z a -mx=9 archive.7z file1 file2
```

Et pour la décompresser, utilisez la commande :

```bash
7z x archive.7z
```

### [JQ](https://stedolan.github.io/jq/)

JQ est un outil permettant de traiter des fichiers json en ligne de commande.

```bash
sudo pacman -S jq
```

Voici un exemple simple visant à extraire les valeurs "a", "b" et "c" au sein du fichier JSON.

```bash
echo '{"values": [{"name": "a"}, {"name": "b"}, {"name": "c"}]}' | jq -cM ".values[].name"
```

### [BorgBackup](https://www.borgbackup.org/)

Il s'agit d'une puissante solution de backup pour Linux. Bien qu'il existe des interfaces, l'utilitaire en ligne de commande est largement suffisant pour faire simplement des sauvegardes hors site à travers le protocole SSH.

```bash
sudo pacman -S borg
```

Pour que borg puisse piloter le remote il faut aussi l'installer sur le serveur en remote. Dans le cas présent il s'agit d'un serveur Fedora :

```bash
sudo dnf install borgbackup
```

Pour initialiser un backup sur un serveur en remote voici la commande :

```bash
borg init --encryption=repokey ssh://mon-server/~/backup
```

Sur le serveur pour monter le backup :

```bash
mkdir -p /tmp/borg-mnt
borg list ~/backup
borg mount ~/backup /tmp/borg-mnt
borg umount /tmp/borg-mnt
```

Pour récupérer le backup remote sur sa machine :

```bash
mkdir -p /home/user/Documents/borg-backup
cd /home/user/Documents/borg-backup
borg list ssh://mon-server/~/backup
borg extract ssh://mon-server/~/backup::NOM_ARCHIVE
```

Pour faire son script de backup personnalisé, [la documentation officielle](https://borgbackup.readthedocs.io/en/stable/quickstart.html) est un bon début.

Dans mon cas ça donne un script de backup qui ressemble à ça :

```bash
#!/bin/bash

export BORG_REPO="ssh://mon-server/~/backup"
export BORG_PASSPHRASE='password'

info() {
  printf "\n%s %s\n\n" "$( date )" "$*" >&2
}

trap 'echo $( date ) Backup interrupted >&2; exit 2' INT TERM

info "Starting backup"
borg create \
  --verbose \
  --filter AME \
  --list \
  --stats \
  --show-rc \
  --compression lz4 \
  --exclude-caches \
  --exclude 'sh:home/*/.cache/*' \
  --exclude 'sh:home/*/.claude/*' \
  --exclude 'sh:home/*/.m2/*' \
  --exclude 'sh:home/*/.npm/*' \
  --exclude 'sh:home/*/.ssh/*' \
  --exclude 'sh:home/*/.var/*' \
  --exclude 'sh:home/*/.local/share/fonts/*' \
  --exclude 'sh:home/*/.fonts/*' \
  --exclude 'sh:home/*/.local/share/icons/*' \
  --exclude 'sh:home/*/.icons/*' \
  --exclude 'sh:home/*/.local/share/themes/*' \
  --exclude 'sh:home/*/.themes/*' \
  --exclude 'sh:home/*/.android/*' \
  --exclude 'sh:home/*/.local/share/JetBrains/*' \
  --exclude 'sh:home/*/.local/share/flatpak/*' \
  --exclude 'sh:home/*/.local/share/mise/*' \
  --exclude 'sh:home/*/Downloads/*' \
  --exclude 'sh:home/*/Videos/*' \
  --exclude 'sh:home/*/Music/*' \
  --exclude '*/node_modules' \
  ::'{hostname}-{now}' \
  /home
backup_exit=$?

info "Pruning repository"
borg prune \
  --list \
  --glob-archives '{hostname}-*' \
  --show-rc \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly  6
prune_exit=$?

info "Compacting repository"
borg compact
compact_exit=$?

global_exit=$(( backup_exit > prune_exit ? backup_exit : prune_exit ))
global_exit=$(( compact_exit > global_exit ? compact_exit : global_exit ))

if [ ${global_exit} -eq 0 ]
then
    info "Backup, Prune, and Compact finished successfully"
elif [ ${global_exit} -eq 1 ]
then
    info "Backup, Prune, and/or Compact finished with warnings"
else
    info "Backup, Prune, and/or Compact finished with errors"
fi

exit ${global_exit}
```

### [Smartmontools](https://www.smartmontools.org/)

Smartmontools est un outil permettant de récupérer [les données SMART](https://fr.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology) concernant l'état de santé d'un disque dur ou SSD : Vitesse d'écriture, lecture si des secteurs ont été détectés comme défaillants... Faire des analyses de temps à autre peut s'avérer pertinent afin d'éventuellement faire passer un disque dur ou SSD interne en simple support de sauvegarde externe.

```bash
sudo pacman -S smartmontools
```

Pour faire une analyse, il suffit de taper la commande (en remplaçant `sda` par le disque à analyser) :

```bash
sudo smartctl -H /dev/sda
```

Si tout va bien, le résultat du test devrait être `PASSED`.

Pour avoir le rapport complet, il suffit de rajouter l'argument `-a` :

```bash
sudo smartctl -H /dev/sda -a
```

### [WhoIs](https://www.whois.com/)

Permet de donner un certain nombre d'informations concernant une adresse IP (localisation, FAI...).

```bash
sudo pacman -S whois
```

### [Fastfetch](https://github.com/fastfetch-cli/fastfetch)

L'outil [Neofetch](https://github.com/dylanaraps/neofetch) était une vraie religion chez les utilisateurs de Linux. Cependant, son créateur a malheureusement décidé d'arrêter sa maintenance.

Le projet Fastfetch a donc pris le relais.

Il s'agit sans aucun doute de l'outil le plus inutile de la sélection... Il permet d'afficher un certain nombre de caractéristiques de sa machine sous un format coloré. Un vrai Linuxien se doit de toujours laisser un Neofetch/Fastfetch en cours d'exécution dans un coin de terminal sur chaque capture d'écran qu'il envoie. Cela permet de prouver au reste de la communauté la supériorité de sa distribution.

```bash
sudo pacman -S fastfetch
```

### [Conky](https://wiki.archlinux.org/title/Conky)

Conky est un outil permettant de rajouter des informations personnalisées sur le bureau. On peut par exemple l'utiliser pour afficher son IP, la fréquence des différents cœurs du processeur, la consommation de RAM, la température de tel ou tel composant...

```bash
sudo pacman -S conky
mkdir -p ~/.config/conky

echo 'conky.config = {
    alignment = "bottom_right",
    background = false,
    border_width = 1,
    cpu_avg_samples = 2,
    default_color = "white",
    default_outline_color = "white",
    default_shade_color = "white",
    double_buffer = true,
    draw_borders = false,
    draw_graph_borders = true,
    draw_outline = false,
    draw_shades = false,
    extra_newline = false,
    font = "JetBrainsMonoNerdFont-Medium:size=15",
    gap_x = 60,
    gap_y = 60,
    minimum_height = 5,
    minimum_width = 500,
    net_avg_samples = 2,
    no_buffers = true,
    out_to_console = false,
    out_to_ncurses = false,
    out_to_stderr = false,
    out_to_x = true,
    own_window = true,
    own_window_class = "Conky",
    own_window_transparent = false,
    own_window_type = "desktop",
    own_window_hints = "undecorated,below,sticky,skip_taskbar,skip_pager",
    own_window_argb_visual = true,
    own_window_argb_value = 0,
    show_graph_range = false,
    show_graph_scale = false,
    stippled_borders = 0,
    update_interval = 3.0,
    uppercase = false,
    use_spacer = "none",
    use_xft = true,
    xinerama_head = 1,
}

conky.text = [[
${color grey}CPU:
${color}${exec sensors | awk "/Core 0/ {print int(\$3)}"}°C${goto 85}0: ${cpubar cpu0 6,100} ${cpu cpu0}%${goto 300}1: ${cpubar cpu1 6,100} ${cpu cpu1}%
${color}${exec sensors | awk "/Core 1/ {print int(\$3)}"}°C${goto 85}2: ${cpubar cpu2 6,100} ${cpu cpu2}%${goto 300}3: ${cpubar cpu3 6,100} ${cpu cpu3}%
${color}${exec sensors | awk "/Core 2/ {print int(\$3)}"}°C${goto 85}4: ${cpubar cpu4 6,100} ${cpu cpu4}%${goto 300}5: ${cpubar cpu5 6,100} ${cpu cpu5}%
${color}${exec sensors | awk "/Core 3/ {print int(\$3)}"}°C${goto 85}6: ${cpubar cpu6 6,100} ${cpu cpu6}%${goto 300}7: ${cpubar cpu7 6,100} ${cpu cpu7}%

${color grey}Memory:
${color}RAM${goto 120}${membar 6,100} ${memperc}%${goto 300}(${mem})
${color}SWAP${goto 120}${swapbar 6,100} ${swapperc}%${goto 300}(${swap})

${color grey}Storage:
${color}/${color}${goto 120}${fs_bar 6,100 /} ${fs_used_perc /}%${goto 300}(${fs_used /})

${color grey}System:
${color}Kernel${goto 120}${kernel}
${color}Uptime${goto 120}${uptime}
${color}Process${goto 120}${processes}
${color}Podman${goto 120}${exec podman ps -q 2>/dev/null | wc -l}
${color}Docker${goto 120}${exec docker ps -q 2>/dev/null | wc -l}
${color}KVM${goto 120}${exec pgrep -f -c "qemu-system-x86_64"}

${color grey}Network:
${if_existing /proc/net/route wlo1}${color}Local${goto 120}${addr wlo1}
${color}Public${goto 120}${texeci 7200 curl -s https://ipinfo.io/ip}
${color}Download${goto 120}${downspeedf wlo1}k/s
${color}Upload${goto 120}${upspeedf wlo1}k/s${else}${color}Local${goto 120}-
${color}Public${goto 120}-
${color}Download${goto 120}- k/s
${color}Upload${goto 120}- k/s${endif}
$hr

${color grey}Name${goto 215}CPU${goto 305}MEM
${color}${top name 1}${goto 190}${top cpu 1}%${goto 280}${top mem 1}%
${color}${top name 2}${goto 190}${top cpu 2}%${goto 280}${top mem 2}%
${color}${top name 3}${goto 190}${top cpu 3}%${goto 280}${top mem 3}%
${color}${top name 4}${goto 190}${top cpu 4}%${goto 280}${top mem 4}%
${color}${top name 5}${goto 190}${top cpu 5}%${goto 280}${top mem 5}%
]]' > ~/.config/conky/conky.conf

echo '[Desktop Entry]
Type=Application
Exec=sh -c "sleep 10; conky;"
Name=Conky
Comment=Autostart conky at login' > ~/.config/autostart/conky.desktop
```

## Configuration de l'environnement applicatif

### Réparer les liens cliquables Flatpak

Il arrive que les liens cliquables ne mènent plus au navigateur pour les applications Flatpak. Ceci est lié à un problème de configuration de [xdg-desktop-portal](https://github.com/flatpak/xdg-desktop-portal). Ce composant permet de faire la passerelle entre la machine hôte de Flatpak pour un certain nombre de tâches.

La première chose à faire est de vérifier que `xdg-desktop-portal-gtk` soit bien installé sur le système (si l'environnement de bureau est XFCE) :

```bash
sudo pacman -S xdg-desktop-portal-gtk
```

Par la suite, il faut changer la configuration pour l'utilisateur :

```bash
systemctl --user import-environment XDG_CURRENT_DESKTOP
mkdir -p ~/.config/xdg-desktop-portal/
cat << EOL > ~/.config/xdg-desktop-portal/xfce-portals.conf
[preferred]
default=gtk;
EOL
echo 'XDG_CURRENT_DESKTOP=XFCE' | tee -a /etc/environment
systemctl --user restart xdg-desktop-portal.service xdg-desktop-portal-gtk.service
```
Une fois ces actions effectuées, les liens devraient être de nouveau cliquables dans les applications XFCE.

### Partage de dossier avec Flatpak

Chaque application Flatpak a ses propres paramètres, mais certaines d'entre elles ne peuvent pas du tout accéder aux fichiers de notre utilisateur.

C'est un très bon point en terme de sécurité, mais nettement moins bon en terme d'usage.

Un compromis est d'autoriser toutes les applications à accéder aux dossiers `~/Download` et `~/Public`. Ces dossiers ne doivent rien contenir d'important et ce n'est normalement pas problématique que toutes les applications puissent y accéder.

```bash
flatpak override --user --filesystem=$HOME/Public
flatpak override --user --filesystem=$HOME/Downloads
```

### Faire fonctionner un écran tactile

Certains ordinateurs sont équipés d'écran tactile. Pour un support complètement optimal, il est nécessaire d'installer le driver wacom :

```bash
sudo pacman -S xf86-input-wacom xf86-input-libinput
```

### Activation des programmes par défaut

Sur Linux, il ne suffit pas forcément qu'un programme soit installé pour qu'il soit utilisé par défaut pour ouvrir certains types de fichiers depuis l'explorateur de fichier (`thunar`) ou avec la commande `exo-open`. Pour utiliser la plupart des programmes précédemment installés comme programme par défaut il suffit de mettre à jour le fichier `~/.config/mimeapps.list` :

```bash
cat << EOL > ~/.config/mimeapps.list
[Default Applications]

application/octet-stream=code-oss.desktop;
application/x-gettext-translation=code-oss.desktop;
application/xml=code-oss.desktop;
application/x-wine-extension-ini=code-oss.desktop;
application/pdf=org.gnome.Papers.desktop;
application/vnd.oasis.opendocument.text=org.libreoffice.LibreOffice.desktop;
application/vnd.oasis.opendocument.spreadsheet=org.libreoffice.LibreOffice.desktop;
application/vnd.oasis.opendocument.presentation=org.libreoffice.LibreOffice.desktop;
application/vnd.oasis.opendocument.graphics=org.libreoffice.LibreOffice.desktop;
application/vnd.ms-excel=org.libreoffice.LibreOffice.desktop;
application/vnd.ms-powerpoint=org.libreoffice.LibreOffice.desktop;
application/msword=org.libreoffice.LibreOffice.desktop;
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet=org.libreoffice.LibreOffice.desktop;
application/vnd.openxmlformats-officedocument.presentationml.presentation=org.libreoffice.LibreOffice.desktop;
application/vnd.openxmlformats-officedocument.wordprocessingml.document=org.libreoffice.LibreOffice.desktop;

text/plain=code-oss.desktop;

x-scheme-handler/jetbrains=jetbrains-toolbox.desktop;

image/jpeg=org.gnome.eog.desktop;
image/png=org.gnome.eog.desktop;
image/webp=org.gnome.eog.desktop;
image/gif=org.gnome.eog.desktop;
image/bmp=org.gnome.eog.desktop;
image/svg+xml=org.gnome.eog.desktop;

video/mpeg=org.videolan.VLC.desktop;
video/mp4=org.videolan.VLC.desktop;

audio/mpeg=org.videolan.VLC.desktop;

x-scheme-handler/http=xfce4-web-browser.desktop
x-scheme-handler/https=xfce4-web-browser.desktop
x-scheme-handler/mailto=xfce4-mail-reader.desktop
inode/directory=xfce4-file-manager.desktop
x-scheme-handler/trash=xfce4-file-manager.desktop

[Added Associations]
x-scheme-handler/http=xfce4-web-browser.desktop;
x-scheme-handler/https=xfce4-web-browser.desktop;
x-scheme-handler/mailto=xfce4-mail-reader.desktop;
inode/directory=xfce4-file-manager.desktop;
x-scheme-handler/trash=xfce4-file-manager.desktop;
EOL
xdg-settings set default-web-browser org.mozilla.firefox
```

### Ajout de modèles de fichiers

Les utilisateurs de Windows connaissent tous l'option "clic droit + créer un document + nouveau document Word" très pratique quand on a besoin de manipuler beaucoup de fichiers sans passer nécessairement par les logiciels. Heureusement, XFCE propose une option assez similaire, il est donc possible directement depuis thunar de créer des templates de fichier à instancier avec un simple "clic droit + créer un document".

Dans l'exemple suivant, les templates vont servir à instancier différentes bases de code dans plusieurs langages :

```bash
cat << EOL > ~/Templates/bash.sh
#!/bin/bash

echo Hello world !

exit 0
EOL

cat << EOL > ~/Templates/c.c
#include <stdlib.h>
#include <stdio.h>

int main(int arcc, char *argv[]) {
  printf("Hello world!\n");
  return 0;
}
EOL

cat << EOL > ~/Templates/c++.cpp
#include <iostream>

using namespace std;

int main(int arcc, char *argv[]) {
  cout << "Hello world !" << endl;
  return 0;
}
EOL

cat << EOL > ~/Templates/html.html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <title>Title</title>
  <link href="./style.css" />
</head>
<body>
  <nav>
  </nav>

  <header>
  </header>

  <section>
    <h1>Section</h1>

    <article>
      Hello world!
    </article>
  </section>

  <footer>
  </footer>

  <script src="./script.js"></script>
</body>
</html>
EOL

cat << EOL > ~/Templates/markdown.md
---
title: Title
description: Description
author: Flavien PERIER <perier@flavien.io>
date: 2020-09-27 18:00
---

## Title

Content
EOL

chmod 440 ~/Templates/*
chmod 550 ~/Templates
```

### Quelques scripts

Voici quelques scripts à rajouter dans `~/bin` qui peuvent s'avérer utiles.

#### update

Un petit script qui met à jour toutes nos applications avec les différents gestionnaires de paquets installés sur l'OS et qui injecte les thèmes dans les différentes plateformes Flatpak :

```bash
#!/bin/bash

set -e

echo "Update pacman"
sudo pacman --noconfirm -q -Syyu
if grep -q '^ID=manjaro$' /etc/os-release
then
  sudo pacman --noconfirm -q -S "linux$(uname -r | cut -f1,2 -d. | tr -d ".")-headers"
fi

echo "Update yay"
yay --noconfirm -q -Syyu

echo "Update clamav"
sudo freshclam

echo "Update Docker"
sudo docker images --format "{{.Repository}}:{{.Tag}}" | xargs -r -L1 sudo docker pull -q &

echo "Update Podman"
podman images --format "{{.Repository}}:{{.Tag}}" | xargs -r -L1 podman pull -q &

echo "Update Mise"
mise upgrade &

echo "Update Flatpak"
flatpak update --noninteractive -y &

echo "Update Claude code"
claude update &

wait

echo "End of update"
```

#### clean

Comme son nom l'indique, ce script permet de nettoyer différents éléments du système d'exploitation :

```bash
#!/bin/bash

PROTECTED_FOLDER=(".ssh" "Templates" "Pictures" "Videos" "Music" ".local/share/fonts" ".local/share/themes" ".local/share/icons/Papirus" ".local/share/icons/Papirus-Dark" ".local/share/icons/Sweet-Rainbow" ".local/share/icons/Breeze")
PROTECTED_FILETYPE=("pdf" "zip" "tar" "gz" "7z" "wav" "mp3" "mp4" "mkv" "mov")
HISTORY_PREFIX_TO_CLEAN=("pacman" "yay" "flatpak" "clear" "ls" "ll" "rm" "mv" "mkdir" "rmdir" "touch" "tar" "7z" "zip" "unzip" "unrar")

get-used-space() {
  LC_ALL=C df --local --block-size=1K \
    --exclude-type=tmpfs \
    --exclude-type=devtmpfs \
    --exclude-type=overlay \
    --output=source,used | \
  grep -v "Filesystem" | sort | uniq | awk '{ total += $2 } END { printf "%.0f\n", total }'
}

root-clean() {
  CLEAN_CACHE="$1"
  USER_NAME="$2"
  USER_HOME="$3"

  echo "Clean pacman"
  pacman -Qtdq | xargs -r pacman -Rns --noconfirm
  pacman -Scc --noconfirm

  if [ $CLEAN_CACHE -eq 1 ]
  then
    echo "Clean root cache"
    rm -Rf /var/cache/*
    rm -Rf /root/.cache/*
  fi

  echo "Clean Docker"
  docker container prune -f
  docker volume prune -f
  docker network prune -f
  docker system prune -f

  echo "Chown user home"
  find $USER_HOME ! -user $USER_NAME | xargs -r -d "\n" -P4 -L10 chown $USER_NAME &
  find $USER_HOME ! -group $USER_NAME | xargs -r -d "\n" -P4 -L10 chgrp $USER_NAME &
  setfacl -R --remove-all $USER_HOME &
  wait

  echo "Adds access rights to vms for Qemu"
  mkdir -p $USER_HOME/Vms
  setfacl -m g:libvirt-qemu:rx $USER_HOME
  chgrp -R libvirt-qemu $USER_HOME/Vms

  echo "Delete old /etc configuration"
  find /etc -iname "*.old" -delete &
  find /etc -iname "*-" -delete &
  find /etc -iname "*~" -delete &
  wait

  echo "Delete unused logs"
  journalctl --vacuum-time=1d
  find $USER_HOME -type f -iname "*.log" -delete &
  find $USER_HOME -type f -iname "*.log.[0-9]" -delete &
  find /var/log -type f -iname "*.[0-9]" -delete &
  find /var/log -type f -iname "*.[0-9].log" -delete &
  find /var/log -type f -iname "*.old" -delete &
  rm -f /var/log/optimus-manager/daemon/*.log &
  rm -f /var/log/optimus-manager/switch/*.log &
  wait

  echo "Clean root history"
  rm -f /root/.*_history
}

user-clean() {
  CLEAN_CACHE="$1"

  echo "Clean yay"
  yay -Scc --noconfirm

  echo "Clean flatpak"
  flatpak uninstall --unused --delete-data -y
  rm -Rf $HOME/.local/share/flatpak/.removed/

  if [ $CLEAN_CACHE -eq 1 ]
  then
    echo "Clean user cache"
    rm -Rf $HOME/.cache/*
    find $HOME/.var/app/ -type d -name "cache" | xargs -r -d "\n" -P4 -L10 rm -Rf
  fi

  echo "Clean Podman"
  podman container prune -f
  podman volume prune -f
  podman network prune -f
  podman system prune -f

  echo "Remove user files"
  rm -f $HOME/.xsession-errors* &
  rm -Rf $HOME/Downloads/* &
  rm -Rf $HOME/.local/share/Trash &
  rm -Rf $HOME/.local/share/RecentDocuments &
  rm -f $HOME/.local/share/recently-used.xbel* &
  find $HOME -type f -iname "*.old" -delete &
  wait

  echo "Chmod user files"
  chmod -R go-rwx $HOME

  for FOLDER in ${PROTECTED_FOLDER[@]}
  do
    find $HOME/$FOLDER -type d ! -perm 500 | xargs -r -d "\n" -P4 -L10 chmod 500 &
    find $HOME/$FOLDER -type f ! -perm 400 | xargs -r -d "\n" -P4 -L10 chmod 400 &
  done
  wait

  for FILETYPE in ${PROTECTED_FILETYPE[@]}
  do
    find $HOME -type f -name "*.$FILETYPE" | xargs -r -d "\n" -P4 -L10 chmod ugo-wx &
  done
  wait

  find $HOME/Vms -type d ! -perm 550 | xargs -r -d "\n" -P4 -L10 chmod 550
  find $HOME/Vms -type f ! -perm 770 | xargs -r -d "\n" -P4 -L10 chmod 770
  chmod 750 $HOME
  chmod 777 $HOME/Public
  chmod 700 $HOME/.ssh/agent

  echo "Clean history"
  rm -f $HOME/.*_history
  rm -f $HOME/.wget-hsts
  rm -f $HOME/.lesshst
  for COMMAND in ${HISTORY_PREFIX_TO_CLEAN[@]}
  do
    yes all | fish -c "history delete --prefix '$COMMAND '"
  done
}

main() {
  CLEAN_CACHE=0

  if [[ $* == "-c" ]] || [[ $* == "--cache" ]]
  then
    CLEAN_CACHE=1
  elif [[ $* == "-h" ]] || [[ $* == "--help" ]]
  then
    echo "-c, --cache           Clean cache"
    exit 0
  fi

  USED_SPACE_BEFORE=$(get-used-space)

  ROOT_CLEAN_DEC=$(declare -f root-clean)
  sudo bash -c "$ROOT_CLEAN_DEC; root-clean $CLEAN_CACHE $USER $HOME"

  user-clean $CLEAN_CACHE

  USED_SPACE_AFTER=$(get-used-space)
  RECOVERED_SPACE=$(echo "scale=3; ($USED_SPACE_BEFORE - $USED_SPACE_AFTER) / 1000000" | bc)
  echo "Recovered space: $RECOVERED_SPACE Go"
}

main $*
```

#### update-hosts

Un petit script à exécuter dans une crontab pour mettre à jour le fichier hosts.

```bash
#!/bin/bash

set -e

HOSTS_PATH="/etc/hosts"
NEW_HOSTS_PATH="/etc/hosts.new"
BACKUP_HOSTS_PATH="/etc/hosts~"

echo "127.0.0.1  localhost" > $NEW_HOSTS_PATH

cat << EOF | tee $NEW_HOSTS_PATH
127.0.0.1  localhost
::1        localhost ip6-localhost ip6-loopback
ff02::1    ip6-allnodes
ff02::2    ip6-allrouters
127.0.1.1  pc-flavien
EOF

curl -s https://raw.githubusercontent.com/StevenBlack/hosts/refs/heads/master/hosts | grep -v "^#" | tee -ap $NEW_HOSTS_PATH

curl -s https://dl.red.flag.domains/pihole/red.flag.domains.txt | grep -v "^#" | tee -ap $NEW_HOSTS_PATH

rm -f $BACKUP_HOSTS_PATH
mv $HOSTS_PATH $BACKUP_HOSTS_PATH
mv $NEW_HOSTS_PATH $HOSTS_PATH
```

## Conclusion

Je pense que la principale différence entre un utilisateur de Windows ou de Mac par rapport à un utilisateur de Linux est que l'un adapte son usage à ce que lui propose son système et l'autre adapte son système à son besoin. L'installation que je propose dans cet article n'est pas une installation orientée légèreté, beaucoup de logiciels sont installés, mais ils répondent tous à un besoin et aucun d'entre eux n'est superflu (sauf peut-être neofetch). Libre à vous à présent de vous inspirer (ou non) de mon installation et de construire la vôtre, qui répondra à vos besoins.

Il est à noter que cette page est régulièrement mise à jour et que par extension, des paragraphes peuvent être incomplets à un instant donné.

Si vous rencontrez des problèmes, n'hésitez pas à me contacter par mail sur [perier@flavien.io](mailto:perier@flavien.io).

## Sources

- [Arch wiki - Documentation pacman](https://wiki.archlinux.fr/Pacman)
- [Arch wiki - Discord](https://wiki.archlinux.org/index.php/Discord)
- [Arch wiki - Podman](https://wiki.archlinux.org/title/Podman)
- [Manjaro wiki - Optimus Manager](https://wiki.manjaro.org/index.php?title=Optimus_Manager)
- [Manjaro wiki - Configure Graphics Cards](https://wiki.manjaro.org/index.php/Configure_Graphics_Cards)
- [Manjaro wiki - Networking](https://wiki.manjaro.org/index.php/Networking)
- [Documentation Ubuntu - cryptsetup](https://doc.ubuntu-fr.org/cryptsetup)
- [How to install Virtual Machine Manager (KVM) in Manjaro and Arch Linux](https://www.fosslinux.com/2484/how-to-install-virtual-machine-manager-kvm-in-manjaro-and-arch-linux.htm)
- [Adding Custom Themes to Flatpak Apps](https://forums.linuxmint.com/viewtopic.php?t=284418)
- [Unable to connect to Browser Plugin or SSH Agent](https://github.com/flathub/org.keepassxc.KeePassXC/issues/19)
- [[HOW TO] Run Firefox *and* KeePassXC in a flatpak and get the KeePassXC-Browser add-on to work](https://discussion.fedoraproject.org/t/how-to-run-firefox-and-keepassxc-in-a-flatpak-and-get-the-keepassxc-browser-add-on-to-work/19452?u=rugk)
- [KVM - Fix Missing Default Network](https://blog.programster.org/kvm-missing-default-network)
- [DDoS Protection With IPtables: The Ultimate Guide](https://javapipe.com/blog/iptables-ddos-protection/)
- [Copy and Paste in Tmux](https://www.rockyourcode.com/copy-and-paste-in-tmux/)
- [Forum Manjaro - Link in flatpak apps won’t open anymore on click since last update](https://forum.manjaro.org/t/link-in-flatpak-apps-wont-open-anymore-on-click-since-last-update/149907/22)
- [Manjaro forum - Manjaro System repair / integrity check?](https://forum.manjaro.org/t/manjaro-system-repair-integrity-check/154486/11)
- [Debian facile - /etc/fstab](https://debian-facile.org/doc:systeme:fstab)
- [ProtonVPN - How to manually set up port forwarding](https://protonvpn.com/support/port-forwarding-manual-setup/#linux)
- [Sonos - Configure your firewall to work with Sonos](https://support.sonos.com/s/article/688)
- [Steam - Ports nécessaires à Steam](https://help.steampowered.com/fr/faqs/view/2EA8-4D75-DA21-31EB)
- [IT'S FOSS - Flatpak Apps Look Out of Place? Here's How to Apply GTK Themes on Flatpak Applications](https://itsfoss.com/flatpak-app-apply-theme/)
