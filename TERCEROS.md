# Componentes de terceros · Third-party components

Revisión de la preview 1.0.0. Los avisos identifican dependencias posibles; confirmar la composición exacta de cada ejecutable requiere comparar compilaciones, bibliotecas y dependencias transitivas. Esta revisión no certifica el cumplimiento jurídico.

| Componente | Evidencia y obligaciones |
|---|---|
| OpenCode 2.6.7 y Rune | MIT. Mantener copyright y texto de licencia en copias y partes sustanciales. [Avisos](AVISOS.md). |
| .NET y WindowsDesktop | El ZIP Windows incluye licencias y avisos de Microsoft en `Licenses/`. Conservarlos junto con los de dependencias nativas. |
| Vosk 0.3.45 y vosk-model-small-es-0.42 | `Voz-LICENSE.txt` declara Apache-2.0. Incluir licencia, avisos aplicables y señalar modificaciones. Comprobar procedencia y bibliotecas vinculadas. |
| JavaScript y motores | `NPM-NOTICES.txt` identifica, entre otros, @anthropic-ai/sdk 0.71.2 (MIT) y 1.3.0 (Apache-2.0). Preservar permisos, atribuciones y NOTICE aplicables. Dos entradas sin identificador (@solidjs/start y xmlhttprequest-ssl) contienen textos permisivos. Verificar el inventario real por plataforma. |
| MPL y LGPL | Los avisos mencionan resvg, lightningcss y satori (MPL-2.0), sharp (incluye LGPL-3.0+) y OpenTUI (LGPL-2.1+ para componentes). Si se distribuyen, identificar archivos cubiertos, facilitar fuentes y, cuando corresponda, permitir sustitución o reenlazado. |
| FFmpeg 9.0.2 | Los cuatro motores contienen la biblioteca nativa oficial de OpenTUI 0.9.18. El proyecto declara enlace estático de FFmpeg. Conservar LGPL-2.1+, fuentes, scripts y materiales para modificar, depurar y reenlazar. Falta validar la sustitución en los motores empaquetados. |
| TestDisk y PhotoRec 7.2 | GPL-2.0 o posterior. Los cuatro ZIP contienen `Herramientas/Paquetes/testdisk-7.2.tar.bz2` con fuentes de ambos programas y configuración. Los paquetes binarios y las fuentes coinciden con las descargas de CGSecurity. Queda por cerrar la correspondencia de compilación, scripts y bibliotecas: el ZIP interno de Windows contiene 27 DLL, incluidas Cygwin, Qt y GLib. Mantener licencia y derechos GPL. |
| Remote 1.0.2-preview | [Dependencias Android y licencias](docs/Android.md). Los 22 artefactos coinciden con los hashes del informe de compilación. Se incluyen avisos externos para la APK independiente. Preservar el texto Apache-2.0, las atribuciones y avisos aplicables. |
| MCP y Browse | `Private/browse.exe` coincide byte por byte con [@opencode/browse-windows-x64 0.5.1](https://www.npmjs.com/package/@opencode/browse-windows-x64/v/0.5.1). La [licencia MIT](docs/Browse-MIT.txt) permite redistribuir conservando el aviso, idéntico a `Licenses/OpenCode.txt`. La comprobación cubre la copia de fábrica; Browse permite actualizaciones. |
| Otros componentes | Conservar licencias de Inter, Commit Mono, zlib, LLVM, Zig, WebP y demás bibliotecas según `Licenses/`. Comprobar avisos, atribuciones y restricciones sobre nombres de fuentes antes de modificar o redistribuir. |

## English

This is a distribution review, not legal clearance. Notices alone cannot establish what each binary contains. Preserve copyright, license and applicable NOTICE files for OpenCode, Rune, .NET, Vosk, the Spanish model, SDKs, fonts and native libraries. Mark changes where required.

- All four ZIPs contain TestDisk and PhotoRec 7.2 sources. Both source and platform archives match CGSecurity downloads. Build correspondence, scripts and bundled library sources still need verification.
- Check MPL file-level source availability and LGPL replacement or relinking rights for the components listed above. OpenTUI describes static FFmpeg linkage. Verify corresponding sources and build materials beyond the upstream URL.
- [Android dependency and license inventory](docs/Android.md): 22 artifacts matched the build report. The shipped Browse 0.5.1 executable matches the official npm package. Its MIT notice is identical to `Licenses/OpenCode.txt`. Keep it with all copies. Updates require separate review.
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

Links identify upstream versions. A dependency listing alone does not establish inclusion in a particular executable. MPL-covered source is available through the upstream links above. The Windows TestDisk archive contains 27 DLLs. Library source matching and OpenTUI replacement testing remain open.
