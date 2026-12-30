# Componentes de terceros · Third-party components

Revisión de la preview 1.0.0. Los avisos identifican dependencias posibles; confirmar la composición exacta de cada ejecutable requiere comparar compilaciones, bibliotecas y dependencias transitivas. Esta revisión no certifica el cumplimiento jurídico.

| Componente | Evidencia y obligaciones |
|---|---|
| OpenCode 2.6.7 y Rune | MIT. Mantener copyright y texto de licencia en copias y partes sustanciales. [Avisos](AVISOS.md). |
| .NET y WindowsDesktop | El ZIP Windows incluye licencias y avisos de Microsoft en `Licenses/`. Conservarlos junto con los de dependencias nativas. |
| Vosk 0.3.45 y vosk-model-small-es-0.42 | `Voz-LICENSE.txt` declara Apache-2.0. Incluir licencia, avisos aplicables y señalar modificaciones. Comprobar procedencia y bibliotecas vinculadas. |
| JavaScript y motores | `NPM-NOTICES.txt` identifica, entre otros, @anthropic-ai/sdk 0.71.2 (MIT) y 1.3.0 (Apache-2.0). Preservar permisos, atribuciones y NOTICE aplicables. Dos entradas sin identificador (@solidjs/start y xmlhttprequest-ssl) contienen textos permisivos. Verificar el inventario real por plataforma. |
| MPL y LGPL | Los avisos mencionan resvg, lightningcss y satori (MPL-2.0), sharp (incluye LGPL-3.0+) y OpenTUI (LGPL-2.1+ para componentes). Si se distribuyen, identificar archivos cubiertos, facilitar fuentes y, cuando corresponda, permitir sustitución o reenlazado. |
| FFmpeg 9.0.2 | `FFMPEG-SOURCE.md` describe enlace estático con OpenTUI, fuente y hash. Si está integrado, comprobar LGPL-2.1+, acceso equivalente al código correspondiente, scripts, materiales para reenlazar y condiciones de modificación y depuración. El enlace por sí solo no acredita cumplimiento. |
| TestDisk y PhotoRec 7.2 | GPL-2.0 o posterior. Los cuatro ZIP contienen `Herramientas/Paquetes/testdisk-7.2.tar.bz2` con fuentes de ambos programas y configuración. Falta cotejar la compilación, parches, scripts y fuentes de bibliotecas incluidas, entre ellas Cygwin, Qt y GLib en Windows. Mantener licencia y derechos GPL. |
| Remote 1.0.2-preview | AndroidX Core 1.15.0, JourneyApps 4.3.0 y ZXing Core 3.5.3: revisar Apache-2.0 y NOTICE. Hay metadatos de AndroidX y Kotlin/coroutines. No se identificó un conjunto completo de avisos en la APK. Revisar transitivas y facilitar avisos también al descargarla por separado. |
| MCP y Browse | Soporte, Servidor, USB, BSOD y limpieza requieren revisar las dependencias de cada implementación. Para `Private/browse.exe` no se acreditó la autorización específica de redistribución. No inferirla de la licencia de OpenCode. |
| Otros componentes | Conservar licencias de Inter, Commit Mono, zlib, LLVM, Zig, WebP y demás bibliotecas según `Licenses/`. Comprobar avisos, atribuciones y restricciones sobre nombres de fuentes antes de modificar o redistribuir. |

## English

This is a distribution review, not legal clearance. Notices alone cannot establish what each binary contains. Preserve copyright, license and applicable NOTICE files for OpenCode, Rune, .NET, Vosk, the Spanish model, SDKs, fonts and native libraries. Mark changes where required.

- All four ZIPs contain TestDisk and PhotoRec 7.2 sources. Matching builds, patches, scripts and bundled library sources still need verification.
- Check MPL file-level source availability and LGPL replacement or relinking rights for the components listed above. OpenTUI describes static FFmpeg linkage. Verify corresponding sources and build materials beyond the upstream URL.
- Confirm AndroidX, JourneyApps, ZXing and transitive notices for standalone APK users. Verify the MCP dependency inventory and permission to redistribute Browse separately.
- These conditions govern the covered components. No new license for original TobiCode additions is granted here.
