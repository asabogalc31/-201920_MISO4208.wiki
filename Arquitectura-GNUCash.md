<ul>
<li><h2>Historias de usuario</h2>
      <table>
          <tr>
            <td><b>Código</b></td>
            <td><b>Descripción</b></td>
          </tr>
          <tr>
            <td>HU1</td>
            <td>Como usuario quiero configurar la aplicación para que se ajuste a mis necesidades.</td>
          </tr>
          <tr>
            <td>HU2</td>
            <td>Como usuario quiero poder agregar montos a la lista de bienes para calcular el total de mis productos.</td>
          </tr>
          <tr>
            <td>HU3</td>
            <td>Como usuario quiero poder agregar montos para los saldos de apertura de capital de inversión.</td>
          </tr>
          <tr>
            <td>HU4</td>
            <td>Como usuario quiero poder agregar montos a la lista de gastos para calcular el total de los mismos.</td>
          </tr>
      </table>
    </li>
    <li><h2>Arquitectura de la aplicación</h2>
    <p align="justify">La arquitectura recomendada por Google es la siguiente:</p>
    <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/GNUCash/Arq1.PNG?raw=true">

<p align="justify">Básicamente la arquitectura de la aplicación GnuCash es la que se ve en la imagen siguiente. Hay una capa de UI constituida por fragments y activities y otra constituida por el modelo y una base de datos local SQLite (no hay conexión a una base de datos remota).</p>
    <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/GNUCash/Arq2.PNG?raw=true">
    <p align="justify">La arquitectura no desacopla de forma apropiada las capas de UI y Model según lo recomendado por Google. En el código se puede ver cómo, aunque se implementan adapters que se encargan de las operaciones sobre la base de datos SQLite, no existe un módulo repositorio que se encargue de administrar las fuentes de datos, en caso de que más adelante se requiera implementar una base de datos remota o se desee cambiar el motor de base de datos local
    </p>
    </li>
    <li><h2>Flujo de navegación</h2>
         <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/GNUCash/grafo.png">
    </li>
    <li><h2>Estructura de carpetas</h2>
        <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/GNUCash/Estructura.png">
        <p><strong>Exploración de las carpetas</strong>
<p> El proyecto (desarrollado en Java)  tiene la estructura típica de un proyecto Android : </p>
            <ul>
                <li>Carpeta manifest con los elementos de configuración de la app (versión de android, nombre de la app, icono launcher...)</li>
                <li>Una carpeta java que es la carpeta principal con el código fuente de la app, con directorios para la UI, el modelo, la base de datos, una carpeta utils...</li>
                <li>Una carpeta con los tests unitarios de la app</li>
                <li>Una carpeta para UI testing</li>
                <li>Carpetas de assets (res, resources)</li>
                <li>Scripts de gradle</li>
            </ul>
        </p>
    </li>
    <li><h2>Información adicional</h2>
         <ul>
            <li><b>Versión actual:</b> 2.4.0</li>
            <li><b>Versión de Android:</b> Android 4.4 KitKat (API 19) y superior</li>
            <li><b>Última actualización:</b> 15 Jun 2018</li>
         </ul>
    </li>
</ul>