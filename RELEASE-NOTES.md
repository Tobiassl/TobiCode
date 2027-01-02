## 1.0.2 · Remote 1.0.7 (12)

- El chat, las búsquedas y Code Mode de lectura ya no abren una confirmación general. Las operaciones sensibles se revisan cuando se van a ejecutar. En Windows elegí **Confirmar** o **Cancelar**.
- La limpieza de Windows solo puede eliminar temporales elegibles. Los shaders de GPU y DirectX quedan protegidos incluso si se solicitan expresamente. Linux y macOS mantienen la simulación.
- Remote conserva la APK firmada 1.0.7 (12). Para aplicar el cambio, actualizá el PC.

- Chat, searches and read-only Code Mode no longer prompt for blanket approval. Sensitive actions are reviewed at execution time. Windows offers **Confirmar** (confirm) and **Cancelar** (cancel).
- Windows cleanup only deletes eligible temporary files. GPU and DirectX shader caches remain protected even when explicitly requested. Linux and macOS retain simulation only.
- The signed Remote APK remains 1.0.7 (12). Update the PC to apply this change.

# TobiCode 1.0.2 · Permisos / Permissions

El chat, las lecturas, las búsquedas web, las consultas BSOD de Unix y los comandos de diagnóstico reconocidos no requieren el cuadro de autorización del motor. El proveedor puede recibir los resultados. Code Mode revisa las acciones que ejecuta. Escribir o editar archivos, ejecutar comandos no reconocidos como lectura, delegar o llamar a servidores MCP externos requiere autorización local. Algunas herramientas tienen controles propios antes de compartir información o actuar en el navegador.

En Windows revisá la operación y elegí Confirmar o Cancelar. Cancelar es la opción predeterminada. En Unix usá `run` con terminal interactiva en primer plano y Python 3; escribí el código mostrado o pulsá Enter para cancelar. Sin terminal compatible se rechaza la operación sensible. El permiso caduca en dos minutos, sirve una vez y no puede concederse desde Remote.

En Windows, la limpieza solo admite temporales seleccionados, con vista previa, confirmación en el chat y revisión local. DirectX, otros shaders, cachés de juegos y carpetas personales quedan fuera del borrado. Papelera y actualizaciones son de consulta. En Linux y macOS solo hay inventario y simulación. Esta protección corresponde a la herramienta de limpieza; revisá siempre los comandos y scripts antes de autorizarlos.

## English

Chat, reads, web searches, Unix BSOD lookups and recognized diagnostic commands do not trigger the engine approval dialog. Results may reach your provider. Code Mode checks the actions it runs. File changes, commands outside the read-only rules, delegation and external MCP calls require local approval. Individual tools can request consent before sharing data or using the browser.

On Windows, review the details and choose Confirmar or Cancelar (default). On Unix, use `run` with Python 3 and a foreground interactive terminal. Type the displayed code or press Enter to cancel. Sensitive actions fail closed without a compatible terminal. Approval expires after two minutes, applies once and cannot be granted via Remote.

Windows cleanup only removes selected eligible temporary files after preview, chat confirmation and local review. DirectX, other shaders, game caches and personal folders are excluded. Recycle Bin and updates are inventory only. Linux and macOS only support inventory and simulation. The exclusion applies to the cleanup tool; review independent commands and scripts before approving them.


[SHA-256](https://github.com/Tobiassl/TobiCode/releases/download/v1.0.2/SHA256SUMS.txt)

Pendientes: Windows 10, Server, WinPE físico, POCO y Chrome vinculado. / Pending: Windows 10, Server, physical WinPE, POCO and paired Chrome.

Windows 11 x64 y Linux x64 (WSL): CLI con proveedor simulado local. Remote: emulador Android. macOS: revisión estática, sin ejecución.

Windows 11 x64 and Linux x64 (WSL): CLI with a local mock provider. Remote: Android emulator. macOS: static checks only.
