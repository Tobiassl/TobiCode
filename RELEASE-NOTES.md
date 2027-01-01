## 1.1.1-preview · RC5 · Remote 1.1.1-preview (10)

- Windows: diagnóstico y reparaciones nativas sin WSL, revisión local por operación y comprobación del objetivo. Se conservan el entorno aislado para programar, las exclusiones de limpieza, la bóveda y Remote.
- Windows: native diagnostics and repairs without WSL, per-operation review and target verification. Programming sandbox, cleanup exclusions, credential vault and Remote separation retained.
- También se recuperaron scripts y MCP stdio en Linux o WSL 2 y edición revisada fuera de Workspace. / Includes sandboxed scripts and stdio MCP on Linux or WSL 2 and reviewed edits outside Workspace.

**Alcance de pruebas / Test coverage.** Windows x64, Linux bajo WSL y emulador Android. Proveedor simulado con operaciones locales reales en archivos de prueba. No se iniciaron servicios ni se vació DNS en el equipo de trabajo. Sin validar físicamente: arranque desde USB, Windows Server, WinPE (Strelec/Hiren’s), Linux nativo, macOS Intel y ARM64, POCO, extensión Chrome vinculada y sesiones completas con un proveedor externo. Windows sin firma de distribución, macOS sin notarizar.

Windows x64, Linux under WSL and Android emulator. A simulated provider requested real local operations on disposable files. Live service start and DNS flush were not exercised. Physical USB boot, Windows Server, WinPE (Strelec/Hiren’s), native Linux, both Macs, POCO, paired Chrome and full external-provider sessions remain unverified. Windows is unsigned and macOS is not notarized.

# TobiCode 1.1.1-preview · Permisos / Permissions

### Soporte nativo de Windows · RC5

Con el ZIP completo en una unidad con escritura, abrí `TobiCode.exe` o `TobiCode-CLI.exe`. Las consultas y reparaciones nativas no necesitan WSL, Bash ni una instalación de TobiCode. Usan CMD y Windows PowerShell del sistema, sin perfil ni comandos arbitrarios generados por el modelo.

- Pedí «Revisa el estado de Windows y de los servicios». `tc_windows` admite versión, sistema, discos, procesos agregados, red y servicios. Para profundizar se conservan los MCP de soporte, servidor y USB. El resultado de una consulta puede llegar al proveedor.
- `tc_reparar` permite retirar el atributo de solo lectura de un archivo de texto compatible en disco fijo local o iniciar **Spooler** o **W32Time** si se verifica que está detenido. `tc_dns` permite vaciar la caché DNS. El inicio de un servicio puede requerir derechos adicionales. No se solicitan privilegios ni se modifica el tipo de inicio.
- Comprobá equipo, usuario, sesión, destino, operación y riesgos. Escribí el código local solo si estás de acuerdo y pulsá autorizar. Cancelar es la opción inicial. Cada revisión dura como máximo dos minutos y autoriza una sola operación. Si el resultado queda incierto, volvé a consultar el estado antes de reintentar. No se aceptan confirmaciones del móvil.
- La reparación del atributo admite un solo archivo txt, md, csv, json, xml, ini o log, sin enlaces ni flujos adicionales. No cambia permisos NTFS. Otras aplicaciones podrán sobrescribir el archivo si ya tienen permiso. Iniciar la cola puede imprimir trabajos pendientes; el servicio de hora puede ajustar el reloj. El vaciado de DNS obliga a repetir consultas. WinPE no usa estas reparaciones.

Windows: el agente puede consultar Soporte, Windows Server, USB, BSOD, recuperación y limpieza mediante los servidores locales verificados. Los paneles de revisión permiten cancelar el envío de resultados al modelo. Browse admite estado, pestañas, captura estructurada, navegación y clic; salvo estado, pide revisión local. Un sitio puede cambiar entre la consulta y el clic. No autorices confirmaciones de pago o borrado en un navegador.

### Programación y terminal

- `shell` acepta un programa Bash libre. Se puede ejecutar Python, compilar o probar scripts con las herramientas del sistema Linux. `tc_mcp` arranca un servidor externo por stdio: `command` es el comando Bash, `name` vacío pide el catálogo y `args` es un objeto JSON escrito como texto. Cada llamada arranca un proceso nuevo. No se admiten callbacks al cliente ni servidores HTTP desde este entorno.
- En Linux x64 y Windows con WSL 2 se requieren una distribución de confianza, bubblewrap con espacios de nombres de usuario, Python 3, Bash y libseccomp. No se instala nada automáticamente. Sin estos requisitos, en PE y en macOS, la ejecución aislada queda deshabilitada. La terminal interactiva y los scripts trabajan en `/tmp` desechable, sin montar el proyecto, la bóveda o los discos del usuario y sin red. Solo se exponen herramientas, bibliotecas y recursos del sistema. Los scripts tienen límites de CPU, memoria, salida y tiempo (40 segundos). La terminal no permite control de trabajos. Para probar un archivo, revisá su lectura, pasá el texto al intérprete y revisá los cambios antes de guardarlos.
- `tc_leer`, `tc_crear` y `tc_editar` admiten texto UTF-8 de hasta 64 KiB, con extensiones de desarrollo y límites de vista previa. Indicá un nombre simple en Workspace o una ruta absoluta. Una ruta externa requiere revisar primero la inspección y después la operación exacta. Cada revisión caduca a los dos minutos. Las escrituras requieren una nueva decisión, incluso si ya autorizaste la lectura. No se autorizan desde Remote. En Unix se requiere Python 3.9+ y una terminal local interactiva en modo canónico; sin ella se rechaza la operación. Evitá editores concurrentes: los bloqueos Unix son cooperativos.
- `glob`, `grep` y `skill` requieren revisar la consulta y la salida antes de compartir. Web y subagentes requieren aprobación local y mantienen los permisos de sesión. Una consulta web puede enviar datos al proveedor o al sitio; las redirecciones requieren una nueva solicitud. Las preguntas del asistente no son autorizaciones. No se habilitan Code Mode general, automatizaciones sin supervisión ni intérpretes con acceso libre al sistema. `tc_comando` conserva diagnósticos directos. `tc_dns` en Windows propone `ipconfig /flushdns`.

`TobiCode-CLI.exe limpieza`: Enter abre el inventario sin seleccionar nada. Revisá las rutas, cantidades, tamaños estimados y exclusiones. Escribí las categorías indicadas o cancelá con Enter. Solo archivos TMP directos de nombre generado, atributo temporal y 14 días o más. Límite: 512 por lote, cinco minutos, dos frases antes del borrado definitivo. Las carpetas anidadas, documentos, perfiles, partidas, descargas, copias y cachés gráficas (DirectX, NVIDIA, AMD, Intel, Mesa, Steam y juegos) quedan excluidas. Para un único shader compatible en Windows, escribí SHADER al inicio, introducí la ruta exacta y revisá tres decisiones. Puede haber tirones mientras se regenera. No se admiten carpetas ni comodines.
Linux y macOS: inventario y simulación. No se libera espacio: falta validar la eliminación por identidad sin carreras. WinPE: diagnóstico, sin intervenciones del agente. Verificá la instalación offline elegida; nunca uses X: como destino de reparación.

## English

### Windows host support · RC5

Run the extracted Windows package from a writable drive. Native checks and repairs use built-in CMD, Windows PowerShell and Windows APIs without WSL or a TobiCode installation. `tc_windows` reports version, system, fixed drives, aggregate process data, network state and services. Diagnostic output may reach the provider. The model cannot pass arbitrary scripts to the host interpreters.

`tc_reparar` clears the read-only attribute on one supported text file on a fixed local drive, or starts a stopped Spooler or W32Time service. `tc_dns` flushes the DNS cache. Check the computer, account, session, exact target, effects and risks before entering the local code and approving once. Cancel is the default. Review expires within two minutes. No elevation, Remote approval or WinPE repairs. Clearing read-only can allow overwrites, starting services can print pending jobs or adjust the clock, and DNS lookups may repeat. If the result is uncertain, check the current status before retrying.

### Development and terminal

`shell` accepts arbitrary Bash programs. `tc_mcp` runs external stdio servers in a fresh sandbox: supply a Bash startup command, an empty name to list tools or a tool name to call, and a JSON object encoded as text in args. Requires a trusted Linux x64 system (WSL 2 on Windows), bubblewrap with user namespaces, Bash, Python 3 and libseccomp. No network, host project or credentials. Temporary storage only. Script timeout: 40 seconds. No job control. No fallback to a host shell on macOS, PE or unsupported systems.

Read, create or replace supported UTF-8 source files (up to 64 KiB, subject to preview limits). Use a simple Workspace filename or an absolute path. External files require inspection consent and a separate review of the exact action. Unix requires Python 3.9+ and a foreground canonical TTY. Unix locks are advisory. Review searches and output before sharing. Web requests and delegation require local consent. Questions and Remote messages cannot authorize writes. General Code Mode and unattended scripts remain disabled.

Windows exposes verified local diagnostic servers and a limited Browse tool set. Review results before sharing them. Navigation, tabs, snapshot and click require local consent. Website contents may change. Windows also supports reviewed DNS cache flushing.

Run `TobiCode-CLI.exe limpieza` locally. Enter opens an unselected inventory. Review paths, size estimates and exclusions. Permanent deletion requires two explicit confirmations within five minutes. Only eligible temporary files are included, up to 512 per batch. Graphics caches, game saves, personal files and backups stay excluded. SHADER starts a separate three-step review for a single supported shader file. Regeneration may cause stutter. Unix cleanup only simulates and frees no space. WinPE agent repairs are disabled.


[SHA-256](https://github.com/Tobiassl/TobiCode/releases/download/v1.1.1-preview/SHA256SUMS.txt)
