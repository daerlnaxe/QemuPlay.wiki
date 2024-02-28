Sommaire:
- [Introduction](#Introduction)
  - [Présentation](#Présentation)
  - [Liens](#Liens)
  - [Lexique](#Lexique)
- [Installation](#Installation)
  - [Base](#base)
  - [Réseau (Optionnel)](#réseau-optionnel)
- [Lancement](#Lancement)
  - [Lancement Automatisé](#lancement-automatisé-de-qemu)
  - [Lancement Manuel](#lancement-manuel-de-qemu)
  - [Optimisation du rendu Graphique](#optimisation-du-rendu)
- [Aide](#Aide)

<br>

----
# Introduction
## Présentation
Ce tutoriel a pour but de permettre une mise en place rapide.

Pour avoir des explications plus poussées voir le fichier `Win98 On Qemu.pdf` disponibles dans les liens.

<br>

## Paramètres de la commande QEMU
- `<Image Disque Systeme>`: Chemin vers `win98fr.raw`
- `<Lettre>` : Lettre du lecteur cd-rom (avec les deux points). Vous pouvez utiilser un lecteur virtuel comme Daemon Tools si vous le désirez.

Exemples de lancement
- Désactivation du network
```
.\qemu-system-i386.exe -cpu pentium2 -m 256 -vga cirrus -drive format=raw,file="E:\Temp\Qemu-Package v0.2.0\win98fr.raw" -cdrom h: -device sb16 -nic none -usb -machine acpi=off -k fr-fr -no-reboot -display sdl 
```

<br>

## Shader Glass
### Régler ShaderGlass
- Input
  - PixeSize : x1
- Output
  - Mode: Glass
  - Windows : Click-Trough
  - FrameSkip: None
- Shader
  - Choose...
    - Choisir un shader

### Avis sur les shaders
- crt-hylian-curvature (géométrie, rend bien pour les jeux)
- crt-easymode-halation (plus discret, global)
- crt-interlaced-halation (géométrie, fin, global)



> [!NOTE]
> Bien que ce tutoriel puisse vous paraître long, c'est en réalité très rapide et simple à mettre en œuvre, c'est très détaillé pour aider les débutants.

<br>

## Liens
- [ShaderGlass Releases](https://github.com/mausimus/ShaderGlass/releases) : Optionnel, pour améliorer le rendu via des shaders.
- [Win98 On Qemu.pdf](https://github.com/daerlnaxe/QemuPlay/blob/main/Qemu2D/Win9x%20On%20QEMU%20v0.2.0.pdf) : Explications plus poussées mais également un mémo DOS pour les partitions.

<br>

## Lexique
- Host: Votre machine phyisque
- Guest: La machine virtuelle


<br>

# Installation
## Base
- Décompressez le package
- Installez QEMU
- Placer l'image disque système win98fr.raw dans le dossier qui vous arrange. 


<br>

### Réseau (optionnel)
<br>

> [!Note]
> Je vous propose une connexion en mode bridge, vous pouvez accéder au net comme à toutes les machines du réseau

<br>

Si vous choisissez d'installer le réseau:
- Lancez l'installation d'OpenVPN, **mais n'installez que le TAP**.
- Configuration:
    - Windows 10 : Panneau de configuration → Réseau et Internet → Modifier les options d’adaptateur
    - Windows 11 : Panneau de configuration → Réseau et Internet → Centre Réseau et partage → Modifier paramètres de la carte
    - Renommez votre connexion (j'ai pris OpenVPN_TAP)
- Sélectionnez votre carte réseau ainsi que le TAP, faites un clic droit et utilisez "Ajouter un pont"


<br>


## Lancement
Vous pouvez lancer en ligne de commande ou utiliser le nouveau script powershell

<br>

### Lancement automatisé de QEMU
C'est un début de script **PowerShell**, si le fichier de configuration json n'existe pas il sera créé.

Fonctionnement:
- Choix:
    - Lancement sans réseau
    - Lancement avec réseau
- Vous êtes guidé dans les étapes.

<br>

> [!WARNING]
> Si un des chemins utilisé n'existe pas, vous aurez une sortie sèche sans avertissement

<br>

### Lancement Manuel de QEMU
- Ouvrez une invite de commande ou powershell.
  - Déplacez vous dans le répertoire d'installation de QEMU
    - Lancez la commande (voir aide):
      - **Avec** prise en charge réseau mode bridge
      ```Powershell
      .\qemu-system-i386.exe -cpu pentium2 -m 256 -vga cirrus -drive format=raw,file=<Image Disque Systeme> -cdrom <Lettre> -device sb16 -netdev tap,id=netw0,ifname=OpenVPN_TAP,script=no,downscript=no -device rtl8139,netdev=netw0,mac=52:55:00:d1:55:01 -usb -no-acpi -k fr-fr -no-reboot -sdl    
        ```
      - **Sans** prise en charge réseau
      ```Powershell
      .\qemu-system-i386.exe -cpu pentium2 -m 256 -vga cirrus -drive format=raw,file=<Image Disque Systeme> -cdrom <Lettre> -device sb16 -nic none -usb -no-acpi -k fr-fr -no-reboot -sdl    
      ```
- QEMU démarre

<br>
 
### Optimisation du rendu
Si vous désirez améliorer le rendu, vous pouvez utiliser ShaderGlass.

<br>

> [!NOTE]
> Une version est mise à disposition dans le package au cas où.

<br>

Manipulation
- Décompressez ShaderGlass où vous voulez par contre pensez à faire un lien dans le menu et éventuellement dans la barre des tâches
- Maximisez la fenêtre de QEMU
- Optimisation du rendu (optionnel)
    - Lancez à présent le logiciel [ShaderGlass](#contenu-du-package)
    -  dans "File" -> "Load Profile" chargez ce fichier
    - Normalement via le fichier vous avez capturé votre sortie d'affichage
    - Mettez ShaderGlass en plein écran avec CTRL+Shift+G

<br>

# Aide
## Paramètres de la commande QEMU
- `<Image Disque Systeme>`: Chemin vers `win98fr.raw`
- `<Lettre>` : Lettre du lecteur cd-rom (avec les deux points). Vous pouvez utiilser un lecteur virtuel comme Daemon Tools si vous le désirez.

Exemples de lancement
- Désactivation du network
```
.\qemu-system-i386.exe -cpu pentium2 -m 256 -vga cirrus -drive format=raw,file="E:\Temp\Qemu-Package v0.2.0\win98fr.raw" -cdrom h: -device sb16 -nic none -usb -machine acpi=off -k fr-fr -no-reboot -display sdl 
```

<br>

## Shader Glass
### Régler ShaderGlass
- Input
  - PixeSize : x1
- Output
  - Mode: Glass
  - Windows : Click-Trough
  - FrameSkip: None
- Shader
  - Choose...
    - Choisir un shader

### Avis sur les shaders
- crt-hylian-curvature (géométrie, rend bien pour les jeux)
- crt-easymode-halation (plus discret, global)
- crt-interlaced-halation (géométrie, fin, global)

