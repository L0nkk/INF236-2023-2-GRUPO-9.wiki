El sefgundo endpoint que se testea es el de registrar una hora, donde se testea que esto se haga correctamente al igual que se prueba que se puedan borrar adecuadamente.

Se utiliza la clase siguiente clase para llevar a cabo las pruebas:

```py
def setUpClass(cls):
        #Se setean las urls de ambos endpoints a testear
        cls.records = "http://localhost:5050/record"
        #y los datos que se van a utilizar
        cls.datos_hora_bien = {
            "rut":"12345678-G",
            "fecha":"2022-11-27",
            "hora":"[11:00]",
            "med":"Sanchez",
            "obs":"Esta mal",
            "name":"Franco brito",
            "tipo":"laboratorio"
        }
        cls.datos_hora_sin_fecha = {
            "rut":"12345678-M",
            "hora":"[11:00]",
            "med":"Sanchez",
            "obs":"Esta mal",
            "name":"Franco brito",
            "tipo":"laboratorio"
        }

```

Corresponden al archivo test_record.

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
	{vertical-align:top;
	white-space:normal;}
.xl66
	{font-weight:700;
	vertical-align:middle;
	white-space:normal;}
.xl67
	{font-weight:700;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Test | Inputs | Salidas | Contexto de ejecución
-- | -- | -- | --
test_registrar_hora_correcta | Se envía una solicitud POST al endpoint de   registro de hora con los datos de una hora válida (datos_hora_bien). | Se espera un código de estado de respuesta   204, indicando que la solicitud fue exitosa y que no hay contenido para   devolver. | Se verifica que la solicitud se haya   realizado correctamente y que la hora se haya registrado en la base de datos.   Se limpian los registros creados en la base de datos después de la prueba.
test_registrar_hora_incorrecta | Se envía una solicitud POST al endpoint de   registro de hora con datos de hora inválidos (datos_hora_sin_fecha). | Se espera un código de estado de respuesta   diferente de 204, indicando un error en la solicitud. | Se verifica que la solicitud no se haya   realizado correctamente debido a datos de hora inválidos. No se esperan   cambios en la base de datos. Se limpian los registros creados en la base de   datos después de la prueba.
test_borrar_hora_bien | Se envía una solicitud POST al endpoint de   registro de hora con los datos de una hora válida (datos_hora_bien), seguido   por una solicitud DELETE al endpoint de registro de hora con el ID del   registro creado. | Se espera un código de estado de respuesta   200, 202 o 204, indicando que la solicitud de eliminación fue exitosa. | Se verifica que la solicitud de eliminación   se haya realizado correctamente y que el registro de la hora se haya borrado   de la base de datos. Se limpian los registros creados en la base de datos   después de la prueba.
test_borrar_hora_mal | Se envía una solicitud DELETE al endpoint de   registro de hora con un ID de hora que no existe en la base de datos. | Se espera un código de estado de respuesta   diferente de 200, 202 o 204, indicando un error en la solicitud de   eliminación. | Se verifica que la solicitud de eliminación   no se haya realizado correctamente debido a un ID de hora inválido o   inexistente. No se esperan cambios en la base de datos.



</body>

</html>
