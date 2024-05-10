Las clase utilizada para las pruebas es:
`cls.datos_hora_bien = {`
            `"rut":"12345678-G",`
            `"fecha":"2022-11-27",`
            `"hora":"[11:00]",`
            `"med":"Sanchez",`
            `"obs":"Esta mal",`
            `"name":"Franco brito",`
            `"tipo":"laboratorio"`
        `}`
        `cls.datos_hora_sin_fecha = {`
            `"rut":"12345678-M",`
            `"hora":"[11:00]",`
            `"med":"Sanchez",`
            `"obs":"Esta mal",`
            `"name":"Franco brito",`
            `"tipo":"laboratorio"`
        `}`
Se utilizó solo una clase debido a que no puedo buscar un paciente si no he pedido la hora primero.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/frand/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/frand/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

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
	{vertical-align:top;
	white-space:normal;}
.xl66
	{font-weight:700;
	vertical-align:middle;
	white-space:normal;}
.xl67
	{font-weight:700;}
-->

</head>

<body link="#467886" vlink="#96607D">


Test | Inputs | Salidas | Contexto de ejecución
-- | -- | -- | --
test_registrar_hora_correcta | Se envía una solicitud POST al endpoint de   registro de hora con los datos de hora correctos (datos_hora_bien). | Se espera un código de estado de respuesta   204, que indica que la solicitud fue exitosa y no hay contenido para   devolver. | Se verifica que la solicitud se haya   realizado correctamente y que el registro de la hora se haya creado en la   base de datos. Se borraran los registros creados en la base de datos después   de la prueba.
test_registrar_hora_incorrecta | Se envía una solicitud POST al endpoint de   registro de hora con datos de hora incompletos (datos_hora_sin_fecha). | Se espera un código de estado de respuesta   diferente de 204, indicando un error en la solicitud. | Se verifica que la solicitud no se haya   realizado correctamente debido a datos de hora incompletos. No se esperan   cambios en la base de datos. Se limpian los registros creados en la base de   datos después de la prueba.
test_buscar_paciente_correcto | Se envía una solicitud GET al endpoint de   búsqueda de paciente con el ID de un paciente existente ('12345678-G'). | Se espera que el contenido de la respuesta no   sea igual a 'Not found', lo que indica que se encontró el paciente. | Se verifica que se haya encontrado el   paciente en la base de datos. No se esperan cambios en la base de datos. Se   borraran los registros creados en la base de datos después de la prueba.
test_buscar_paciente_incorrecto | Se envía una solicitud GET al endpoint de   búsqueda de paciente con un ID de paciente que no existe ('12345678-M'). | Se espera que el contenido de la respuesta   sea igual a 'Not found', lo que indica que el paciente no se encontró. | Se verifica que no se haya encontrado el   paciente en la base de datos. No se esperan cambios en la base de datos. Se   limpian los registros creados en la base de datos después de la prueba.



</body>

</html>
