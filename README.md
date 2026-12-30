<p align="center"><img src="docs/logo.png" width="220" alt="Logotipo de TobiCode"></p>

# TobiCode Portable & Remote

Herramientas portables de IA para soporte técnico: diagnóstico, rescate, recuperación y asistencia remota desde el móvil — sin instalación y con tus datos siempre en una carpeta tuya.

**Versión actual: 1.0.0-preview** · Windows x64 · Linux x64 · macOS Intel y Apple Silicon · Android (Remote)

> TobiCode se basa en [OpenCode](https://github.com/anomalyco/opencode) (licencia MIT) y añade todo lo que un técnico necesita en campo: servidores MCP de soporte, análisis de BSOD, rescate en WinPE, dictado en español y TobiCode Remote para seguir las sesiones desde el móvil. No es una copia de OpenCode: es una distribución completa y portable orientada a reparar equipos.

## Capturas

<p align="center"><img src="docs/screenshots/Desktop.png" width="860" alt="TobiCode Desktop en pantalla inicial"></p>
<p align="center"><em>Desktop — pantalla inicial, con la vinculación móvil y el botón de apoyo visibles.</em></p>

<p align="center"><img src="docs/screenshots/CLI.png" width="860" alt="TobiCode CLI en terminal"></p>
<p align="center"><em>CLI en terminal — /mcps, dictado (F10), modelos (F6/F7) y apoyo (F9) en el pie.</em></p>

<p align="center"><img src="docs/screenshots/WinPE-Rescate.png" width="860" alt="TobiCode en modo rescate WinPE"></p>
<p align="center"><em>Modo rescate (WinPE) — misma terminal, lista para arrancar desde USB.</em></p>

## Características principales

- **Asistente de IA para soporte técnico** — chat con el proveedor que tú configures (API propia u otros servicios), sesiones locales y memoria de trabajo en tu carpeta portable.
- **Diagnóstico de redes y hardware** — conectividad, DNS, rutas y estado del sistema; monitor de CPU, RAM, GPU (incluida VRAM y temperaturas cuando hay sensores), discos y eventos WHEA.
- **Análisis de BSOD** — consulta de códigos y análisis de volcados (Minidump, LiveKernelReports, WER) con informe local, sin subir archivos.
- **Rescate y recuperación** — herramientas de rescate local, TestDisk y PhotoRec para imágenes de disco (trabaja siempre sobre copias, nunca sobre el original).
- **Limpieza segura de disco** — vista previa por categorías con rutas, cantidades y consecuencias; selección y exclusión antes de borrar; simulación; confirmación explícita en el chat y en pantalla; revalidación de cada archivo antes de eliminarlo e informe del espacio realmente liberado. En Linux y macOS la limpieza es solo de análisis/simulación (sin borrado). La papelera y las actualizaciones de Windows solo se inventarían: nunca se vacían aquí.
- **Dictado en español sin conexión** — motor Vosk local (F10 o botón de micrófono), con parciales en directo y corrección de puntuación.
- **Portabilidad total** — descomprime y ejecuta. Todo (conversaciones, configuración, credenciales cifradas) vive dentro de la carpeta del programa; muévela de disco o de PC conservando estructura.
- **WinPE / Sergei Strelec** — lanzador de rescate para arrancar en entornos de reparación (ver estado de pruebas más abajo).

## Servidores MCP incluidos

| Servidor | Qué hace |
|---|---|
| Soporte Windows (15 herramientas) | Servicios, equipo, rendimiento, discos, red, dispositivos, eventos, protección, batería, SMART y limpieza segura con confirmación |
| Servidor Windows (6) | Utilidades y estado del servidor local |
| USB / Rescate (12) | BSOD, centro de recuperación y herramientas USB |
| Browse (3) | Navegador integrado para consulta |

Los resultados del MCP de soporte se muestran primero en tu pantalla y solo se comparten con el chat si los apruebas.
## Descargas

La versión pública inicial es una **preview (1.0.0-preview)**. Descarga el paquete de tu plataforma desde la página de releases del repositorio:

- **Windows x64:** [TobiCode-Windows-x64.zip](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-Windows-x64.zip) — incluye Desktop, CLI, WinPE, herramientas y la APK de Remote.
- **Linux x64:** [TobiCode-Linux-x64.zip](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-Linux-x64.zip) — CLI en terminal (requiere Python 3.9+ para el MCP de limpieza).
- **macOS Intel:** [TobiCode-macOS-Intel.zip](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-macOS-Intel.zip) — CLI en terminal.
- **macOS Apple Silicon:** [TobiCode-macOS-ARM64.zip](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-macOS-ARM64.zip) — CLI en terminal.
- **Android (Remote):** [TobiCode-Remote.apk](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-Remote.apk) — la app para vincular con el PC (solo se vincula desde la edición Desktop de Windows).
- **[SHA256SUMS.txt](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/SHA256SUMS.txt)** — hashes de todos los archivos anteriores. Verifícalos antes del primer uso:
  - Linux: sha256sum -c SHA256SUMS.txt
  - macOS: shasum -a 256 -c SHA256SUMS.txt
  - Windows (PowerShell): Get-FileHash .\TobiCode-Windows-x64.zip

Requisitos: Windows 10/11 x64 (Desktop/CLI/WinPE) · Linux x86_64 con glibc (CLI) · macOS 12+ Intel o Apple Silicon (CLI) · Android 8 o superior (Remote). Sin registro ni cuenta TobiCode: configuras tu propio proveedor de IA dentro de la app.

Los binarios de Windows no llevan firma Authenticode de producción y los de macOS no están notarizados: es posible que SmartScreen o Gatekeeper muestren un aviso la primera vez. No desactives las protecciones del sistema; descarga solo desde este repositorio y verifica el hash.

## Instalación y primer uso

1. Descarga el ZIP de tu plataforma y descomprímelo en una carpeta local (la ruta puede moverse después; conserva siempre la estructura completa).
2. Windows: abre TobiCode.exe (Desktop), TobiCode-CLI.exe (terminal) o TobiCode-WinPE.exe (rescate). Linux/macOS: abre una terminal en la carpeta y ejecuta ./TobiCode-CLI (si perdió el permiso, chmod +x TobiCode-CLI App/opencode Herramientas/Limpieza).
3. La primera vez, el perfil se crea dentro de la propia carpeta (Data/). Configura tu proveedor de IA desde la propia aplicación.
4. Para vincular el móvil (solo Desktop en Windows): abre Ajustes, sección TobiCode Remote, y pulsa Vincular móvil. Escanea el QR con la APK.
5. Para apoyar el desarrollo: botón «Apoyar TobiCode» en la barra inferior, F9, o el comando /donar en CLI/WinPE.

## Ejemplos para el chat

- «Analiza mi disco C: y muéstrame qué espacio puedo recuperar por categorías. No borres nada hasta que te confirme.»
- «Revisa los eventos del sistema de la última semana y dime si hay errores de hardware.»
- «Consulta el código de BSOD 0x124 y busca volcados recientes.»

## Compatibilidad por edición

| Edición | Plataforma | Superficie | Remote | Estado |
|---|---|---|---|---|
| Desktop | Windows x64 | Aplicación | Sí (QR) | Probado en laboratorio |
| CLI | Windows x64, Linux x64, macOS Intel/ARM | Terminal (TUI) | No | Windows/Linux probados; macOS pendiente de prueba física |
| Rescate | Windows x64 | WinPE (terminal) | No vincula (solo lectura) | Pendiente de prueba en WinPE físico |
| Remote | Android 8+ | App móvil | — (se vincula al Desktop) | Probado en laboratorio; pendiente prueba física completa |

La vinculación móvil solo está disponible en la edición Desktop de Windows. CLI y WinPE no muestran /vincular.

## TobiCode Remote

<p align="center"><img src="docs/logo-remote.png" width="110" alt="Logotipo de TobiCode Remote"></p>

Sigue tus sesiones de TobiCode desde Android: lee el chat, dicta por voz (el borrador lo confirmas tú en el PC antes de enviar), escribe instrucciones y cambia de sesión y de modelo, sin salir del ordenador.

Vinculación paso a paso:

1. Instala TobiCode-Remote.apk en el móvil (Android 8+). Es la misma APK de la release, con la misma firma en cada actualización.
2. En el PC (solo Windows, edición Desktop): Ajustes, TobiCode Remote, «Vincular móvil».
3. Escanea el QR con la app. El móvil y el PC confirman huella del certificado y canje único; sin PINs visibles ni contraseñas.
4. Funciona en tu red local y también por VPN con acceso a IP privada. El móvil necesita conexión a Internet o a tu VPN para abrir Revolut/consultar según el caso; la vinculación PC-móvil es privada (TLS con huella verificada por QR).
5. Cerrar Desktop interrumpe el acceso sin revocar la vinculación; desvincula desde el PC cuando quieras.

En el móvil no verás la IP del PC: solo Vincular/Desvincular y el estado. En CLI y WinPE no existe /vincular por seguridad (solo lectura).

<p align="center"><img src="docs/screenshots/Remote.png" width="860" alt="Página de vinculación de TobiCode Remote en Desktop"></p>
<p align="center"><em>Vinculación desde Desktop: el QR aparece al pulsar «Vincular móvil» (aquí, antes de generarlo).</em></p>
<!-- apoyo-tobicode -->
## Apoyar el desarrollo

Si TobiCode te ayudó a resolver una incidencia, podés apoyar su desarrollo con una aportación voluntaria por Revolut. ¡Gracias!

[♥ Apoyar con Revolut](https://revolut.me/tobiasslpc) · https://revolut.me/tobiasslpc

[<img src="docs/revolut.png" width="150" alt="Escaneá para apoyar TobiCode en Revolut">](https://revolut.me/tobiasslpc)

La aportación es opcional y sin funciones bloqueadas. TobiCode no procesa pagos ni confirma que se hayan completado: el importe y la confirmación los haces tú en Revolut. Sin SDK de pagos, sin backend y sin seguimiento de clics.
<!-- /apoyo-tobicode -->

## Soporte técnico profesional

¿Necesitas ayuda con un equipo concreto (reparación, migración, recuperación o puesta a punto)? Escríbeme por el catálogo de WhatsApp Business:

[♥ Catálogo de WhatsApp Business](https://wa.me/c/34624329353)

Es un canal comercial independiente del proyecto de código abierto: no envíes contraseñas, claves ni datos sensibles por chat.

## Privacidad y seguridad

- Todo se queda en tu carpeta portable: sesiones, configuración e historiales viven en Data/ dentro de la carpeta del programa. No hay cuenta de TobiCode ni servidor propio.
- Las credenciales de proveedores se cifran en tu equipo (DPAPI en Windows; Android Keystore en el móvil) y la vinculación Remote usa TLS con huella verificada por QR y canje único.
- Las peticiones de IA salen únicamente al proveedor que tú configures en la aplicación. Revisa sus políticas de privacidad antes de compartir evidencias de clientes.
- Los resultados de diagnóstico del MCP de soporte se muestran en tu pantalla y solo van al chat con tu aprobación.
- Nunca redistribuyas una carpeta Personal usada: contiene tu historial y tu configuración. Para compartir el programa, usa siempre los ZIP públicos de la release.

## Limitaciones y estado

- Esto es una **preview (1.0.0-preview)**, no una versión estable 1.0.0 publicada.
- Pendiente de prueba física: WinPE en equipo real, macOS en equipo real y Remote contra un teléfono con VPN externa. Lo marcado como probado lo ha sido en laboratorio.
- La limpieza en Linux/macOS es solo de análisis y simulación (el borrado automático está deshabilitado por seguridad).
- Windows sin firma Authenticode de producción; macOS sin notarizar.
- La pantalla y conexión de la página «TobiCode Remote» en Desktop solo contiene el estado y el interruptor de pantalla activa: quien vincula es el botón «Vincular móvil» de esa misma página.

## Licencias y atribuciones

- Base OpenCode 2.6.7 y archivos adaptados: licencia MIT (ver OpenCode-LICENSE.txt en este repositorio y la atribución de Anomaly en AVISOS.md).
- TestDisk y PhotoRec (CGSecurity), bajo GPL: los paquetes incluyen su código fuente completo (Herramientas/Paquetes) junto a los binarios.
- Motor de voz Vosk y modelo en español, FFmpeg y demás dependencias: avisos y licencias incluidas en la carpeta Licenses de cada paquete.
- Los nombres de terceros identifican a sus proyectos; no implican afiliación ni patrocinio. Este repositorio contiene código de integración y parches; no incluye perfiles, datos de usuario ni claves de firma.

## Registro de cambios

Consulta [CHANGELOG](Documentacion/CHANGELOG.md) y las notas de cada release.

---

# English

**TobiCode Portable & Remote** is a portable AI workspace for IT support technicians, built on [OpenCode](https://github.com/anomalyco/opencode) (MIT). It adds integrated support MCP servers (Windows diagnostics, USB/rescue, code/dump analysis), BSOD analysis, data recovery with TestDisk/PhotoRec, a confirmed-before-delete disk cleanup, offline Spanish dictation, a WinPE rescue launcher, and **TobiCode Remote**, an Android app to follow and drive your PC sessions remotely over your LAN or VPN with QR pairing (Windows Desktop only).

Downloads (preview 1.0.0-preview): Windows x64 ZIP (Desktop + CLI + WinPE + Remote APK), Linux x64 ZIP (CLI), macOS Intel ZIP (CLI), macOS ARM64 ZIP (CLI), Remote APK for Android, and SHA256SUMS.txt — all on the [releases page](https://github.com/Tobiassl/TobiCode/releases). Unzip, run from the included launcher, and configure your own AI provider inside the app. Windows binaries are unsigned and macOS builds are not notarized yet; verify SHA-256 hashes before first use.

Cleanup is preview-first: it shows per-category paths, counts and consequences, lets you include/exclude categories, simulates, and only deletes after your explicit confirmation plus re-validation of every file. On Linux/macOS cleanup is analysis/simulation only. The Recycle Bin and Windows Update caches are inventory-only everywhere.

Remote pairing: install the APK, open Settings → TobiCode Remote on Windows Desktop, tap «Vincular móvil», and scan the QR. Desktop, CLI and WinPE support is available in Spanish; the CLI/TUI home footer shows MCP status and the support link (F9 or /donar).

<!-- apoyo-tobicode -->
## Support the development

Si TobiCode te ayudó a resolver una incidencia, podés apoyar su desarrollo con una aportación voluntaria por Revolut. ¡Gracias!

[♥ Apoyar con Revolut](https://revolut.me/tobiasslpc) · https://revolut.me/tobiasslpc

[<img src="docs/revolut.png" width="150" alt="Escaneá para apoyar TobiCode en Revolut">](https://revolut.me/tobiasslpc)
<!-- /apoyo-tobicode -->

## Professional support

For hands-on help with a specific computer, use the WhatsApp Business catalog: https://wa.me/c/34624329353 — please never send passwords or sensitive data over chat.

See AVISOS.md for licenses and attributions. This is a preview release (1.0.0-preview), not a stable 1.0.0 publication.
