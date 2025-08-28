| Requerimiento / Épica | Historia de Usuario | Issue | Comentarios |
|------------------------|---------------------|-------|-------------|
| **Gestión de libros** | Como bibliotecario quiero dar de alta nuevos libros para mantener la colección actualizada. | #1 | Validar título, autor, ISBN. |
|                        | Como bibliotecario quiero editar la información de un libro para corregir errores o actualizar datos. | #2 | Control de duplicados. |
|                        | Como bibliotecario quiero dar de baja un libro para depurar el inventario. | #3 | Mantener registro histórico de bajas. |
| **Búsqueda y filtrado** | Como usuario quiero buscar libros por título para encontrarlos fácilmente. | #4 | Tolerancia a mayúsculas/minúsculas. |
|                        | Como usuario quiero filtrar libros por autor, categoría o ISBN para refinar la búsqueda. | #5 | Considerar búsqueda parcial (ej. coincidencias). |
| **Gestión de préstamos y devoluciones** | Como bibliotecario quiero registrar un préstamo con fecha de devolución para llevar control de ejemplares. | #6 | Validar disponibilidad antes de registrar. |
|                        | Como bibliotecario quiero actualizar el estado del libro al devolverse para reflejar disponibilidad. | #7 | Estado pasa a “disponible”. |
|                        | Como usuario quiero ver si un libro está disponible antes de solicitarlo. | #8 | Mostrar “disponible” o “prestado”. |
| **Alertas automáticas** | Como usuario quiero recibir un correo cuando se acerque la fecha de devolución para evitar retrasos. | #9 | Notificación automática 2 días antes. |
| **Reportes** | Como administrador quiero generar un reporte de inventario actual para conocer el estado de la biblioteca. | #10 | Exportable en PDF/Excel. |
|                        | Como administrador quiero ver el historial de préstamos para analizar patrones de uso. | #11 | Filtrar por fechas y usuarios. |
|                        | Como administrador quiero consultar los libros más solicitados para planificar adquisiciones. | #12 | Ranking por número de préstamos. |
| **Gestión de usuarios** | Como administrador quiero crear cuentas de usuario con distintos roles para gestionar accesos. | #13 | Roles: admin, bibliotecario, lector. |
|                        | Como administrador quiero editar o eliminar cuentas para mantener el sistema actualizado. | #14 | Registro de auditoría de cambios. |
