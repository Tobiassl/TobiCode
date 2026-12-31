# TestDisk & PhotoRec · 7.2

**Español.** Solo para recuperación. Descargá el archivo oficial de CGSecurity para tu sistema. Verificá el SHA-256 y colocá el archivo **sin extraer ni cambiar el nombre** en `Herramientas/Paquetes/`. Una vez guardado, podés usarlo sin conexión. La descarga es manual. En Apple Silicon la herramienta Intel puede requerir Rosetta. Si el hash difiere, detenete.

**English.** Only needed for recovery. Download the official CGSecurity archive for your system, verify SHA-256 and place it **unextracted and unchanged** in `Herramientas/Paquetes/`. Once saved it works offline. This is a manual download. The Intel tool may require Rosetta on Apple Silicon. Stop if the hash differs.

### Windows x64

[testdisk-7.2.win64.zip](https://www.cgsecurity.org/testdisk-7.2.win64.zip)

SHA-256: `e97e203ce77b6b1a3a37d01beccf069dc6c4632b579ffbb82ae739cdda229f38`

### Linux x64

[testdisk-7.2.linux26-x86_64.tar.bz2](https://www.cgsecurity.org/testdisk-7.2.linux26-x86_64.tar.bz2)

SHA-256: `19669b6d36314d6e531efdf836c768574e8a556d1e9db3c8f3c4e93a5092cb1c`

### macOS Intel / Apple Silicon

[testdisk-7.2.mac_intel_x86_64.tar.bz2](https://www.cgsecurity.org/testdisk-7.2.mac_intel_x86_64.tar.bz2)

SHA-256: `05cfe47e4d0c5667ba218af83b81aa18ad1e4cbbedfcab334e6f770d53d59386`

## Verificación / Verification

- Windows: `Get-FileHash .\testdisk-7.2.win64.zip`
- Linux: `sha256sum testdisk-7.2.linux26-x86_64.tar.bz2`
- macOS: `shasum -a 256 testdisk-7.2.mac_intel_x86_64.tar.bz2`

Windows: `Herramientas/TestDisk.cmd` · `Herramientas/Recuperar con PhotoRec.cmd`

Linux / macOS: `./Herramientas/TestDisk "/path/copy.img"` · `./Herramientas/PhotoRec "/path/copy.img" "/path/other-drive"`

Usá siempre una copia de la imagen, con destino en otro disco físico. / Always work on a copy of the image and save results on another physical drive.

[CGSecurity](https://www.cgsecurity.org/wiki/TestDisk_Download) · Christophe Grenier & contributors · [GPL · Source 7.2](https://www.cgsecurity.org/testdisk-7.2.tar.bz2)
