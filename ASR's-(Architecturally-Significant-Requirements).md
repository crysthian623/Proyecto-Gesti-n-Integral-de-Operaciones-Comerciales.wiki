|Atributo de calidad|Escenario de calidad|Impacto|
|-|-|-|
|Consistencia de datos|Cuando se registre una venta, el sistema debe actualizar el inventario y la transacción en una sola operación atómica. Si falla una, falla toda.|Define el uso de transacciones ACID en la base de datos.|
|Portabilidad|La aplicación debe poder copiarse en un USB, llevarse a otra computadora con Windows y ejecutarse sin instalar dependencias complejas.|Impulsa una arquitectura monolítica autocontenida con base de datos embebida (SQLite).|
|Mantenibilidad|Un nuevo desarrollador debe poder entender la estructura del código y realizar una corrección simple en menos de 2 días.|Exige una estructura de proyecto clara, código legible y documentación técnica básica.|
|Escalabilidad|En el futuro, cuando la empresa crezca, el sistema debe poder migrarse a un servidor con base de datos PostgreSQL sin reescribir toda la aplicación.|Sugiere una clara separación entre la lógica de negocio y la capa de persistencia de datos (ej. usar un ORM o un Abstract Repository).|
|Rendimiento|10 usuarios deben poder usar el sistema simultáneamente sin que la respuesta al registrar una venta supere los 3 segundos.|Influirá en la elección de tecnologías ligeras y en evitar procesamiento bloqueante.|


