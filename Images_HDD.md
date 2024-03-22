# Table of contents

- [TODO](#todo)
- [Etude](#etude)
  - [Contrôles d'intégrité de l'image HDD](#contrles-dintgrit-de-limage-hdd)
  - [Compression](#compression)

<br>

# TODO
- [ ] Vérifier dans le temps pour la taille du disque
- [ ] Refaire Benchmark qcow2 VS raw (snapshots intéressants)

<br>

# Etude
## Références
### Drivers
- [Vogons](http://vogonsdrivers.com/index.php?catid=1&menustate=0,0)

## Contrôles d'intégrité de l'image HDD
- [x] Stop : ok
- [x] Reboot : ok
- [x] Arrêt brutal
- [x] Désinstallation d'application
- [x] Lancement après copie de l'image >> Erreur
- [x] Lancement durant la copie de l'image, puis lancement après >> Erreur, impossible de relancer l'image.

<br>

## Compression
Le gain de compression est ~80Mo soit dans les 10% entre le plus rapide et le plus performant, que ça soit entre winrar4 et winzip.

<br>

> [!NOTE]
> La compression permet de lever tout l'espace vide; c'est suffisant.

<br>
<hr>

#Caractéristiques
# Logiciel
- serveur ftp gratuit (Typsoft FTP server)(https://web.archive.org/web/20080318154239/http://en.typsoft.com/)

# Materiel
## Cartes Video
### Cirrus Logic GD5446

Bugs:
- Drivers 1.31
  - Exe qui posent problème DDraw16.dll
  - Bouton en haut pour réduire, maximiser, fermer.
- Drivers 1.4
  - Exe qui posent problème DDraw16.dll
- cirmm.drv : exemple en lançant winrar, l'extraction amène une erreur.