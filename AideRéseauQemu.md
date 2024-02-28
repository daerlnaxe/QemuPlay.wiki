Sommaire
- [Conseils](#Conseils)
- [Interface TAP OpenVPN](#Interface-Tap-OpenVPN)
- [Mode Bridge](#Mode-Bridge)
- [Debug](#Debug)
  - [Cas: 'Could not Open...'](#cas-tap-could-not-open-openvpn_tap)

<br>

----
# Modes

<br>

# Conseils
- Si vous avez l'intention d'avoir plusieurs machines sous le même réseau, pensez à changer l'adresse MAC dans la ligne de commande.

<br>

# Interface TAP OpenVPN
Téléchargez [OpenVPN](https://openvpn.net/community-downloads/)

- Lancez l'installation d'OpenVPN, **mais n'installez que le TAP**.
![image](https://github.com/daerlnaxe/QemuPlay/assets/18460858/b9faf427-ea82-440a-bb6b-25b2e1f851ec)
- Accéder aux Connexions Réseaux:
  - Windows 10 :
    - Pressez les touches [Win]+[R]
    - Taper 
    ```
    ncpa.cpl
    ```
    - Lancer   
  - Windows 11 : Panneau de configuration → Réseau et Internet → Centre Réseau et partage → Modifier paramètres de la carte
- Renommez votre connexion (j'ai pris OpenVPN_TAP)

<br>

> [!WARNING]
> Le nom de la connexion sera utilisé dans la ligne de commande pour `ifname` !


<br>

# Mode Bridge
Nécessite l'installation d'une [interface TAP](#Interface-TAP-OpenVPN)

<br>

Caractéristiques du mode Bridge:
- Passerelle identique pour tout le monde
- Serveur DHCP du réseau peuvent définir l'IP
- L'hôte à une adresse IP
- La machine guest à sa propre IP

<br>

Configuration pour le mode Bridge

- Sélectionnez votre carte réseau ainsi que le TAP, faites un clic droit et utilisez "Ajouter un pont"
![image](https://github.com/daerlnaxe/QemuPlay/assets/18460858/76e1998d-f890-45b2-bf2d-212e7c2087f3)
- Editez les propriétés du pont pour configurer l'IPv4 en Statique (Important)

<br>

> [!Note] 
> Normalement tout est opérationnel
> Si QEMU bloque: "tap: Could not open 'OpenVPN_TAP'"

<br>

# Debug
## Cas "tap: Could not open 'OpenVPN_TAP'"
