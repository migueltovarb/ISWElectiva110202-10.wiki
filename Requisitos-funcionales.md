<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Zero100/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Zero100/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
.xl67
	{font-weight:700;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Categoría | ID | Requisito Funcional
-- | -- | --
Gestión de Usuarios | 1 | Permitir el registro y autenticación de usuarios (profesores, estudiantes y administradores).
  | 2 | Asignar roles y permisos según el tipo de usuario.
  | 3 | Permitir la recuperación de contraseña mediante correo electrónico.
  | 4 | Implementar autenticación multifactor (MFA) para administradores.
Gestión de Estudiantes | 5 | Registrar y actualizar la información de los estudiantes (nombre, identificación, curso, etc.).
  | 6 | Asociar estudiantes con cursos y asignaturas.
  | 7 | Permitir que los estudiantes consulten su información académica y personal.
Gestión de Profesores | 8 | Registrar y actualizar la información de los profesores.
  | 9 | Asignar profesores a cursos y asignaturas.
  | 10 | Permitir a los profesores consultar información académica de sus estudiantes.
Gestión de Asignaturas y Cursos | 11 | Crear y administrar asignaturas.
  | 12 | Asignar estudiantes y profesores a asignaturas específicas.
  | 13 | Definir criterios de evaluación (parciales, exámenes, trabajos, etc.).
  | 14 | Permitir la modificación de criterios de evaluación durante el período académico.
Registro y Gestión de Notas | 15 | Permitir a los profesores ingresar calificaciones para cada estudiante en sus asignaturas.
  | 16 | Editar o eliminar calificaciones registradas.
  | 17 | Calcular automáticamente promedios de notas por asignatura y período académico.
  | 18 | Garantizar que solo los profesores asignados a un curso puedan modificar las notas de sus estudiantes.
Consulta de Notas por los Estudiantes | 19 | Permitir que los estudiantes consulten sus calificaciones por materia y período.
  | 20 | Mostrar el estado académico del estudiante (aprobado, reprobado, en riesgo).
Generación de Reportes | 21 | Generar reportes individuales de rendimiento académico por estudiante.
  | 22 | Generar reportes generales por curso, asignatura y período académico.
  | 23 | Generar reportes gráficos de rendimiento académico (barras, líneas, tendencias).
  | 24 | Exportar reportes en formatos como PDF y Excel.
  | 25 | Optimizar la generación de reportes para que se complete en menos de 5 segundos con hasta 1 millón de registros.
Notificaciones y Alertas | 26 | Enviar notificaciones a los estudiantes cuando se actualicen sus calificaciones.
  | 27 | Alertar a los profesores sobre plazos para registrar notas.
  | 28 | Notificar a los administradores sobre estudiantes en riesgo académico.
  | 29 | Permitir que los estudiantes configuren preferencias para recibir notificaciones.
Seguridad y Control de Acceso | 30 | Asegurar que solo los profesores puedan modificar notas de sus estudiantes.
  | 31 | Garantizar que los estudiantes solo puedan visualizar sus propias calificaciones.
  | 32 | Implementar cifrado de datos para las calificaciones y cuentas de usuario.
  | 33 | Proteger el sistema contra ataques comunes como inyección SQL y XSS.
Escalabilidad y Rendimiento | 34 | Soportar hasta 300 usuarios simultáneos sin degradación del rendimiento.
  | 35 | Asegurar que las consultas de notas no superen los 2 segundos de respuesta.
  | 36 | Garantizar una disponibilidad del 99.9% con un tiempo máximo de inactividad de 3 horas al mes.
Compatibilidad e Integración | 37 | Garantizar la compatibilidad con Chrome, Firefox, Edge y Safari.
  | 38 | Permitir el acceso desde dispositivos móviles, tabletas y computadoras.
  | 39 | Implementar una API REST para facilitar la integración con otros sistemas.
  | 40 | Soportar importación/exportación de datos desde otros sistemas mediante APIs.
Mantenimiento | 41 | Estructurar el sistema en módulos independientes para facilitar su mantenimiento.
  | 42 | Documentar el código fuente y la API para futuras modificaciones.

</body>

</html>

