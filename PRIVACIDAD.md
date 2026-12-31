# Privacidad · Privacy

| Lugar | Qué puede quedar o transmitirse |
|---|---|
| Carpeta portable | `Data/` puede guardar sesiones, configuración, registros, caché, credenciales y vínculos. `Workspace/` puede contener documentos e informes. Si usás USB, viajan en esa unidad. |
| Equipo anfitrión | Pueden quedar temporales, registros del sistema, cachés de controladores o archivos de recuperación. Una ejecución portable puede dejar rastros. |
| Chat y MCP | Las consultas, fragmentos de archivos y resultados autorizados pueden llegar al proveedor de IA. Revisá sus condiciones de retención. Las rutas, volcados y eventos pueden identificar a personas o equipos. |
| Red | Browse se actualiza con TobiCode; su relay escucha solo en el equipo local. La navegación y los diagnósticos externos pueden revelar IP y destinos. La opción de red `--internet` puede realizar consultas DNS y TLS a example.com y www.microsoft.com. |
| Voz | Desktop utiliza Vosk local. El dictado de Android depende del servicio de voz del dispositivo, que puede procesar audio en línea. El texto enviado pasa al chat. |
| Remote | El móvil puede recibir los títulos y fechas de los chats locales de la carpeta vinculada y el contenido del chat seleccionado y enviar texto si se lo autorizás. Puede conservar autorización y borradores cifrados en Android Keystore. El QR temporal contiene datos de conexión. Revocá el vínculo desde el PC si perdés el teléfono. |

La contraseña maestra protege valores de credenciales del perfil; no cifra todas las conversaciones. El vínculo de Desktop reside en memoria. Android permite capturas y conserva el borrador al desvincular. Copiar la carpeta a otra cuenta o equipo puede exigir volver a vincular. Tras cambiar la ruta, revisá proyectos y herramientas que guarden rutas absolutas.

**Trabajo con clientes:** obtené permiso, separá perfiles, cifrá el soporte y sus copias, y revisá cada resultado antes de compartirlo. No adjuntes perfiles, volcados, imágenes de disco, archivos de configuración, QR ni registros sin depurar. Al terminar, desvinculá el móvil y acordá la conservación o eliminación de datos.

La limpieza Unix consulta metadatos; el chat puede incluir cantidades, tamaños y estados. `./TobiCode-CLI limpieza previa` permite consultar el inventario local sin enviarlo al chat. En Windows, la autorización para compartir datos de soporte y las confirmaciones de borrado son decisiones distintas.

## English

`Data/` can hold settings, sessions, credentials, logs, caches and pairing state. `Workspace/` can contain reports and client files. They travel with the USB drive. System logs, temporary files and driver caches can remain on the host.

AI providers may receive prompts, file excerpts and approved tool output. Check retention terms. Browse updates ship with TobiCode; its relay listens only on this computer. Network diagnostics and browsing may disclose your IP and destinations; `--internet` can contact example.com and www.microsoft.com via DNS and TLS. Unix cleanup can report metadata to chat; local preview avoids sending the inventory. Windows support sharing and deletion confirmations are separate.

Desktop speech recognition uses local Vosk. Android speech services may process audio online. Sent text can reach the AI provider. Remote can receive chat titles and dates from the paired folder and the selected chat content and send text when authorized. Pairing state and drafts persist encrypted in Android Keystore. Keep the QR private and revoke lost phones on the PC.

The master password protects credential values, not the whole profile. Desktop pairing lives in memory. Android allows screenshots and keeps drafts after unlinking. Moving computers or accounts may require pairing again. Check stored paths after moving. Get client permission, isolate profiles, encrypt storage and backups, review outgoing results and agree on retention. Never share raw logs, profiles, dumps, disk images or QR codes.
