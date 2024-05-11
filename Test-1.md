El primer endpoint que se testea es el de crear paciente, donde se testea que esto se haga correctamente al igual que se prueba que se puedan buscar adecuadamente.

Se utiliza la clase siguiente clase para llevar a cabo las pruebas:

```py
def setUpClass(cls):
        #Se setean las urls de ambos endpoints a testear
        cls.pacientes = "http://localhost:5050/pacientes"
        #y los datos que se van a utilizar para caso creacion
        cls.datos_paciente_bien = {
            "rut":"12345678-G",
            "name":"pepe",
            "createdAt": str(datetime.datetime.now())
        }
        cls.datos_paciente_sin_nombre = {
            "rut": "12345678-M",
            "createdAt":str(datetime.datetime.now())
        }

        #datos para caso busqueda
        paciente_a_buscar = {
            "rut":"12345678-B",
            "name":"Buscao",
            "createdAt": str(datetime.datetime.now())
        }
        requests.post("http://localhost:5050/pacientes", json=paciente_a_buscar)
```

Corresponden al archivo test_pacientes.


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
test_crear_paciente_correcto | Se envía una solicitud POST al   endpoint de creación de pacientes con los datos de un paciente válido   (datos_paciente_bien). | Se espera un código de estado de   respuesta 204, indicando que la solicitud fue exitosa y que no hay contenido   para devolver. | Se verifica que la solicitud se haya   realizado correctamente y que el paciente se haya creado en la base de datos.   Se limpian los registros creados en la base de datos después de la prueba.
test_buscar_paciente_correcto | Se envía una solicitud GET al endpoint de   búsqueda de pacientes con el ID de un paciente existente ('12345678-B'). | Se espera que el contenido de la respuesta no   sea igual a 'Not found', lo que indica que se encontró el paciente. Lo que se esperaría serían los atributos del paciente según su rut. | Se verifica que se haya encontrado el   paciente en la base de datos. No se esperan cambios en la base de datos. Se   limpian los registros creados en la base de datos después de la prueba.
test_buscar_paciente_incorrecto | Se envía una solicitud GET al endpoint de   búsqueda de pacientes con un ID de paciente que no existe   ('12345678-NOEXISTO'). | Se espera que el contenido de la respuesta   sea igual a 'Not found', lo que indica que el paciente no se encontró. | Se verifica que no se haya encontrado el   paciente en la base de datos. No se esperan cambios en la base de datos. Se   limpian los registros creados en la base de datos después de la prueba.



</body>

</html>


Cada prueba envía una solicitud al servidor y verifica la respuesta esperada, asegurando que la aplicación se comporte correctamente. Además, se realiza limpieza después de cada prueba para asegurarse de que el entorno de prueba esté limpio y listo para la próxima ejecución.




