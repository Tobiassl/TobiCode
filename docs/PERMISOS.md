# TobiCode 1.0.2 · Permisos / Permissions

El chat, las lecturas, las búsquedas web, las consultas BSOD de Unix y los comandos de diagnóstico reconocidos no requieren el cuadro de autorización del motor. El proveedor puede recibir los resultados. Code Mode revisa las acciones que ejecuta. Escribir o editar archivos, ejecutar comandos no reconocidos como lectura, delegar o llamar a servidores MCP externos requiere autorización local. Algunas herramientas tienen controles propios antes de compartir información o actuar en el navegador.

En Windows revisá la operación y elegí Confirmar o Cancelar. Cancelar es la opción predeterminada. En Unix usá `run` con terminal interactiva en primer plano y Python 3; escribí el código mostrado o pulsá Enter para cancelar. Sin terminal compatible se rechaza la operación sensible. El permiso caduca en dos minutos, sirve una vez y no puede concederse desde Remote.

En Windows, la limpieza solo admite temporales seleccionados, con vista previa, confirmación en el chat y revisión local. DirectX, otros shaders, cachés de juegos y carpetas personales quedan fuera del borrado. Papelera y actualizaciones son de consulta. En Linux y macOS solo hay inventario y simulación. Esta protección corresponde a la herramienta de limpieza; revisá siempre los comandos y scripts antes de autorizarlos.

## English

Chat, reads, web searches, Unix BSOD lookups and recognized diagnostic commands do not trigger the engine approval dialog. Results may reach your provider. Code Mode checks the actions it runs. File changes, commands outside the read-only rules, delegation and external MCP calls require local approval. Individual tools can request consent before sharing data or using the browser.

On Windows, review the details and choose Confirmar or Cancelar (default). On Unix, use `run` with Python 3 and a foreground interactive terminal. Type the displayed code or press Enter to cancel. Sensitive actions fail closed without a compatible terminal. Approval expires after two minutes, applies once and cannot be granted via Remote.

Windows cleanup only removes selected eligible temporary files after preview, chat confirmation and local review. DirectX, other shaders, game caches and personal folders are excluded. Recycle Bin and updates are inventory only. Linux and macOS only support inventory and simulation. The exclusion applies to the cleanup tool; review independent commands and scripts before approving them.
