# Historial · Changelog

## 1.0.1-preview · Remote 1.0.6-preview (11)

- Base completa 1.0.0 (terminal nativa, programación, MCP, administración, Browse, Remote y WinPE) con una sola capa nueva: confirmaciones interactivas en el motor, específicas y de un solo uso, antes de acciones sensibles. Sin GLM y sin catálogos cerrados de reparaciones.
- Full 1.0.0 base (native terminal, development, MCP, administration, Browse, Remote and WinPE) with one new layer only: engine-side interactive confirmations, specific and one-time, before sensitive actions. No GLM and no closed repair catalogs.
- Limpieza: la caché DirectX queda fuera de la selección habitual y solo se borra tras solicitud expresa y confirmación específica con la lista exacta. / Cleanup: the DirectX cache is out of the usual selection and is deleted only on express request with a specific confirmation listing the exact files.
- Remote 1.0.6-preview (11) desde el árbol 1.0.0 (Remote102), firmado con el certificado original. / Remote built from the 1.0.0 tree, signed with the original certificate.
- Pruebas / Tests: catálogo idéntico a 1.0.0 (12 herramientas, mismo fixture), confirmaciones aprobar/cancelar en archivos desechables, laboratorio de limpieza. Pendientes / Pending: macOS físico, WinPE físico, POCO, USB físico, Chrome vinculado, Windows 10 y sesión completa con proveedor de pago (el gratuito alcanzó el gateway y devolvió su límite de cuota).


## 1.1.1-preview · RC5 · Remote 1.1.1-preview (10)

- Windows: diagnóstico y reparaciones nativas sin WSL, revisión local por operación y comprobación del objetivo. Se conservan el entorno aislado para programar, las exclusiones de limpieza, la bóveda y Remote.
- Windows: native diagnostics and repairs without WSL, per-operation review and target verification. Programming sandbox, cleanup exclusions, credential vault and Remote separation retained.
- También se recuperaron scripts y MCP stdio en Linux o WSL 2 y edición revisada fuera de Workspace. / Includes sandboxed scripts and stdio MCP on Linux or WSL 2 and reviewed edits outside Workspace.

**Alcance de pruebas / Test coverage.** Windows x64, Linux bajo WSL y emulador Android. Proveedor simulado con operaciones locales reales en archivos de prueba. No se iniciaron servicios ni se vació DNS en el equipo de trabajo. Sin validar físicamente: arranque desde USB, Windows Server, WinPE (Strelec/Hiren’s), Linux nativo, macOS Intel y ARM64, POCO, extensión Chrome vinculada y sesiones completas con un proveedor externo. Windows sin firma de distribución, macOS sin notarizar.

Windows x64, Linux under WSL and Android emulator. A simulated provider requested real local operations on disposable files. Live service start and DNS flush were not exercised. Physical USB boot, Windows Server, WinPE (Strelec/Hiren’s), native Linux, both Macs, POCO, paired Chrome and full external-provider sessions remain unverified. Windows is unsigned and macOS is not notarized.


## 1.1.0-preview · Candidata / Candidate

Selector local de temporales en Windows, shaders protegidos, Remote 1.1.0-preview (9) y restricciones de herramientas en evaluación. [Permisos / Permissions](docs/PERMISOS.md).

## [1.0.0-preview](https://github.com/Tobiassl/TobiCode/releases/tag/v1.0.0-preview)

**Remote 1.0.5-preview (8).** Historial de chats de la carpeta vinculada, con fecha, cambio de conversación y opción de iniciar un chat nuevo. Actualizá Desktop y Android y volvé a vincularlos.

**Remote 1.0.5-preview (8).** Browse recent chats in the paired folder, switch conversations or start a new one. Update Desktop and Android and pair again.
**Browse 0.5.4 (Windows).** Browse actualizado a la versión oficial 0.5.4, con relay propio en `localhost:21988` (solo local, sin autoactualización). Vinculá tu navegador desde **Ajustes → Navegador Browse**; un perfil de Chrome mantiene una dirección activa, así que para usarlo junto con OpenCode normal necesitás otro perfil. Detalle en `Documentacion/BROWSE.md` dentro del ZIP de Windows.

**Browse 0.5.4 (Windows).** Browse updated to official 0.5.4, with its own relay on `localhost:21988` (local only, no self-updates). Pair your browser from **Ajustes → Navegador Browse**; one Chrome profile keeps a single active address, so use a separate profile alongside regular OpenCode. See `Documentacion/BROWSE.md` inside the Windows ZIP.


**Remote 1.0.4-preview (7).** QR desde Inicio sin iniciar un chat, desvinculación en ambos equipos, historial de preguntas con horas y saltos, formato de texto, capturas y selector de modelo encima del mensaje en Android.

**Remote 1.0.4-preview (7).** Pair from Home without starting a chat, disconnect on either device, jump to timestamped prompts and select a model above the message box and take screenshots on Android.

**Remote 1.0.3-preview (LAN).** Nuevo vínculo tc3: QR de un solo uso (5 minutos) que se aprueba al mostrarlo en el PC, TLS 1.3 mutuo con identidad de dispositivo en Android Keystore, una sola sesión compartida por hasta ocho horas, reconexión con eventos numerados y acciones sin duplicar. Al actualizar hay que volver a vincular. El acceso por Internet queda inactivo hasta disponer de un relay público. La firma de la APK no cambia.

**Remote 1.0.3-preview (LAN).** New tc3 pairing: single-use QR (5 minutes) approved by showing it on the PC, mutual TLS 1.3 with a device identity in Android Keystore, one shared session for up to eight hours, reconnection with numbered events and no duplicate actions. Updating requires pairing again. Internet access stays inactive until a public relay is available. The APK signing identity is unchanged.

**[Estabilidad en Debian 13 x64](docs/ESTABILIDAD.md).** El motor Unix conserva informes parciales con Netlink restringido, distingue evidencias BSOD fallidas y permite introducir la contraseña maestra al importar desde una terminal. Los lanzadores indican cómo obtener y verificar el paquete de recuperación. Remote se actualiza a 1.0.3-preview (ver arriba).

**[Debian 13 x64 stability](docs/STABILITY.md).** The Unix engine retains partial reports under Netlink restrictions, distinguishes unreadable BSOD evidence and prompts for the master password when importing from a terminal. Recovery launchers explain how to obtain and verify the archive. Remote is updated to 1.0.3-preview (see above).

**Revisión de los ZIP · ZIP refresh.** TestDisk y PhotoRec pasan a descarga separada. Se actualizan avisos y sumas sin cambiar los ejecutables. / TestDisk and PhotoRec are now separate downloads. Notices and checksums updated; executables unchanged.

Primera publicación de Desktop, CLI y lanzador WinPE para Windows x64, CLI para Linux x64 y macOS Intel/ARM64, y Remote 1.0.2-preview para Android. Incluye diagnóstico, rescate, limpieza por plataforma y vinculación desde Desktop.

First public release of Windows x64 Desktop, CLI and WinPE launcher, Linux x64 and macOS Intel/ARM64 CLI, and Android Remote 1.0.2-preview. Includes diagnostics, recovery, platform-specific cleanup and Desktop pairing.

[Notas de versión · Release notes](RELEASE-NOTES.md)
