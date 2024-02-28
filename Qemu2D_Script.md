# TODO
- [ ] Include parameter for ShaderGlass in JSon

# Etude
# PowerShell
Récupérer le chemin d'installation de qemu
```Powershell
Get-ChildItem -Path $env:ProgramFiles -Recurse -Filter '*.exe' -ErrorAction SilentlyContinue | Where-Object {$_.FullName -like '*qemu*'} | Select-Object FullName
```

> [!NOTE]
> Trop long