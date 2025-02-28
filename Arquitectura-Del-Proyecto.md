
# Modelo (Model) #
El modelo maneja la lógica de datos y la seguridad de las claves asociadas a los elementos.

Responsabilidades:

Almacenar y gestionar los datos de los elementos y sus claves.
Implementar cifrado para proteger la información.
Manejar la lógica de negocio relacionada con la recuperación de claves.
Validar los permisos del usuario antes de mostrar la clave.
Tecnologías:

Base de datos: PostgreSQL o MongoDB.
ORM: Hibernate (Java) o SQLAlchemy (Python).
Cifrado: AES-256 o Hashing con bcrypt.
# Vista (View) #
La vista es la interfaz con la que interactúa el usuario para visualizar la clave asociada a un elemento.

Responsabilidades:

Mostrar la clave solo si el usuario tiene permisos.
Interactuar con el usuario de forma clara y segura.
Implementar medidas de seguridad en la interfaz para evitar accesos indebidos.
Tecnologías:

Framework Frontend: React.js, Vue.js o Angular.
UI/UX: Tailwind CSS, Bootstrap o Material UI.
Seguridad: Protección contra XSS y CSRF.
# Controlador (Controller) #
El controlador actúa como intermediario entre la vista y el modelo, manejando la lógica de solicitud y respuesta.

Responsabilidades:

Recibir las solicitudes del usuario.
Validar la autenticación y autorización.
Solicitar la clave al modelo y enviarla a la vista.
Aplicar medidas de seguridad en el backend.
Tecnologías:

Lenguaje Backend: Python (FastAPI, Django).
Middleware de seguridad: JWT para autenticación.
API Gateway: Express.js o API Gateway de AWS.

# Objetivo Del Proyecto #

Desarrollar un Sistema de Gestión de Estudiantes y Notas que permita a los profesores registrar calificaciones de manera eficiente, a los estudiantes consultar su rendimiento académico en tiempo real y a los administradores generar reportes detallados sobre el desempeño estudiantil.

El sistema garantizará seguridad, accesibilidad y facilidad de uso, optimizando los procesos académicos dentro de la institución educativa. Además, proporcionará herramientas analíticas para mejorar la toma de decisiones en la gestión del aprendizaje. 

# Restricciones Tecnologicas #

## Backend (Lógica del Sistema) ##
Lenguaje: Python (con Flask o Django) 
Base de Datos: PostgreSQL o MySQL (edición gratuita) 
Autenticación: Flask-Login (Flask) o Django Auth (Django) 
Historial de Accesos: Logging nativo de Python o una tabla específica en la BD.

## Frontend (Interfaz de Usuario) ##
HTML + CSS + JavaScript 
Framework CSS: Tailwind CSS o Bootstrap 
JS Framework (Opcional): React.js con Vite o Vue.js

## Hosting y Despliegue ##
Backend: Render.com (gratis para Flask/Django) o Railway.app.
Base de Datos: ElephantSQL (PostgreSQL gratis) o PlanetScale (MySQL).
Frontend: Vercel o Netlify (React/Vue).

## Herramientas de Desarrollo y Colaboración ##
Control de versiones: Git + GitHub.
Entorno de Desarrollo: VS Code.
Comunicacion: Teams o Discord.

