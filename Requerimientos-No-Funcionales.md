|ID|Requerimiento RNF|Descripción|
|-|-|-|
|RNF-01|Rendimiento|El sistema debe ser capaz de registrar una venta y actualizar el inventario en menos de 3 segundos bajo una carga de 10 usuarios concurrentes.|
|RNF-02|Escalabilidad|La arquitectura del sistema debe estar preparada para una futura migración a una base de datos cliente-servidor (ej. PostgreSQL) sin cambios mayores en la lógica de la aplicación.|
|RNF-03|Confiabilidad|El sistema debe garantizar la consistencia de los datos, evitando inconsistencias entre el inventario y las ventas registradas (ej. mediante transacciones).|
|RNF-04|Mantenibilidad|El código debe estar documentado y seguir estándares de codificación para permitir que un nuevo desarrollador se incorpore al proyecto en un máximo de 2 días.|
|RNF-05|Portabilidad|La solución debe ser una aplicación autocontenida y portable, capaz de ejecutarse en Windows sin necesidad de instalación de software adicional complejo.|
|RNF-06|Usabilidad|La interfaz debe ser intuitiva, permitiendo a un usuario administrativo realizar una venta completa con un máximo de 5 interacciones (clics) luego de 1 día de entrenamiento.|
