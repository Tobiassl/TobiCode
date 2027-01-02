## 1.0.2 · Revisión de permisos y Papelera / Permissions and Recycle Bin update

- Windows: se retiró la ventana externa de confirmación. Las operaciones sensibles usan la solicitud integrada del chat. Si la CLI no puede pedir permiso, cancela la acción. El chat y las lecturas habituales siguen sin interrupciones.
- La limpieza permite vaciar la Papelera del usuario en la unidad de Windows activa mediante una vista previa y una autorización específica. No se incluye con temporales. Los shaders siguen protegidos.
- Windows now uses in-chat approvals for sensitive actions instead of a separate confirmation window. Non-interactive clients decline requests they cannot present. Chat and routine reads remain uninterrupted.
- Windows cleanup can empty the current user's Recycle Bin on the active Windows volume after a preview and separate approval. This is never bundled with temporary files. Shader caches remain protected.
- Remote 1.0.7 (12) conserva su firma y no requiere reinstalación. / Remote 1.0.7 (12) keeps its signature and needs no reinstall.

# TobiCode 1.0.2 · Permisos / Permissions

El chat, las búsquedas y los diagnósticos habituales no necesitan la ventana de TobiCode. En Windows, revisá y respondé dentro del chat para cambiar archivos, ejecutar comandos sensibles, delegar o llamar a herramientas externas. El permiso es de un solo uso y caduca a los dos minutos. Los diagnósticos locales te piden permiso antes de compartir resultados con el proveedor. En CLI sin interfaz de aprobación, las solicitudes se rechazan. En Unix, `run` conserva el código de terminal interactiva. Las ventanas propias de utilidades y del sistema, incluida la contraseña maestra, se conservan.

**Papelera de Windows:** pedí «Mostrame la Papelera de C: y preguntame antes de vaciarla». La vista previa muestra cantidad y tamaño. Para vaciar, elegí solo `papelera` y confirmá la frase en el chat. Es irreversible. Windows vacía todo el contenido de tu usuario en esa unidad al ejecutar; evitá enviar archivos a la Papelera durante la revisión. Si se detectan cambios, pedí otra vista previa. No se admiten rutas, lotes mixtos, WinPE ni instalaciones sin conexión. Las actualizaciones, DirectX, otros shaders y las cachés de juegos quedan fuera de la limpieza. Linux y macOS solo simulan. Revisá los scripts externos por separado.

## English

Ordinary chat, searches and routine diagnostics do not need a separate TobiCode window. On Windows, review sensitive commands, file changes, delegation and external tools in chat. Approvals are single-use and expire after two minutes. Local diagnostic results require consent before sharing. Non-interactive clients decline requests they cannot present. Unix `run` retains interactive terminal codes. System dialogs, utility windows and master password prompts remain available.

**Windows Recycle Bin:** ask to preview the Recycle Bin on the active Windows volume. Check the count and size. Select only `papelera` and enter the requested phrase in chat. Emptying is permanent and covers all items in the current user's bin on that volume at execution time. Avoid recycling other items during review. If a change is detected, request a new preview. No arbitrary paths, mixed batches, WinPE or offline installations. Windows updates, DirectX, other shaders and game caches are excluded from cleanup. Linux and macOS only simulate. Review external scripts separately.


[SHA-256](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.2/SHA256SUMS.txt)

Pendientes: Windows 10, Server, WinPE físico, POCO y Chrome vinculado. / Pending: Windows 10, Server, physical WinPE, POCO and paired Chrome.

Windows 11 x64 y Linux x64 (WSL): CLI con proveedor simulado local. Remote: emulador Android. macOS: revisión estática, sin ejecución.

Windows 11 x64 and Linux x64 (WSL): CLI with a local mock provider. Remote: Android emulator. macOS: static checks only.
