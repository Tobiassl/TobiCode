# TobiCode 1.1.0-preview · Remote 1.1.0-preview (9)

# TobiCode 1.1.0-preview · Pruebas internas / Internal testing

No distribuir. La auditoría de todas las vías de ejecución está pendiente. El agente de esta compilación tiene un diagnóstico limitado (`tc_estado`). Shell, Code Mode y llamadas a herramientas MCP se restringen mientras se valida su autorización. La configuración de proveedores se conserva.

**Windows**: `TobiCode-CLI.exe limpieza` abre el selector en la terminal, sin categorías marcadas. Revisá las rutas. Solo admite temporales directos con nombre generado, atributo temporal y al menos 14 días. Límite: 512 archivos en total. El borrado definitivo exige escribir dos frases vinculadas a la revisión. Enter cancela. No acepta entrada redirigida ni confirmaciones de Remote. Los shaders quedan protegidos incluso si se solicitan. Linux y macOS conservan solo consulta y simulación. No hay limpieza en WinPE en esta prueba.

**Modelo general:** Ajustes → Proveedores y modelos → Comprobar conexión al catálogo consulta OpenRouter sin mensajes ni claves. GLM 5.3 Free no se activa: falta verificar el límite de gastos de la sesión completa. Si se agota una cuota, esperá a que se renueve. Los proveedores ya configurados conservan sus tarifas.

**Internal testing only.** Agent tools are restricted. Windows cleanup requires a local terminal and two explicit confirmations. Shaders stay protected. Unix cleanup is read-only. The optional OpenRouter catalog check sends no messages or credentials. No new inference route is enabled.


[Android](docs/Android.md) · [SHA-256](https://github.com/Tobiassl/TobiCode/releases/download/v1.1.0-preview/SHA256SUMS.txt)
