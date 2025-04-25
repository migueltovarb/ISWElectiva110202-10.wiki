# Arquitectura MTV (Model - Template - View)

La arquitectura MTV (utilizada comúnmente en frameworks como Django) divide la aplicación en tres componentes clave: **Modelos**, **Vistas** y **Plantillas**, separando la lógica de negocio, la gestión de solicitudes y la presentación.

---

## 1. Model (Modelos - Base de Datos)
Responsables de la representación y manejo de los datos. Aquí se definen las estructuras de la base de datos.

- **Estudiantes:**  
  Almacena información personal y académica de los estudiantes.

- **Profesores:**  
  Registra datos personales y profesionales de los docentes.

- **Calificaciones:**  
  Guarda las notas asignadas por los profesores a los estudiantes.

- **Asignaturas:**  
  Contiene los detalles de las materias cursadas.

>  Implementa la persistencia de datos usada por las historias de usuario HU1-HU8.

---

## 2. Template (Plantillas - Interfaz de Usuario)
Encargadas de la presentación visual de la aplicación. Utilizan los datos proporcionados por las vistas para renderizar el contenido en HTML.

- **Interfaz de Profesores:**  
  Permite registrar, editar, eliminar y consultar calificaciones. (HU1-HU4)

- **Interfaz de Estudiantes:**  
  Permite visualizar calificaciones e historial académico. (HU5-HU6)

- **Interfaz de Administradores:**  
  Generación y exportación de informes. (HU7-HU8)

- **Interfaces de Autenticación y Seguridad:**  
  Formularios de inicio de sesión, recuperación de contraseña, y control de accesos. (HU9-HU11)

---

## 3. View (Vistas - Lógica del Backend)
Gestionan las solicitudes del usuario, obtienen/actualizan datos desde los modelos y renderizan las plantillas apropiadas como respuesta.

- **Gestión de Calificaciones:**  
  Crea, edita, elimina y visualiza calificaciones. (HU1-HU4)

- **Consulta y Visualización de Notas:**  
  Acceso al historial académico. (HU5-HU6)

- **Generación de Informes:**  
  Genera y exporta los informes académicos. (HU7-HU8)

- **Autenticación y Seguridad:**  
  Controla el inicio de sesión, autorización por rol y recuperación de contraseñas. (HU9-HU11)

---

## Ventajas de la Arquitectura MTV
- Separación clara entre lógica, datos y presentación.
- Facilita el mantenimiento y escalabilidad del proyecto.
- Compatible con buenas prácticas de desarrollo como DRY (Don't Repeat Yourself) y SoC (Separation of Concerns).

