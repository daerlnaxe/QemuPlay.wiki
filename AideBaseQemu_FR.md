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
Différents mode:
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

### Partage de connexion
Configuration carte réseau physique Hôte  
![image](https://github.com/daerlnaxe/QemuPlay/assets/18460858/3ac6d10e-6adf-4886-8e6f-3f7e6d9bded2)


Host  
![image](https://github.com/daerlnaxe/QemuPlay/assets/18460858/8b2cab7d-5c93-4369-a684-3cd63115a01d)

Guest  
![image](https://github.com/daerlnaxe/QemuPlay/assets/18460858/cc9ac67d-263c-4079-93ab-4bf7098ddea4)

<br>

## Mode Bridge
- Passerelle identique pour tout le monde
- Serveur DHCP du réseau peuvent définir l'IP
- L'hôte à une adresse IP
- La machine guest à sa propre IP
 
### Mise en place
- Télécharger OpenVpn
