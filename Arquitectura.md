<h1>Proceso exploratorio y de adquisición de conocimiento de la aplicación</h1>
<p>
    A continuación se listan las arquitecturas de las aplicaciones a probar: 
    <ul>
        <li><a href="https://bit.ly/2HvV6HH">Arquitectura PrestaShop</a></li>
        <li><a href="https://bit.ly/2zs6rEb">Arquitectura GNUCash</a></li>
        <li><a href="https://bit.ly/32eMUUf">Arquitectura Loop Habit Tracker</a></li>
    </ul>
</p>

<h1>Diseño del sistema</h1>
<ul>
    <li><h3>Diagrama Arquitectura de Hardware</h3>
        <img src="https://bit.ly/2OCJLcV">
        <p align="justify">El sistema que se pretende desarrollar para la solicitud de ejecución de pruebas, va a ser una aplicación web, la cual hace uso de una base datos que está alojada en Azure y donde se va a persistir la información de los requerimientos. Así mismo, se va a tener un repositorio para los scripts de pruebas a ejecutar; este último, debe tener conexión con el web server en donde se encuentra alojado el sitio.</p>
        <p align="justify">El web server tendrá una conexión a la colas de RabbitMQ (Una por cada tipo de prueba) en donde enviará el mensaje de la solicitud. Dicho mensaje será accedido por el worker que tiene la responsabilidad de atender las solicitudes del tipo de prueba. Una vez atendido el mensaje, el worker realizará la preparación del ambiente para la posterior ejecución del script de la prueba.</p>
    </li>
    <li>
        <h3>Diagrama Arquitectura de Componentes</h3>
        <img src="https://bit.ly/2kvEVBZ">
        <p align="justify">El proceso inicia cuando se realiza la creación de una solicitud de pruebas a través de una estrategia de pruebas, esta solicitud es asignada a la cola correspondiente al tipo de prueba en donde se espera que el worker obtenga el siguiente mensaje de la cola. Este último, se encarga de tomar la información de la solicitud y ejecuta el script de prueba. Cuando hablamos de la información que se encola en una solicitud, esperamos tener al menos la siguiente información: </p>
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
	<p align="justify">Cada worker que opera tiene asignada una herramienta en la cual se especializa para ejecutar las pruebas. Una vez se ha realizado el proceso de ejecución, la herramienta devolverá la información del resultado de ejecución, y un reporteador se encargará de procesar y presentar los resultados en un archivo formateado y este se almacenará en un historial de ejecuciones para que pueda ser accedido las veces que sean requeridas por el usuario.</p>	
    </li>
    <li>
       <h3>Diagrama Entidad/Relación</h3>
        <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/ER_Diagram.PNG">
    </li>
</ul>