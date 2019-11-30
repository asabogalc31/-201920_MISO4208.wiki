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
        <img src="https://bit.ly/2Dx0Luy">
        <p align="justify">El sistema que se pretende desarrollar para la solicitud de ejecución de pruebas, va a ser una aplicación web, la cual hace uso de una base datos que está alojada en Azure y donde se va a persistir la información de los requerimientos. Así mismo, se va a tener un repositorio para los scripts de pruebas a ejecutar; este último, debe tener conexión con el web server en donde se encuentra alojado el sitio.</p>
        <p align="justify">El web server tendrá una conexión a un monitor que se encargará de enviar a una cola de peticiones, los requerimientos de ejecución de pruebas que se soliciten. De igual manera, se establece una conexión entre la cola y un dispatcher que se encargará de desplegar las instancias donde se realizarán las pruebas.</p>
    </li>
    <li>
        <h3>Diagrama Arquitectura de Componentes</h3>
        <img src="https://bit.ly/2kvEVBZ">
        <p align="justify">El proceso inicia cuando se realiza la creación de una solicitud de pruebas, esta solicitud ingresa a un monitor de la cola en donde espera la consulta por parte del dispatcher. Este último, se encarga de tomar la información de la solicitud y asigna la tarea a un worker especializado en la ejecución de dicho tipo de prueba. Cuando hablamos de la información que se encola en una solicitud, esperamos tener al menos la siguiente información: el tipo de prueba, la ubicación del script y el nombre de la herramienta con la que se va a ejecutar el script. </p>
	<p align="justify">Cada worker que opera tiene asignada una herramienta en la cual se especializa para ejecutar las pruebas. Una vez se ha realizado el proceso de ejecución, la herramienta devolverá la información del resultado de ejecución, y un reporteador se encargará de procesar y presentar los resultados en un archivo formateado y este se almacenará en un repositorio de documentos para ser accedido las veces que sean requeridas por el usuario.</p>	
    </li>
    <li>
       <h3>Diagrama Entidad/Relación</h3>
        <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/ER_Diagram.PNG">
    </li>
</ul>