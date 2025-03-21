## Arquitectura En Capas ## 
La arquitectura en capas divide el sistema en capas o niveles que tienen responsabilidades específicas. Esto facilita la organización del código, la escalabilidad y el mantenimiento. Para tu proyecto, proponemos las siguientes capas: 
### **1. Capa de Presentación (Frontend)**
- **Interfaz de Profesores**:
  - Permite a los profesores registrar, editar y eliminar calificaciones (HU1, HU2, HU3, HU4).
- **Interfaz de Estudiantes**:
  - Permite a los estudiantes consultar sus notas y acceder a su historial (HU5, HU6).
- **Interfaz de Administradores**:
  - Permite a los administradores generar y exportar informes (HU7, HU8).

---

### **2. Capa de Aplicación (Backend)**
- **Gestión de Calificaciones**:
  - Implementa las HU1-HU4 (registro, edición, eliminación y visualización de calificaciones).
- **Consulta de Notas**:
  - Implementa las HU5 y HU6 (consulta de notas y acceso al historial).
- **Generación de Informes**:
  - Implementa las HU7 y HU8 (generación y exportación de informes).
- **Autenticación y Seguridad**:
  - Implementa las HU9-HU11 (autenticación, autorización y recuperación de contraseñas).

---

### **3. Capa de Datos (Base de Datos)**
- **Estudiantes**:
  - Almacena información de los estudiantes.
- **Profesores**:
  - Almacena información de los profesores.
- **Calificaciones**:
  - Almacena las calificaciones de los estudiantes.
- **Asignaturas**:
  - Almacena información sobre las asignaturas.

---

### **4. Capa de Seguridad**
- **Autenticación (HU9)**:
  - Gestiona el inicio de sesión de los usuarios.
- **Autorización (HU10)**:
  - Controla el acceso a las funcionalidades según el rol del usuario.
- **Recuperación de Contraseñas (HU11)**:
  - Permite a los usuarios recuperar sus contraseñas.

---

