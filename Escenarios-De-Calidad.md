---

### **Escenarios de Calidad Completos**

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 1 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Estudiante | Consulta de notas | Interfaz de usuario | Plataforma en producción con 300 usuarios simultáneos |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Visualización rápida de notas | Notas mostradas en menos de 2 segundos, incluso con 300 usuarios activos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 2 | < 5 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Generación de informes de rendimiento | Interfaz de usuario | Plataforma en producción con grandes volúmenes de datos |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Generación rápida de informes | Informes generados en menos de 5 segundos, incluso con grandes volúmenes de datos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 3 | 99.9% | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Usuario | Acceso al sistema | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Alta disponibilidad del sistema | Sistema disponible el 99.9% del tiempo |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 4 | < 1 hora | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Recuperación del sistema en caso de fallo | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Recuperación rápida | Sistema recuperado en menos de 1 hora |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 5 | < 1 segundo | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Usuario | Autenticación en el sistema | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Autenticación rápida y segura | Inicio de sesión en menos de 1 segundo, con acceso restringido a funciones según perfil |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 6 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Encriptación de datos sensibles | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Encriptación eficiente | Datos sensibles encriptados en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 7 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Desarrollador | Protección contra SQL Injection y XSS | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Prevención de vulnerabilidades | Ataques bloqueados en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 8 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Usuario | Acceso desde dispositivos móviles y navegadores modernos | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Compatibilidad garantizada | Interfaz funcional en menos de 2 segundos en móviles, tabletas y ordenadores |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 9 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Desarrollador | Integración con API REST | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Integración eficiente | Respuesta de API en menos de 2 segundos, siguiendo estándares REST |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 10 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Desarrollador | Modularidad del sistema | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Independencia de módulos | Cambios en un módulo no afectan a otros, con respuesta en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 11 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Desarrollador | Documentación del código | Sistema | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Código bien documentado | Acceso a documentación en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 12 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Registrar un nuevo estudiante | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Registro exitoso | Registro completado en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 13 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Rechazar una inscripción | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Rechazo exitoso | Inscripción rechazada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 14 | < 3 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Listar todas las inscripciones | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Listado rápido | Inscripciones mostradas en menos de 3 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 15 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Buscar inscripciones por nombre o documento | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Búsqueda rápida | Resultados mostrados en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 16 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Visualizar detalles de una inscripción | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Visualización rápida | Detalles mostrados en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 17 | < 3 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Listar estudiantes aptos para matrícula | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Listado rápido | Estudiantes mostrados en menos de 3 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 18 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Buscar estudiantes en el sistema | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Búsqueda rápida | Resultados mostrados en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 19 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Realizar matrícula de un estudiante | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Matrícula exitosa | Proceso completado en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 20 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Registrar información médica del estudiante | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Registro rápido | Información registrada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 21 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Registrar información psicológica del estudiante | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Registro rápido | Información registrada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 22 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Asignar acudiente a un estudiante | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Asignación rápida | Proceso completado en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 23 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Crear usuario de perfil acudiente | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Creación rápida | Usuario creado en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 24 | < 3 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Asignar estudiantes a un grupo académico | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Asignación rápida | Proceso completado en menos de 3 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 25 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Asignar docente a un grupo | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Asignación rápida | Proceso completado en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 26 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Agregar asignatura a un grupo | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Agregación rápida | Asignatura agregada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 27 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Docente | Visualizar estudiantes matriculados en un grupo | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Visualización rápida | Lista de estudiantes mostrada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 28 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Docente | Agregar actividad al cronograma | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Agregación rápida | Actividad agregada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 29 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Docente | Eliminar actividad del cronograma | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Eliminación rápida | Actividad eliminada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 30 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Docente | Crear nuevo indicador académico | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Creación rápida | Indicador creado en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 31 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Docente | Evaluar indicador a un estudiante | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Evaluación rápida | Calificación asignada en menos de 2 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 32 | < 3 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Generar boletines de calificaciones | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Generación rápida | Boletines generados en menos de 3 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 33 | < 5 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Generar informes gráficos de rendimiento | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Generación rápida | Gráficos generados en menos de 5 segundos |

---

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 34 | < 3 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Exportar informes en PDF y Excel | Interfaz de usuario | Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Exportación rápida | Informes exportados en menos de 3 segundos |

---
