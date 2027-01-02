# Componentes de terceros · Third-party components

Inventario de base 1.0.0, conservado en 1.0.1-preview. / Original dependency inventory retained in 1.0.1-preview. Los avisos identifican dependencias posibles; confirmar la composición exacta de cada ejecutable requiere comparar compilaciones, bibliotecas y dependencias transitivas. Esta revisión no certifica el cumplimiento jurídico.

| Componente | Evidencia y obligaciones |
|---|---|
| OpenCode 2.6.7 y Rune | MIT. Mantener copyright y texto de licencia en copias y partes sustanciales. [Avisos](AVISOS.md). |
| .NET y WindowsDesktop | El ZIP Windows incluye licencias y avisos de Microsoft en `Licenses/`. Conservarlos junto con los de dependencias nativas. |
| Vosk 0.3.45 y vosk-model-small-es-0.42 | `Voz-LICENSE.txt` declara Apache-2.0. Incluir licencia, avisos aplicables y señalar modificaciones. Comprobar procedencia y bibliotecas vinculadas. |
| JavaScript y motores | `NPM-NOTICES.txt` identifica, entre otros, @anthropic-ai/sdk 0.71.2 (MIT) y 1.3.0 (Apache-2.0). Preservar permisos, atribuciones y NOTICE aplicables. Dos entradas sin identificador (@solidjs/start y xmlhttprequest-ssl) contienen textos permisivos. Verificar el inventario real por plataforma. |
| MPL y LGPL | Los avisos mencionan resvg, lightningcss y satori (MPL-2.0), sharp (incluye LGPL-3.0+) y OpenTUI (LGPL-2.1+ para componentes). Si se distribuyen, identificar archivos cubiertos, facilitar fuentes y, cuando corresponda, permitir sustitución o reenlazado. |
| FFmpeg 9.0.2 | OpenTUI 0.9.18 integra FFmpeg mediante enlace estático. LGPL-2.1 o posterior. Fuentes, instrucciones de sustitución y pruebas al final de esta página. |
| TestDisk / PhotoRec 7.2 | GPL-2.0 o posterior. Los ZIP revisados incluyen lanzadores. Los binarios y bibliotecas de CGSecurity se obtienen mediante [descarga oficial separada](docs/Recuperacion.md). |
| Remote 1.0.1-preview | [Dependencias Android y licencias](docs/Android.md). Inventario de 22 artefactos originales más OkHttp, Okio y Kotlin stdlib, con SHA-256 de los JAR. En el PC: Go (BSD) y github.com/coder/websocket (MIT); ver `Licenses/Remote-Go.txt` y `Licenses/Remote-WebSocket.txt` en el ZIP. Preservar el texto Apache-2.0, las atribuciones y avisos aplicables. |
| MCP y Browse | `Private/browse.exe` coincide byte por byte con [@opencode/browse-windows-x64-baseline 0.5.4](https://www.npmjs.com/package/@opencode/browse-windows-x64-baseline/v/0.5.4). La [licencia MIT](docs/Browse-MIT.txt) permite redistribuir conservando el aviso, idéntico a `Licenses/OpenCode.txt`. La comprobación cubre la copia de fábrica; Browse se actualiza con TobiCode. |
| Otros componentes | Conservar licencias de Inter, Commit Mono, zlib, LLVM, Zig, WebP y demás bibliotecas según `Licenses/`. Comprobar avisos, atribuciones y restricciones sobre nombres de fuentes antes de modificar o redistribuir. |

## English

This is a distribution review, not legal clearance. Notices alone cannot establish what each binary contains. Preserve copyright, license and applicable NOTICE files for OpenCode, Rune, .NET, Vosk, the Spanish model, SDKs, fonts and native libraries. Mark changes where required.

- Revised ZIPs include launchers. Download TestDisk and PhotoRec directly from [CGSecurity](docs/Recuperacion.md).
- Check MPL file-level source availability and LGPL replacement or relinking rights for the components listed above. OpenTUI describes static FFmpeg linkage. Verify corresponding sources and build materials beyond the upstream URL.
- [Android dependency and license inventory](docs/Android.md): 22 artifacts matched the build report. The shipped Browse 0.5.4 executable matches the official npm package. Its MIT notice is identical to `Licenses/OpenCode.txt`. Keep it with all copies. Updates ship with TobiCode after separate review.
- These conditions govern the covered components. No new license for original TobiCode additions is granted here.

## Fuentes de referencia · Source references

- [TestDisk / PhotoRec 7.2](https://www.cgsecurity.org/testdisk-7.2.tar.bz2) · SHA-256 `f8343be20cb4001c5d91a2e3bcd918398f00ae6d8310894a5a9f2feb813c283f`
- [FFmpeg 9.0.2](https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz) · SHA-256 `8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e`
- [resvg-wasm 2.6.2](https://github.com/yisibl/resvg-js/tree/9ca058462ac529120c8cc84ddcd6fef644cc5406)
- [lightningcss 1.33.0](https://github.com/parcel-bundler/lightningcss/tree/1d680fa14e9a089c92dc0929f869d6757ae91c30)
- [satori 0.63.2](https://github.com/vercel/satori/tree/074f0b38ed0f5d8fa768f709c0bb072b2d6c99e1)
- [OpenTUI 0.9.18](https://github.com/anomalyco/opentui/tree/514532afbe14fa133a3ad3ec381d7d5053b72e52)
- [sharp 0.35.5](https://github.com/lovell/sharp/tree/51a990faa26ade5586a4934ac9673c98d8893326)

[Texto MPL-2.0](docs/MPL-2.0.txt) · [FFmpeg build script](https://github.com/anomalyco/opentui/blob/514532afbe14fa133a3ad3ec381d7d5053b72e52/packages/native/scripts/build-ffmpeg.ts)

Los enlaces identifican versiones de referencia; la presencia en el inventario no demuestra por sí sola la distribución de cada módulo. El código cubierto por MPL conserva los derechos de sus titulares y se puede obtener en los enlaces anteriores.

Links identify upstream versions. A dependency listing alone does not establish inclusion in a particular executable. MPL-covered source is available through the upstream links above.

## OpenTUI y FFmpeg · Library replacement

[OpenTUI 0.9.18: código y compilación / source and build](https://github.com/anomalyco/opentui/tree/514532afbe14fa133a3ad3ec381d7d5053b72e52/packages/native) · [FFmpeg 9.0.2](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.1-preview/ffmpeg-9.0.2.tar.xz)

Los cuatro motores contienen las bibliotecas nativas oficiales de esa versión. Para usar una compilación compatible, recompilá OpenTUI con la versión modificada de FFmpeg usando el script de compilación enlazado y las instrucciones de `Licenses/FFMPEG-SOURCE.md`. Definí `OPENTUI_LIB_PATH` solo para el proceso de la CLI con la ruta absoluta de la biblioteca de confianza para tu arquitectura. No cambies la configuración global. Se comprobó la carga externa de la biblioteca oficial en Windows x64 y Linux x64 (WSL). Quedan pendientes macOS y una recompilación modificada.

All four engines contain the matching upstream native libraries. To replace them, rebuild OpenTUI with your modified FFmpeg using the linked build scripts and `Licenses/FFMPEG-SOURCE.md`. Set `OPENTUI_LIB_PATH` for the CLI process only to the absolute path of a trusted compatible library (`opentui.dll`, `libopentui.so`, `libopentui.dylib`). External loading of the original library was verified on Windows x64 and Linux x64 (WSL); macOS and a modified rebuild remain untested.

Se respetan los derechos de modificación, sustitución y depuración de los componentes cubiertos por la LGPL. / The rights to modify, replace and debug LGPL-covered components are preserved, including reverse engineering for debugging such modifications.

Windows / Linux: bun-pty 0.4.11 (MIT), Copyright 2025 Dilip Thapa. Licenses/bun-pty-LICENSE.txt.
