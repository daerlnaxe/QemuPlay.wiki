# Paramètres de la commande QEMU
- `<Image Disque Systeme>`: Chemin vers `win98fr.raw`
- `<Lettre>` : Lettre du lecteur cd-rom (avec les deux points). Vous pouvez utiilser un lecteur virtuel comme Daemon Tools si vous le désirez.

<br>
Exemples de lancement
- Network désactivé

```PowerShell
.\qemu-system-i386.exe -cpu pentium2 -m 256 -vga cirrus -drive format=raw,file="D:\Temp\Qemu-Package v0.2.0\win98fr.raw" -cdrom h: -device sb16 -nic none -usb -machine acpi=off -k fr-fr -no-reboot -display sdl 
```

<br>

# Réseaux
Différents modes:
- Par défaut : 
  - Connexion au net possible
  - Impossible de dialoguer avec l'hôte.
- Partage de connexion:
  - Connexion au net possible
  - Création d'un subnet où l'interface TAP est routeur
    - Dialogue hôte<>guest possible
    - Dialogue avec les machines du réseau impossible
- Mode Bridge
  - connexion au net possible
  - Machine considérée comme appartenant au réseau de l'hôte
  - Dialogue hôte<>guest possible
  - Dialogue machines<>guest possible
  - Dialogue machines<>host possible

<br>

La mise en place est décrite sur cette [page](https://github.com/daerlnaxe/QemuPlay/wiki/AideR%C3%A9seauQemu)




 

