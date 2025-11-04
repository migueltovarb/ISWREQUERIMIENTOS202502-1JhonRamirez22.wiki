# Contexto:
Una empresa desea digitalizar el control de su inventario para saber en tiempo real cuántos productos tiene en stock, gestionar proveedores y generar alertas cuando ciertos productos estén por agotarse.

## Requerimientos:

# Requerimientos Funcionales

| **ID** | **Descripción del Requerimiento Funcional** |
|:-------|:--------------------------------------------|
| **RF1** | El sistema debe permitir registrar productos con los siguientes datos:<br> - Nombre<br> - Código<br> - Descripción<br> - Precio |
| **RF2** | El sistema debe permitir a un administrador modificar la información de un producto:<br> - Nombre<br> - Precio<br> - Descripción |
| **RF3** | El sistema debe permitir eliminar productos a un administrador. |
| **RF4** | El sistema debe permitir asociar los productos con un código de barras. |
| **RF5** | El sistema debe registrar entradas de mercancía con:<br> - Fecha y hora<br> - Cantidad<br> - Proveedor<br> - Factura |
| **RF6** | El sistema debe permitir el despacho de mercancía con:<br> - Fecha<br> - Cantidad<br> - Proveedor<br> - Factura<br> - Nombres del destinatario y proveedor |
| **RF7** | El sistema debe examinar el stock disponible en el almacén para evitar sobrecarga. |
| **RF8** | El sistema debe tener gestión de usuarios y roles con diferentes permisos. |
| **RF9** | El sistema debe crear reportes básicos de stock y movimientos. |
| **RF10** | El sistema debe permitir visualizar el historial de movimientos de un producto (entradas, salidas y modificaciones). |
| **RF11** | El sistema debe permitir buscar productos por nombre o código. |

-----

# Requerimientos No Funcionales

| **ID** | **Descripción del Requerimiento No Funcional** |
|:-------|:-----------------------------------------------|
| **RNF1** | El sistema debe responder en menos de 1 segundo. |
| **RNF2** | El sistema debe ser de fácil uso. |
| **RNF3** | El sistema debe ser compatible con cualquier sistema operativo. |
| **RNF4** | El sistema debe ser compatible con cualquier navegador. |
| **RNF5** | El sistema debe monitorear en tiempo real el stock del almacén. |
| **RNF7** | El sistema debe tener una disponibilidad del 99.5% o superior. |
| **RNF8** | El sistema debe tener copias de respaldo y mecanismos de recuperación ante fallos. |
| **RNF9** | El sistema debe implementar autenticación segura mediante usuario y contraseña cifrada. |
| **RNF10** | El sistema debe permitir auditoría de acciones realizadas por los usuarios (registro de logs). |
| **RNF11** | La interfaz debe ser adaptable (responsive) y accesible desde dispositivos móviles. |
| **RNF12** | El sistema debe permitir conexión con dispositivos de lectura de código de barras (escáner). |


