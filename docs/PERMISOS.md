# TobiCode 1.0.1 · Permisos / Permissions

Base 1.0.0 con confirmación interactiva en el motor. Las consultas de diagnóstico y las herramientas de solo lectura verificadas funcionan sin interrupciones. Antes de ejecutar comandos o scripts que pueden modificar el sistema, escribir archivos, usar Code Mode, navegar, delegar o llamar a MCP externos, el motor muestra un formulario local (Desktop/CLI en Windows; terminal en Unix) con la operación exacta, los comandos o argumentos, el destino y las consecuencias. Autorizar esta operación es de un solo uso, caduca a los dos minutos y queda ligada a ese contenido exacto: si cambia el comando, el archivo o el destino, se vuelve a preguntar. Cancelar es la opción inicial. Remote no puede aprobar operaciones en el PC.

Comandos de solo lectura (ls, cat, ipconfig sin vaciar la caché, sc.exe query, git status/log/diff/show, etc.) no piden confirmación; cualquier uso de PowerShell/CMD con efectos, redirecciones, encadenamiento o intérpretes anidados sí la pide, mostrando el comando completo. Las herramientas write, edit y patch siempre confirman con ruta y contenido. Las herramientas MCP incluidas de diagnóstico funcionan normalmente; la ejecución de limpieza y las utilidades USB que abren programas confirman en el motor además de sus propias revisiones. Los servidores MCP externos confirman cada llamada.

Limpieza: ejecutá la vista previa y revisá rutas, cantidades y tamaños. La selección habitual excluye la caché DirectX; la papelera y las actualizaciones son solo consulta. Si solicitás expresamente la caché DirectX, una confirmación específica adicional lista los archivos exactos antes de borrarlos. Ningún borrado se realiza sin tus confirmaciones.

En WinPE, el inventario de un Windows offline exige confirmar la instalación identificada (SYSTEM, SOFTWARE y núcleo); nunca se usa X: como destino. En macOS y en terminales Unix sin TTY interactiva, las operaciones sensibles se rechazan por falta de confirmación posible.

## English

1.0.1 is the 1.0.0 base with an engine-side confirmation layer. Verified read-only diagnostics run without interruption. Before state-changing commands or scripts, writes, Code Mode, navigation, delegation or external MCP calls, the engine shows a local form (Windows GUI; Unix TTY) with the exact operation, commands, target and consequences. Approval is one-time, expires in two minutes and is bound to that exact content; changes require a new confirmation. Cancel is the default. Remote cannot approve PC operations.

Read-only shell commands (listings, cat, ipconfig without flush, sc.exe query, git status/log/diff/show) do not prompt; PowerShell/CMD with effects, redirection, chaining or nested interpreters does. Write, edit and patch always prompt with path and content. Included diagnostic MCP tools run normally; cleanup execution and USB launchers also need engine confirmation. External MCP servers prompt on every call.

Cleanup shows a preview first. The usual selection excludes the DirectX cache; Recycle Bin and Windows Update are query-only. An express DirectX request needs an additional specific confirmation listing the exact files. Nothing is deleted without your confirmations. On WinPE, offline inventory requires confirming the identified installation; X: is never a target. On macOS and Unix without an interactive TTY, sensitive operations are refused for lack of a possible confirmation.

En Unix, las aprobaciones por terminal requieren `run` con TTY en modo canónico. Sin ese canal se rechazan. / Unix approvals require `run` with a canonical foreground terminal. Otherwise sensitive actions are denied.
