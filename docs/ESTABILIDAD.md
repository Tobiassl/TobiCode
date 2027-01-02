> Las pruebas de Debian son históricas. Para esta candidata se probó WSL con un proveedor simulado.

> Las pruebas de Debian son históricas. Para esta candidata se probó WSL con un proveedor simulado.

# TobiCode 1.0.1-preview · Estabilidad en Debian 13 x64

- **Red:** `./TobiCode-CLI red [--json] [--internet]` informa de fuentes no disponibles sin abortar el resto. Si Netlink está restringido, puede mostrar contadores de `/proc/net/dev` y rutas de `/proc/net/route` aunque falten las IP locales. Consulta `/etc/resolv.conf` si no obtiene servidores DNS. `parcial` y `noDisponibles` indican los límites. Los códigos de error no incluyen credenciales del proxy. El informe puede contener IP locales: revisalo antes de compartirlo.
- **Conectividad:** sin `--internet` no se prueban destinos externos. Con esa opción se consulta DNS y se comprueba la conexión directa TCP/443 y TLS de example.com y www.microsoft.com. Detectar variables de proxy no prueba que el proxy funcione. Un fallo de conexión directa no demuestra que un navegador con proxy esté sin conexión.
- **BSOD en Linux y macOS:** `./TobiCode-CLI bsod codigo 0x124` acepta códigos hexadecimales no nulos de hasta ocho dígitos o nombres conocidos. Código incorrecto: salida 2. Código válido sin ficha local: salida 0 y aviso. `./TobiCode-CLI bsod "/ruta/evidencia" --informe` conserva resultados parciales (0) e identifica archivos dañados, inaccesibles y enlaces omitidos. Sin archivos analizables: informe incompleto (1). Un archivo no analizado no descarta un fallo.
- **Recuperación:** TestDisk y PhotoRec siguen siendo opcionales. Si falta el paquete, los lanzadores indican URL, nombre, SHA-256 y destino sin extraer. Consultá `Herramientas/Paquetes/LEEME.md`. No se descarga automáticamente. Trabajá sobre imágenes y recuperá en otro disco físico.
- **Contraseña maestra:** para `auth import` en Unix, usá una terminal interactiva. El JSON puede llegar por archivo o tubería; la contraseña se solicita en la terminal, separada del JSON. Sin terminal se cancela la importación. No compartas exportaciones de credenciales. El acceso gratuito sin cuenta y el cifrado se mantienen.

Pruebas: Debian 13 x64 en un contenedor sin privilegios bajo WSL 2. La ejecución física en macOS sigue pendiente. Los cambios de red y BSOD corresponden al motor Unix; en Windows se actualizaron las instrucciones cuando falta el paquete de recuperación.
