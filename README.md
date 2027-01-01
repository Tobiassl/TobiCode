> Candidata interna. El agente solo dispone de tc_estado. Limpieza en Windows: TobiCode-CLI.exe limpieza. Ningún modelo gratuito nuevo está activo. [Permisos / Permissions](docs/PERMISOS.md)

<p align="center"><img src="docs/logo.png" width="116" alt="TobiCode Portable"></p>

# TobiCode Portable & Remote

[Español](README.md) | [English](README.en.md)

Asistente de inteligencia artificial portable para diagnóstico, reparación, recuperación y asistencia técnica de equipos informáticos.

[![Release](https://img.shields.io/github/v/release/Tobiassl/TobiCode?include_prereleases&color=087f8c)][all]
[![Preview](https://img.shields.io/badge/status-Preview-975600)][tag]
[![Downloads](https://img.shields.io/github/downloads/Tobiassl/TobiCode/total)][all]
[![Stars](https://img.shields.io/github/stars/Tobiassl/TobiCode?style=flat&color=087f8c)](https://github.com/Tobiassl/TobiCode)
[![Last commit](https://img.shields.io/github/last-commit/Tobiassl/TobiCode)](https://github.com/Tobiassl/TobiCode/commits/main/)

## Descargas · 1.1.0-preview

[![Windows x64](https://img.shields.io/badge/Windows-x64-0969da?style=for-the-badge)][win]
[![Linux x64](https://img.shields.io/badge/Linux-x64-08696e?style=for-the-badge)][linux]
[![macOS Intel](https://img.shields.io/badge/macOS-Intel-465569?style=for-the-badge)][intel]
[![macOS Apple Silicon](https://img.shields.io/badge/macOS-ARM64-465569?style=for-the-badge)][arm]
[![Android Remote APK](https://img.shields.io/badge/Android-Remote_APK-157347?style=for-the-badge)][apk]

[**Todas las versiones**][all] · [**SHA256SUMS.txt**][sha] · [![WinPE](https://img.shields.io/badge/WinPE-Windows_ZIP-465569)][win]

**¿Usás un PC con Windows?** Descargá el ZIP de Windows, extraelo y abrí `TobiCode.exe`. La APK aparte es para el móvil. Verificá primero el SHA-256.

| ZIP / APK | MiB | Incluye |
|---|---:|---|
| [TobiCode-Windows-x64.zip][win] | 303.0 | Desktop, CLI, WinPE, Remote APK |
| [TobiCode-Linux-x64.zip][linux] | 146.4 | CLI · x86_64 |
| [TobiCode-macOS-Intel.zip][intel] | 128.0 | CLI · Intel |
| [TobiCode-macOS-ARM64.zip][arm] | 129.9 | CLI · Apple Silicon |
| [TobiCode-Remote.apk][apk] | 2.4 | Android · 1.1.0-preview |

[![Apoyar](https://img.shields.io/badge/Apoyar-Revolut-08696e)][support]

## TobiCode Desktop

![Inicio de Desktop en un entorno de prueba](docs/screenshots/Desktop.png)

<!-- YouTube: añadir aquí la demostración publicada y revisada. -->

## Funciones principales

TobiCode adapta [OpenCode 2.6.7](https://github.com/anomalyco/opencode/tree/v2.6.7) al trabajo de soporte. Conserva el chat y la selección de modelos, y añade lanzadores portables, herramientas de diagnóstico y un cliente Android. Podés llevar la carpeta en un USB con permiso de escritura.

- **Rendimiento y red:** revisá CPU, memoria, discos, eventos y conectividad. Los datos SMART y las temperaturas dependen del hardware y de los permisos.
- **Pantallazos azules:** consultá códigos de parada y buscá volcados de Windows. Un indicio por sí solo no identifica al controlador responsable.
- **Recuperación:** [descargá TestDisk y PhotoRec por separado](docs/Recuperacion.md). Usalos sobre una copia de la imagen del disco. Guardá lo recuperado en otra unidad.
- **Limpieza:** revisá temporales en la terminal de Windows. Los shaders quedan protegidos. Unix solo simula.
- **Dictado en español:** Desktop incluye Vosk local. Con el cursor en el mensaje, usá el micrófono o F10. Falta validar la precisión con voz real.

## ¿Qué edición me conviene?

| Edición | Uso recomendado | Vincula Android |
|---|---|---|
| Desktop · Windows | Interfaz gráfica y diagnóstico en el taller | Sí |
| CLI · Windows | Terminal y herramientas de soporte | No |
| WinPE · Windows | Rescate experimental en un entorno PE existente | No |
| CLI · Linux / macOS | Terminal, BSOD y simulación de limpieza | No |

<details><summary>TobiCode CLI · terminal de Windows</summary>

![Sesión de terminal de prueba renderizada desde ANSI](docs/screenshots/CLI.png)

</details>

<details><summary>TobiCode WinPE · lanzador de rescate</summary>

![Salida ANSI del lanzador en laboratorio; arranque físico pendiente](docs/screenshots/WinPE-Rescate.png)

</details>

## TobiCode Remote

[Dependencias y licencias de Android](docs/Android.md)

<img src="docs/logo-remote.png" width="86" alt="TobiCode Remote">

Desde Android podés leer y escribir en los chats de la carpeta vinculada durante un máximo de ocho horas. Los permisos de herramientas se aprueban en el PC.

1. Instalá la [APK de Remote][apk] y abrí **Desktop para Windows** en la misma red local de confianza. Actualizá ambos y volvé a vincularlos. Internet está inactivo; no abras puertos del router.
2. Pulsá **Vincular** en Inicio o en el chat y escaneá el QR desde Remote. Es de un solo uso, caduca en cinco minutos y da acceso directo: mantenelo privado. Desde Inicio, el primer mensaje del móvil crea una conversación nueva. Desde un chat local, ese chat aparece primero.
3. Tocá **Modelo de IA** encima del mensaje para elegir el modelo del próximo envío. Los modelos de pago pueden generar costes. **Historial** muestra los 500 chats locales más recientes de la carpeta vinculada. Elegí uno para abrirlo en ambos equipos o pulsá **Nuevo chat**. Se permiten capturas del chat. Revisá los datos visibles antes de compartirlas.
4. Usá **Desvincular móvil** en Desktop o **Desvincular** en Android. Sin conexión, cerrá el vínculo también en el PC. Cerrar Desktop termina el acceso. Las tareas ya iniciadas se cancelan por separado.

```mermaid
flowchart TD
  A[Remote · Android] <-->|TLS · huella del QR| B[Desktop · Windows]
  B --> C[Chat] --> D[Herramientas según permisos del PC]
```

## Ejemplos para el taller

Probá estas consultas en Windows. Pedí primero un diagnóstico sin cambios y revisá los datos antes de compartirlos.

- ¿Qué procesos consumen más CPU y memoria ahora?
- Consultá el estado SMART del SSD e indicá qué datos faltan.
- Revisá los eventos críticos disponibles de los últimos siete días.
- Buscá volcados recientes y explicá el código de parada 0x124.
- Consultá la protección con tc_estado.
- Revisá la configuración de red y la resolución DNS.
- ¿Qué herramientas de rescate hay en este USB?

<details><summary>Ejemplo de borrador en Desktop · sin enviar</summary>

![Borrador de diagnóstico en un equipo de prueba](docs/screenshots/Draft.png)

</details>

## Instalación y configuración

1. Descargá el archivo de tu plataforma y [SHA256SUMS.txt][sha]. Compará los 64 caracteres del resultado con la línea del archivo elegido. Si difieren, detenete.

| Sistema | Verificar antes de extraer |
|---|---|
| Windows · PowerShell | `Get-FileHash .\TobiCode-Windows-x64.zip` |
| Linux | `sha256sum TobiCode-Linux-x64.zip` |
| macOS | `shasum -a 256 TobiCode-macOS-ARM64.zip` · para Intel, sustituí ARM64 por Intel |
| APK · PowerShell | `Get-FileHash .\TobiCode-Remote.apk` |

2. Extraé el ZIP completo en una carpeta nueva con permiso de escritura. En Windows abrí `TobiCode.exe`, `TobiCode-CLI.exe` o, en PE, `TobiCode-WinPE.exe`. En Linux/macOS, abrí una terminal en la carpeta y ejecutá `./TobiCode-CLI`. Conservá los permisos de ejecución.
3. En Desktop abrí Ajustes → Proveedores; en la terminal, F7. Elegí el servicio, completá su autenticación y seleccioná un modelo. Guardá la contraseña maestra en un gestor seguro. Probá primero con datos ficticios.

## Servidores MCP incluidos

MCP conecta el asistente con herramientas. La disponibilidad depende de la edición, del sistema y de los permisos.

| Plataforma | Herramientas |
|---|---|
| Windows · Soporte | Rendimiento, servicios, dispositivos, red, eventos y limpieza |
| Windows · Servidor | Consultas sobre el servidor local |
| Windows · USB | Rescate, herramientas portables y BSOD |
| Windows · Browse | Consultas mediante navegador; puede usar la red |
| Linux / macOS | BSOD y limpieza; esta última requiere Python 3.9+ |

## Compatibilidad y requisitos

- **Windows x64:** Desktop y terminal comprobados en laboratorio. Windows Server, WinPE físico y Sergei Strelec pendientes. No se incluye una imagen de arranque.
- **Linux x64:** CLI probada en Debian 13 x64 en un contenedor sin privilegios bajo WSL 2. [Red restringida, BSOD, recuperación y contraseña maestra](docs/ESTABILIDAD.md). **macOS Intel y Apple Silicon:** ejecución física pendiente. La descarga opcional de CGSecurity para Mac es Intel; en Apple Silicon puede requerir Rosetta.
- **Android 10+:** APK instalada en el POCO. En pruebas instrumentadas por LAN se verificaron la creación del chat, los envíos, el historial, el cambio de modelo y la desvinculación. Quedan pendientes el escaneo con cámara, los reinicios y el cambio de red.

## Privacidad y seguridad

Protegé `Data/` y `Workspace/`. El proveedor de IA puede recibir consultas y resultados de herramientas. Usá un perfil por cliente y cifrá la unidad. [Privacidad](PRIVACIDAD.md) · [Seguridad](SECURITY.md).

## Preguntas frecuentes

**¿Es gratuito?** La descarga es gratuita.

**¿Necesito una suscripción?** TobiCode no exige suscripción. El proveedor puede cobrar por uso o por plan.

**¿Necesito una clave API?** Depende del proveedor. Algunos permiten iniciar sesión con una cuenta.

**¿Funciona sin Internet?** Algunas utilidades locales sí. Los modelos alojados en la nube necesitan conexión.

**¿Puedo usar un pendrive?** Sí, si permite escritura. Mové la carpeta completa con la aplicación cerrada.

**¿Funciona en Sergei Strelec?** Incluye un lanzador PE experimental. Falta validar ese entorno.

**¿Y en Windows Server?** No hay una matriz de versiones comprobada. Probá primero en laboratorio.

**¿Puedo usarlo con clientes?** Pedí autorización, comprobá las condiciones de uso y del proveedor, y limitá los datos compartidos.

**¿Dónde quedan las conversaciones?** El perfil portable guarda sesiones en `Data/`. El proveedor puede conservar su propia copia.

**¿Se envían datos a Internet?** Sí, según el proveedor, la navegación y las consultas de red que uses.

**¿Por qué Windows muestra una advertencia?** Los lanzadores carecen de firma de producción. Verificá el origen y el hash; mantené las protecciones activas.

**¿Es de código abierto?** El repositorio de desarrollo es privado. Los paquetes incluyen scripts de ejecución legibles. Cada componente de terceros mantiene su licencia.

**¿En qué se diferencia de OpenCode?** Añade un perfil portable, diagnóstico, rescate y Remote al entorno de OpenCode.

**¿Puedo usar el móvil?** Sí, como cliente de la sesión de Desktop Windows, con envío directo al chat.

**¿Cómo actualizo sin perder datos?** Cerrá la aplicación y hacé una copia cifrada de la carpeta. Extraé la versión nueva aparte. Verificá la compatibilidad del perfil antes de migrar; conservá la copia anterior.

**¿Cómo colaboro?** [Informá un problema o proponé una mejora](https://github.com/Tobiassl/TobiCode/issues/new/choose) con datos ficticios. Para fallos de seguridad consultá SECURITY.md.

## Limitaciones conocidas

Esta preview puede fallar. macOS aún no cuenta con notarización. No desactives SmartScreen, Gatekeeper ni el antivirus. Un cambio de cuenta o equipo puede exigir volver a vincular Remote. En una prueba de CLI, al cambiar la ruta la sesión dejó de aparecer en la lista del proyecto, aunque se pudo exportar por identificador. Conservá la ruta original y una copia cifrada.

## Versiones y actualizaciones

Consultá el [historial](CHANGELOG.md) y las [versiones publicadas][all]. El botón verde **Code → Download ZIP** solo descarga la documentación.

## Donaciones

[Apoyar por Revolut][support] es voluntario. No desbloquea funciones. En la aplicación usá F9 o `/donar` en la terminal. Confirmá el destinatario en Revolut.

<a href="https://revolut.me/tobiasslpc"><img src="docs/revolut.png" width="148" alt="Revolut QR"></a>

## Soporte técnico profesional

[Catálogo de WhatsApp Business](https://wa.me/c/34624329353) · Servicios de pago independientes de las donaciones. No envíes credenciales.

## Créditos, licencias y atribuciones

Basado en OpenCode y Rune. La licencia MIT de terceros no se extiende automáticamente a TobiCode. Hay comprobaciones de redistribución pendientes. [Avisos](AVISOS.md) · [Terceros](TERCEROS.md).

[all]: https://github.com/Tobiassl/TobiCode/releases
[tag]: https://github.com/Tobiassl/TobiCode/releases/tag/v1.1.0-preview
[support]: https://revolut.me/tobiasslpc
[win]: https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/TobiCode-Windows-x64.zip
[linux]: https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/TobiCode-Linux-x64.zip
[intel]: https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/TobiCode-macOS-Intel.zip
[arm]: https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/TobiCode-macOS-ARM64.zip
[apk]: https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/TobiCode-Remote.apk
[sha]: https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/SHA256SUMS.txt
