# Restricciones del Negocio

##  Gestión de Calificaciones

### Registro de Calificaciones
- **RN1:** Las calificaciones deben ser ingresadas dentro de un rango válido (por ejemplo, 0-100 o 0-5 según la escala utilizada por la institución).
- **RN2:** Solo los profesores asignados a una asignatura pueden registrar calificaciones para esa asignatura.
- **RN3:** Las calificaciones deben ser registradas dentro de un plazo establecido después de la evaluación.

### Edición de Calificaciones
- **RN4:** Las calificaciones solo pueden ser editadas por el profesor que las registró originalmente.
- **RN5:** Las ediciones de calificaciones deben registrar un historial de cambios para auditoría.

### Eliminación de Calificaciones
- **RN6:** Las calificaciones solo pueden ser eliminadas por el profesor que las registró o por un administrador.
- **RN7:** La eliminación de calificaciones debe requerir una confirmación adicional para evitar borrados accidentales.

### Visualización de Calificaciones por Profesores
- **RN8:** Los profesores solo pueden ver las calificaciones de los estudiantes matriculados en sus asignaturas.

##  Consulta de Notas

### Visualización de Calificaciones por Estudiantes
- **RN9:** Los estudiantes solo pueden ver sus propias calificaciones.
- **RN10:** Las calificaciones deben estar disponibles para los estudiantes solo después de ser publicadas por el profesor.

### Acceso al Historial de Calificaciones
- **RN11:** El historial de calificaciones debe incluir todas las evaluaciones realizadas durante el período académico.
- **RN12:** Los estudiantes deben poder acceder a su historial de calificaciones de períodos académicos anteriores.

## Gestión Académica

### Generación de Informes de Rendimiento
- **RN13:** Los informes deben incluir solo datos de estudiantes activos durante el período de evaluación.
- **RN14:** Los informes deben respetar la confidencialidad de los datos de los estudiantes.

### Exportación de Informes
- **RN15:** Los informes exportados deben incluir un sello o firma digital para garantizar su autenticidad.
- **RN16:** Los formatos de exportación deben ser compatibles con las herramientas de análisis utilizadas por la institución.

##  Autenticación y Seguridad

### Autenticación
- **RN17:** Las credenciales deben cumplir con los estándares de seguridad de la institución (longitud mínima, caracteres especiales, etc.).
- **RN18:** Los usuarios deben cambiar sus contraseñas periódicamente (por ejemplo, cada 90 días).

### Autorización
- **RN19:** Los roles y permisos deben ser definidos claramente y no deben superponerse.
- **RN20:** Los administradores deben tener acceso a todas las funcionalidades del sistema, pero deben usar sus privilegios solo para fines administrativos.
