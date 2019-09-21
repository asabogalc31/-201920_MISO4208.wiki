<h1>8 Septiembre</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 4 horas</span>
<p> A continuación se listan las actividades realizadas en esta semana: </p>
<ul>
    <li>Se realizan pruebas de concepto de Visual Studio 2019 como herramienta de desarrollo para la solución.</li>
    <li>Se realizan pruebas de concepto de SQL Server 2017 como herramienta de desarrollo para la base de datos.</li>
    <li>Se realizan ajustes a la arquitectura propuesta para la solución. Se incluyen un dispatcher, el cual se encargará de leer la información de la cola y asignarla a los workers. Así mismo, se establece una relación entre los workers y la base de datos para que estos obtengan la información de los scripts y los datos de insumo de las pruebas.</li>
    <li>Se realiza prueba de concepto con RabbitMQ. En donde el script de Powershell del lado derecho es la Queue de RabitMQ que está escuchando y al lado izquierdo hay un script que realiza el envío de un mensaje a la Queue.
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/RabbitMQConcept.PNG?raw=true">
        <p>A continuación vemos cómo se ve reflejado el mensaje n la consola de administración de RabbitMQ</p>
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/RabbitMQConsole.PNG?raw=true">
    </li>
</ul>
<h1>15 Septiembre</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 4 horas</span>
<p> A continuación se listan las actividades realizadas en esta semana: </p>
<ul>
    <li>Se crean los repositorios de front y back:</li>
        <ul>
            <li><b>Front:</b> Se crea un proyecto en Visual Studio.NET con framework NetCore 2.1 para el Front. En el <a href="https://github.com/jflaverde/VulkanoPruebasAutomatizadas-Front.git">link</a> se encuentra el repositorio de código</li>
            <li><b>Back:</b> Se crea un proyecto en Visual Studio.NET con framework NetCore 2.1 para el Back. En el <a href="https://github.com/jflaverde/VulkanoPruebasAutomatizadas-back.git ">link</a> encuentra el repositorio de código</li>
        </ul>
    <li><b>Docker: </b>Se realizó un intento de crear un Docker por cada proyecto, sin embargo, por el tiempo que tenemos disponible no pudimos completar la prueba de concepto.</li>
    <li>Se toma la decisión de realizar la conexión directa con Azure App Web, se crean los dos proyectos y el resultado es el siguiente: 
        <ul>
            <li>En el back: <br><img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/Back1.PNG?raw=true"></li>
            <li>En el front: <br><img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/Front1.PNG?raw=true"></li>
        </ul>    
        <p>Se realiza una configuración inicial indicando los datos de conexión con Azure.<br><img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/ConnectionAzure.PNG?raw=true"><br>
Después aparece la siguiente ventana, donde se selecciona la opción existente 
    <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/AzureDestination.PNG?raw=true"><br>
Después de realizar el LOGIN, los dos servicios creados en AZURE para el back y el Front aparecen disponibles para su despliegue 
    <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/AppService.PNG?raw=true">
    <br>
Se crean 2 servicios APP Services en Azure: Uno para el front y otro para el back
        <img src ="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Bitacora/Sprint 2/AppService2.PNG?raw=true"> 
    </p>
    </li>
</ul>
<h1>20 Septiembre</h1>
<ul>
    <li>Se desarrollaron los scripts de pruebas con Cypress para probar la aplicación de Prestashop. Se detectó que Cypress no soporta código Javascript dentro de él mismo, esto ayudó a realizar los eventos de mil clics en la aplicación de forma recursiva.</li>
    <li>Se desarrollaron scripts de pruebas BDD para las aplicaciones GNUCash y Loop Habit Tracker. No se pudieron usar los emuladores de Android Studio a la hora de ejecutar Calabash pues aparecía el error "INSTALL_FAILED_NO_MATCHING_ABIS: Failed to extract native libraries". Se decidió usar un dispositivo físico y usar los programas Vysor, ApowerMirror y scrcpy (este se usa en terminal) para ver los resultados en pantalla, sin embargo estos entraban en conflicto con calabash, pues al igual que este, usan ADB lo que provoca el error "ADB server didn't ACK" que resulta de usar varias instancias de ADB al tiempo sobre el mismo dispositivo. Finalmente se usó el programa AirDroid que no provocó ningún conflicto. También se identificó el comando para la ejecución de monkey testing para las aplicaciones de GNUCash y Loop Habit Tracker como prueba de concepto.
<br/>
<br/>
<img src="http://g.recordit.co/DqH4Y4ivlV.gif">
<br/>
<br/>
<img src="http://g.recordit.co/7mTmIKKOXg.gif">
</li>


    <li>Se reestructuró la arquitectura de la solución, se incorpora un monitor que tiene la responsabilidad de consultar la base de datos e identificar que procesos están en cola, en caso tal que el balanceador presente alguna caída y la información de esta se pierda, el monitor restaura la información.</li>
    <li>Se traslada la prueba de concepto del balanceador de cargas a un proyecto en C# para avanzar en la implementación. Inicialmente, se realiza la creación de una cola y la creación de un mensaje de prueba.</li>
</ul>