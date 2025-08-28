# 📌Gestión de libros
## Alta de registros
- **Historia de usuario:** Como bibliotecario quiero dar de alta nuevos libros para mantener la colección actualizada.  
- **Issue:** #1  
- **Comentarios:** Validar campos obligatorios (título, autor, ISBN).  

## Edición de registros
- **Historia de usuario:** Como bibliotecario quiero editar la información de un libro para corregir errores o actualizar datos.  
- **Issue:** #2  
- **Comentarios:** Control de duplicados.  

## Baja de registros
- **Historia de usuario:** Como bibliotecario quiero dar de baja un libro para depurar el inventario.  
- **Issue:** #3  
- **Comentarios:** Mantener registro histórico de bajas.  

---

# 📌Búsqueda y filtrado
## Búsqueda por título
- **Historia de usuario:** Como usuario quiero buscar libros por título para encontrarlos fácilmente.  
- **Issue:** #4  
- **Comentarios:** Tolerancia a mayúsculas/minúsculas.  

## Filtrado por autor, categoría o ISBN
- **Historia de usuario:** Como usuario quiero filtrar libros por autor, categoría o ISBN para refinar la búsqueda.  
- **Issue:** #5  
- **Comentarios:** Considerar búsqueda parcial (ej. coincidencias).  

---

# 📌Gestión de préstamos y devoluciones
## Registro de préstamos
- **Historia de usuario:** Como bibliotecario quiero registrar un préstamo con fecha de devolución para llevar control de ejemplares.  
- **Issue:** #6  
- **Comentarios:** Validar disponibilidad antes de registrar.  

## Devolución de ejemplares
- **Historia de usuario:** Como bibliotecario quiero actualizar el estado del libro al devolverse para reflejar disponibilidad.  
- **Issue:** #7  
- **Comentarios:** Estado pasa automáticamente a “disponible”.  

## Control de disponibilidad
- **Historia de usuario:** Como usuario quiero ver si un libro está disponible antes de solicitarlo.  
- **Issue:** #8  
- **Comentarios:** Mostrar “disponible” o “prestado” en la ficha del libro.  

---

# 📌Alertas automáticas
## Notificación de vencimiento
- **Historia de usuario:** Como usuario quiero recibir un correo cuando se acerque la fecha de devolución para evitar retrasos.  
- **Issue:** #9  
- **Comentarios:** Notificación automática 2 días antes de la fecha límite.  

---

# 📌Reportes
## Inventario actual
- **Historia de usuario:** Como administrador quiero generar un reporte de inventario actual para conocer el estado de la biblioteca.  
- **Issue:** #10  
- **Comentarios:** Exportable en PDF/Excel.  

## Historial de préstamos
- **Historia de usuario:** Como administrador quiero ver el historial de préstamos para analizar patrones de uso.  
- **Issue:** #11  
- **Comentarios:** Filtrar por fechas y usuarios.  

## Libros más solicitados
- **Historia de usuario:** Como administrador quiero consultar los libros más solicitados para planificar adquisiciones.  
- **Issue:** #12  
- **Comentarios:** Mostrar ranking por número de préstamos.  

---

# 📌Gestión de usuarios
## Creación de cuentas con roles
- **Historia de usuario:** Como administrador quiero crear cuentas de usuario con distintos roles para gestionar accesos.  
- **Issue:** #13  
- **Comentarios:** Roles: admin, bibliotecario, lector.  

## Administración de cuentas
- **Historia de usuario:** Como administrador quiero editar o eliminar cuentas para mantener el sistema actualizado.  
- **Issue:** #14  
- **Comentarios:** Registro de auditoría de cambios.  
