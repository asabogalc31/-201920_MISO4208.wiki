<h1>18 Agosto</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 8 horas</span>
<h3>Descripción de las aplicaciones seleccionadas</h3>

<p>
    Después de revisar el listado de aplicaciones sugeridas, el equipo decidió seleccionar las siguientes aplicaciones:
    <ul>
   <img src="https://img.icons8.com/offices/16/000000/security-checked.png"><span> Prestashop-> </span> <a href= "https://github.com/PrestaShop/PrestaShop.git">https://github.com/PrestaShop/PrestaShop.git</a>
<br>
    <img src="https://img.icons8.com/offices/16/000000/security-checked.png"><span> GNU cash-> <a href="https://github.com/codinguser/gnucash-android">https://github.com/codinguser/gnucash-android</a></span>
    <br>
    <img src="https://img.icons8.com/offices/16/000000/security-checked.png"><span> Loop Habit Tracke-> <a href="https://github.com/iSoron/uhabits">https://github.com/iSoron/uhabits</a></span>
</p>
    </ul>

<p align="justify">A continuación se realiza una breve descripción de cada una de ellas:</p>

<ul>
<li><h3>Prestashop</h3>
    <p align="justify">PrestaShop es una aplicación web de comercio electrónico de código abierto, comprometida a proporcionar la mejor experiencia de carrito de compras tanto para comerciantes como para clientes. Está escrito en PHP, es altamente personalizable, admite todos los principales servicios de pago, está traducido a muchos idiomas y está localizado para muchos países, tiene un diseño totalmente receptivo (tanto en la oficina como en la oficina administrativa), etc.</p>
</li>

<li><h3>GNU cash</h3>
    <p align="justify">
    GnuCash Android es una aplicación complementaria de seguimiento de gastos para GnuCash (computadora de escritorio) diseñada para Android. Le permite registrar transacciones sobre la marcha y luego importar los datos a GnuCash para el escritorio. La aplicación es compatible con Android 4.4 KitKat (nivel de API 19) y superior.

<b>El back está desarrollado en:</b> Java
<br>
<b>El Front está desarrollado en:</b> Java

Buscar en play Store como GNU Cash
    </p>
</li>

<li><h3>Loop Habit Tracke</h3>
    <p align="justify">
Loop es una aplicación móvil que ayuda al usuario a crear y mantener buenos hábitos, permitiéndole alcanzar sus objetivos a largo plazo. Los gráficos y estadísticas detallados le muestran cómo sus hábitos mejoraron con el tiempo.
<br><br>
<b>El Back está desarrollado en:</b> Node.js
<br>
<b>El Front está desarrollado en:</b> Kotlin 

Buscar en play Store como Loop Analizador de Hábitos


Contexto de ejecución de pruebas

Se asigna un equipo de 4 desarrolladores para la ejecución de pruebas, un repositorio de Github dado que los 4 tenemos conocimiento del manejo de dicha herramienta.

</p>
</li>

</ul>
    <h3>Inconvenientes<h3>
<p align="justify">
    <ul>
    <img src="https://img.icons8.com/offices/16/000000/warning-shield.png"><span> La aplicación HomeTap User Android no se encuentra disponible. Al abrir el link <a href"https://github.com/js-acevedo10/HomeTap-User-Android">HomeTap-User-Android</a> se visualiza error 404.</span>
<br>
     <img src="https://img.icons8.com/offices/16/000000/warning-shield.png"><span> Con la aplicación  <a href"https://github.com/mantisbt/mantisbt">Mantisbt </a>tuvimos problemas de instalación, debido a inconvenientes con los archivos de instalación y la base de datos. Debido a esto cambiamos de aplicación web.</span>
    </ul>
</p>

***
<h1>25 Agosto</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 8 horas</span>
<h3>Descripción de las aplicaciones seleccionadas</h3>

<p>A continuación se realiza una breve descripción de cada una de ellas:</p>

<ul>
<li><h3>Estrategia de pruebas</h3>
    <p>Se definió la estrategia de pruebas para los aplicativos seleccionados (PrestaShop, GNUCash, Loop Habit Tracke).</p>
	<p>En el siguiente link encontrará el documento asociado a la estrategia de pruebas: </p>
	<a href="https://bit.ly/2ZmgWrf">Documento estrategia de pruebas</a>
</li>

<li><h3>Documento inicial de la arquitectura</h3>
    <p align="justify">Se definió un modelo inicial de arquitectura con el fin de dar solución al requerimiento planteado de pruebas para las aplicaciones.</p>
	<p>En el siguiente link encontrará el documento asociado a la arquitectura: </p>
	<a href="https://bit.ly/2ziWokC">Documento de Arquitectura</a>

    
</li>

</ul>
    <h3>Inconvenientes<h3>
<p>
 Ningún inconveniente presentado durante esta semana.
<p>

***
<h1>30 de Agosto</h1>
<span><b><u>Tiempo invertido por integrante:</u></b> 8 horas</span><br/>
<p>Se realizaron modificaciones a los modelos propuestos</p>
<ul>
    <li>Ajuste del modelo de componentes de la aplicación a desarrollar. <a href="https://bit.ly/2ziWokC">Documento de Arquitectura</a></li>
    <li>Se adicionaron los modelos de navegación (grafos) de las aplicaciones a probar.</li>
    <li>En el diagrama de arquitectura de componentes de la aplicación que vamos a desarrollar, se establecieron las siguientes mejoras:
    <ul>
        <li>Se agrega un componente que agrupa los contenedores de las aplicaciones</li>
        <li>Se agrega un componente para los scripts, lo que permitirá que el script sea ejecutado con una herramienta para probar una aplicación. A su vez, el script tiene acceso a la base de datos para obtener el origen de datos de las pruebas.</li>
        <li>En la base de datos también estará persistida la ruta del reporte generado.</li>
    <ul>
    </li>
</ul>
<h3>Inconvenientes<h3>
<p>
 Ningún inconveniente presentado durante esta semana.
<p>