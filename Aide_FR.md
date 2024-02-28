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

