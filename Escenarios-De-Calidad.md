| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 1 | < 2 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Estudiante | Consulta de notas |Interfaz de usuario| Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Visualización rápida de notas | Notas mostradas en menos de 2 segundos |

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 2 | < 5 segundos | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Generación de informes de rendimiento |Interfaz de usuario| Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Generación rápida de informes | Informes generados en menos de 5 segundos |

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 3 | < 1 hora | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Administrador | Recuperación del sistema en caso de fallo |Sistema| Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Recuperación rápida del sistema | Sistema recuperado en menos de 1 hora |

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 4 | 99.9% | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Usuario | Acceso al sistema |Sistema| Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Alta disponibilidad del sistema | Sistema disponible el 99.9% del tiempo |

| ID | LATENCIA | VERSION |
|-----|----------|---------|
| 5 | < 3 interacciones | 1.0     |

| FUENTE                 | ESTIMULO                           | ARTEFACTO                | AMBIENTE                          |
|------------------------|----------------------------------|--------------------------|----------------------------------|
| Usuario | Intento de agendar o cancelar cita |Interfaz de usuario| Plataforma en producción |

| RESPUESTA                                  | MEDIDA DE RESPUESTA                                      |
|-------------------------------------------|--------------------------------------------------------|
| Flujo de usuario optimizado | Cita gestionada en máximo 3 interacciones |
