# Présentation
## Lancement de la console
### Lancement de la console en mode SDL

**Windows**

La console peut être lancée en pressant les touches [Ctrl]+[Alt]+[2]
![image](https://github.com/daerlnaxe/QemuPlay/assets/18460858/3b3856b4-de13-4029-97f2-2131ebe13b69)

<br>

## Aide
Dans la console taper `help`

Pour obtenir de l'aide sur une commande précise taper `help <commande>`

<br>

## Liste des commandes
Non exhaustif

- change: permet de modifier un média amovible (à tester: changer les options d'affichage d'un VNC, et changer le mot de passe utilisé sur un VNC)


<br>
<hr>

# Medias amovibles
## Changement du CD-Rom

Procédure:
- Identification des médias disponibles, taper `info block` 
![2024-03-11_18h21_52](https://github.com/daerlnaxe/QemuPlay/assets/18460858/e5220602-160f-4b1e-9b23-45c0cb2957ee)
- Pour changer le CD-Rom désigné par `ide1-cd0`, taper `change ide1-cd0 <lien vers l'image|lecteur>`

<br>

Exemple de résultat avec la commande
- Partie console  
![2024-03-11_18h26_30](https://github.com/daerlnaxe/QemuPlay/assets/18460858/72f13674-bcde-4e76-877d-a1485c14c0ae)
- Changement automatique dans Windows 98  
![2024-03-11_18h27_11](https://github.com/daerlnaxe/QemuPlay/assets/18460858/b005e813-7dbf-480e-a7bb-be4ffd713a6b)


Comme déjà indiqué, QEMU fonctionne avec un lecteur physique, un lecteur virtuel ou directement avec certaines images. Dans mon cas je n'ai plus de lecteur physique comme beaucoup d'entre nous sur cette machine.

