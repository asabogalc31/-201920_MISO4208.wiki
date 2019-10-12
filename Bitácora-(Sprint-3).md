<h1>29 Septiembre</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 4 horas</span>
<p> A continuación se listan las actividades realizadas en esta semana: </p>
<ul>
    <li>Se realizaron los ajustes solicitados, de acuerdo a la </li>
        <ul>
            <li></li>
            <li></li>
        </ul>
    <li>Se mejoraron los procesos backend de la solución para ser consumidos por el front
<pre><code>{
	"Estrategia_ID": 1,
	"Nombre": "Estrategia 1",
	"Estado": {
		"ID": 1,
		"Nombre": "ABIERTO"
	},
	"Aplicacion": {
		"Aplicacion_ID": 1,
		"Nombre": "CYPRESS",
		"Version": "1.0",
		"Ruta_Aplicacion": "C:\\Program Files\\Crypress",
		"Es_Web": true,
		"Descripcion": "Cypress de prueba"
	},
	"TipoPruebas": [
		{
			"ID": 1,
			"Nombre": "TEST_E2E",
			"Parametros": null,
			"Script": null,
			"Descripcion": null,
			"Estado": null,
			"MQTipoPrueba": {
				"ID": 1,
				"Nombre": null,
				"RouteKey": null,
				"QueueName": null
			}
		}
	]
}</code></pre>
</li>
    <li>Se modificaron los scripts de Cypress para ajustarlos a los requerimientos.</li>
    <li>Se modificaron y agregaron scripts de Calabash para probar las features de configuración y creación de cuentas y subcuentas de GnuCash.</li> 
    <li>Se modificaron y agregaron scripts de Calabash para probar las features de creación y filtrado de hábitos.</li>
<li>Se avanzó en la interfaz gráfica de la solución
<img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/front.PNG">
        <br/></li>
</ul>
<h1>6 Octubre</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 4 horas</span>
<p> A continuación se listan las actividades realizadas en esta semana: </p>
<ul>
    <li>Se crearon los scripts para las pruebas de VRT</li>
        <ul>
            <li></li>
            <li></li>
        </ul>
    <li>Se avanzó en la creación del frontend de la solución para poder subir los archivos de los scripts</li>
    <li>Se crearon los workers para la ejecucíon de las pruebas. Cada uno está configurado con 1 core y .75GB de memoria. 
    </li>
    <li>Se realizaron pruebas de generación de clicks random con Puppeteer, pero nos encontramos con muchos problemas al intentar genera recursividad en el script
<img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/puppeteer.PNG">
        <br/></li>
    <li>Se creó una cuenta de Amazon Web Services para usar el servicio de Device Farm, que allí se ofrece (1000 minutos de pruebas gratis). Se creó un proyecto para las pruebas tanto de GnuCash como de Loop Habit Tracker:
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/device-farm.png">
        <br/>
        Se configuró un test cargando el apk y el script correspondiente (para calabash es la carpeta features comprimida en formato .zip) y eligiendo una pequeña pool de solo dos dispositivos (Samsung Galaxy S6 con Android 6.0 y Pixel 2 con Android 8.0).
        <br/>
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/device-farm-configuration.png">
        <br/>
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/device-farm-pool.png">
        Después de varios intentos con errores de parseo que no eran detectados localmente, se logró que AWS leyera los scripts de Calabash y ejecutara las pruebas
        <br/>
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/device-farm-tests.png">
        <br/>
        Al mirar los resultados de las pruebas se pueden ver los escenarios que fallan junto con screenshots y videos de los dispositivos.
<br/>
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 3/device-farm-video.png">
    </li>
    <li>Se hizo monkey testing sobre las aplicaciones GNUCash y Loop Habit Tracker con 200000 eventos sobre cada una por cerca de 5 horas. De esta forma se encontró un crash en GNUCash (esto se ve con más detalle en la correspondiente sección de esa app)</li>
</ul>