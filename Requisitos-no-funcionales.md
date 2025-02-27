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


Categoría | ID | Requisito No Funcional
-- | -- | --
Seguridad | 1 | El sistema debe requerir   autenticación y autorización para que solo profesores, estudiantes y   administradores accedan a las funciones correspondientes.
  | 2 | Los datos de calificaciones y   cuentas de los usuarios deben almacenarse encriptados.
  | 3 | El sistema debe protegerse contra   ataques comunes como inyección SQL.
Escalabilidad | 4 | El sistema debe ser capaz de   manejar hasta 300 usuarios simultáneos sin degradación del rendimiento.
  | 5 | La arquitectura del sistema debe   permitir agregar nuevas funcionalidades o módulos sin alterar   significativamente el diseño existente.
Rendimiento | 6 | Las consultas de notas por parte   de los estudiantes no deben exceder los 2 segundos en promedio, incluso   durante picos de tráfico.
  | 7 | Los informes generados por los   administradores deben completarse en menos de 5 segundos para conjuntos de   datos de hasta 1 millón de registros.
Disponibilidad | 8 | El sistema debe garantizar una   disponibilidad del 99.9% al año, con un tiempo de inactividad planificado de   no más de 3 horas al mes para mantenimiento.
  | 9 | Soporte para recuperación en caso   de fallos, con un tiempo máximo de recuperación de 1 hora.
Usabilidad | 10 | La interfaz debe ser intuitiva y   fácil de usar tanto para profesores como para estudiantes y administradores.
  | 11 | El sistema debe ser compatible con   dispositivos móviles y navegadores web modernos.
Compatibilidad | 12 | El sistema debe ser   multiplataforma, compatible con navegadores como Chrome, Firefox, Edge y   Safari.
  | 13 | Compatible con dispositivos   móviles, tabletas y ordenadores de escritorio.
  | 14 | La API debe seguir los estándares   REST para facilitar las integraciones con otros sistemas.
Mantenimiento | 15 | El código fuente del sistema debe   estar documentado para facilitar futuras modificaciones.
  | 16 | El sistema debe estar estructurado   en módulos independientes para que los cambios en una funcionalidad no   afecten a los demás.
Portabilidad | 17 | El sistema debe ser capaz de   migrar a diferentes proveedores de nube como AWS, Azure o Google Cloud sin   modificaciones significativas.



</body>

</html>
