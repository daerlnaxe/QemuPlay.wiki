# Présentation

<br>

Sommaire:
- [A Propos](#A-Propos)
  - [Prérequis](#Prérequises)
  - [Références](#Références)
- [Contenu du Package](#Contenu-Du-Package)
  - [Au sujet de l'image HDD windows 98](#Au-sujet-de-limage-HDD-windows-98)
  - [Au Sujet du mode Bridge](#Au-sujet-du-mode-bridge)
  - [Quelques mots...](#Quelques-mots)

<br>

----
# A Propos
Ce package a pour but de permettre de créer une machine virtuelle sous QEMU afin de jouer aux jeux en 2D demandant Windows98 ainsi que d'avoir des shaders au dessus pour améliorer le rendu.


<br>

> [!CAUTION]
> Ne jamais lire une image HDD avec QEMU si vous êtes en train d'en faire une copie manuellement: gros risque de corruption.


<br>

## Prérequis
- Windows x64.
- Une clé d'activation pour windows 98.
- Machines de test
    - intel 4770k 16Go ddr3
    - Laptop I5 2.9Ghz

<br>

## Références
- [Video Online](http://www.youtube.com/watch?v=rqZagp_78ZE)
- [Téléchargement du package](https://app.mediafire.com/0h1koc37bbeo5)

<br>

# Contenu du package
Le package contient tout le nécessaire mais vous pouvez aussi télécharger sur les sites:
- ~~Une image de disque dur préinstallé Windows 98 : win98fr.raw~~ > plus depuis la version 0.3
- [ShaderGlass](https://github.com/mausimus/ShaderGlass) pour améliorer le rendu
- QEMU Qui permet de créer une machine virtuelle (le premier tuto a été fait avec la version 6.2)
- Un fichier PowerShell permettant un lancement simplifié

<br>
<br>

> [!IMPORTANT]
> Depuis la version 0.3 l'image HDD Windows est à part.

<br>

## Au sujet de l'image HDD windows 98
Le disque système n'est pas très grand (un peu comme à l'époque) et a été prévu pour accueillir surtout l'OS. Je vous invite à consulter le fichier [Win98 On QEMU.pdf](./Win9x%20On%20QEMU%20v0.2.0.pdf) pour voir comment faire un autre disque et le charger, le plus important est détaillé.


~~J'ai ajouté un serveur ftp pour faciliter les transferts, les identifiants sont:~~
~~- User:~~
```
 Admin
```
~~- Password~~
```
epoYRfEw
```

Le mot de passe pour se connecter est "1234", pensez à le changer.

<br>

## Au sujet du mode Bridge
- Vous êtes sur le net donc attention

<br>


## Quelques mots...
Normalement j'ai effacé mes traces ainsi que les anciens jeux, si vous constatez quelque chose merci de me prévenir.

Tout a été vérifié par VirusTotal et ma propre édition de Kaspersky, je ne pourrais pas être tenu pour responsable en cas de soucis.

<br>


Projet **ArchW98** : C'est un projet en cours de développement une clé usb à plugger sur n'importe quelle machine sans intervention spécifique de l'utiisateur afin de lancer Windows98. Projet fonctionnel visible sur 

[Démo du Projet ArchW98](https://www.youtube.com/watch?v=MZzoFQTkN9M&t=1s)

<br>
<hr>