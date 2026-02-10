## Copia de seguridad y sincronización de datos

Finzen implementa un sistema de copias de seguridad *local-first* diseñado para reflejar directamente la base de datos interna de la aplicación en el dispositivo del usuario. Este proceso garantiza redundancia y portabilidad de los datos sin la intervención de servidores externos.

### Descripción funcional

El sistema funciona mediante dos métodos principales:

- **Sincronización automática:** Cuando se detecta un entorno compatible, la aplicación puede vincularse a un archivo local específico. Una vez establecido, los cambios realizados en la interfaz se sincronizan periódicamente con el archivo JSON seleccionado.
- **Exportación manual:** Los usuarios pueden generar una instantánea puntual de toda su base de datos. Esta acción inicia la descarga manual de un archivo JSON que contiene todas las cuentas, transacciones y categorías.

### Compatibilidad del sistema

La función de copia de seguridad automática depende de estándares web modernos para el acceso al sistema de archivos. La compatibilidad varía según el motor del navegador y sus protocolos de seguridad:

- **Entornos compatibles:** La sincronización automática funciona plenamente en navegadores basados en Chromium (como Google Chrome y Microsoft Edge).
- **Pruebas y validación:** El flujo de copias de seguridad automatizadas ha sido probado en Google Chrome, tanto en versiones de escritorio como móviles.
- **Limitaciones:** Navegadores como Firefox y Safari no admiten actualmente las APIs necesarias para la escritura automática de archivos. En estos entornos, la aplicación sigue siendo totalmente funcional, pero los usuarios deben utilizar la función de exportación manual para asegurar sus datos externamente.

### Requisitos operativos

Para garantizar la integridad del proceso de copia de seguridad, deben cumplirse las siguientes condiciones:

1. **Permisos:** El usuario debe conceder explícitamente permisos de lectura y escritura a la aplicación para el directorio o archivo elegido cuando el navegador lo solicite.
2. **Sesión activa:** La sincronización automática se produce mientras la aplicación está activa; cualquier cambio realizado se sincroniza una vez que la sesión se restablece en un navegador compatible.
