# Restricciones del Sistema

## Usabilidad  
- **Interfaz intuitiva**: Diseño simple y claro, evitando elementos innecesarios.  
- **Compatible con móviles y escritorio**: Uso de diseño responsivo con **CSS flexbox y tailwind, grid y media queries**.  

## Rendimiento  
- **Soporte para 60 usuarios simultáneos**: Optimizar consultas a la base de datos y usar caché.  
- **Tiempo de respuesta menor a 3 segundos**: Paginación de datos, carga asíncrona y código optimizado.  

## Seguridad  
- **Protección contra accesos no autorizados**: Uso de **JWT o OAuth**, cifrado de contraseñas y HTTPS.  
- **Cumplimiento de privacidad**: Cifrado de datos y políticas de privacidad claras.  

## Escalabilidad  
- **Soporte para más usuarios en el futuro**: Uso de **microservicios, Docker y bases de datos escalables**.  

## Mantenimiento  
- **Código modular y documentado**: Aplicar buenas prácticas de desarrollo y documentación con Swagger.  

## Disponibilidad  
- **Sistema activo en horario institucional**: Servidores en la nube con alta disponibilidad.  
- **Mínimo tiempo de inactividad**: Despliegues sin interrupciones y estrategias de rollback.  

## Funcionalidad  
- **Registro y actualización de calificaciones**: Validaciones en frontend y backend.  
- **Ponderaciones correctas**: Asegurar que sumen 100%.  
- **Notificaciones en tiempo real**: Uso de **WebSockets o Firebase**.  
- **Visualización de datos**: Actualización en vivo con gráficos dinámicos.  
- **Generación de informes**: Exportables en PDF y Excel.  
- **Autenticación segura**: Roles bien definidos y recuperación de contraseña confiable.  
