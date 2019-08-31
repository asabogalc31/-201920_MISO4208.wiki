<ul>
<li><h2>Loop Habit Tracker</h2>
      <table>
          <tr>
            <td><b>Código</b></td>
            <td><b>Descripción</b></td>
          </tr>
          <tr>
            <td>HU1</td>
            <td>Como usuario de la aplicación, quiero que esta tenga un modo nocturno, para tener una experiencia más amigable con mi visión </td>
          </tr>
          <tr>
            <td>HU2</td>
            <td>Como usuario de la aplicación, quiero poder crear un hábito para iniciar el proceso de seguimiento sobre el mismo</td>
          </tr>
          <tr>
            <td>HU3</td>
            <td>Como usuario de la aplicación, quiero marcar el día de un hábito como hecho, para poder registrar que he cumplido con mi objetivo personal de convertir una acción concreta en algo rutinario</td>
          </tr>
          <tr>
            <td>HU4</td>
            <td>Como usuario de la aplicación, quiero consultar las estadísticas de un hábito,  para poder hacer seguimiento del mismo</td>
          </tr>
          <tr>
            <td>HU5</td>
            <td>Como usuario de la aplicación, quiero comprobar el estado del motor estadístico, para comprobar que está funcionando correctamente </td>
          </tr>
          <tr>
            <td>HU6</td>
            <td>Como usuario de la aplicación, quiero editar un hábito, para poder cambiar mi objetivo en caso de considerarlo necesario </td>
          </tr>
          <tr>
            <td>HU7</td>
            <td>Como usuario de la aplicación, quiero exportar información de un hábito, para tener la información disponible en otros dispositivos </td>
          </tr>
      </table>
    </li>
    <li><h2>Arquitectura de la aplicación</h2>
<p align="justify">La arquitectura recomendada por Google es la siguiente:</p>
    <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/GNUCash/Arq1.PNG?raw=true">

<p align="justify">Básicamente la arquitectura de la aplicación GnuCash es la que se ve en la imagen siguiente. Hay una capa de UI constituida por fragments y activities y otra constituida por el modelo y una base de datos local SQLite (no hay conexión a una base de datos remota).</p>
    <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/GNUCash/Arq2.PNG?raw=true">
    <p align="justify">La arquitectura no desacopla de forma apropiada las capas de UI y Model según lo recomendado por Google. En el código se puede ver cómo, aunque se implementan adapters que se encargan de las operaciones sobre la base de datos SQLite, no existe un módulo repositorio que se encargue de administrar las fuentes de datos, en caso de que más adelante se requiera implementar una base de datos remota o se desee cambiar el motor de base de datos local</p>
    </li>
    <li><h2>Flujo de navegación</h2>
         <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/Loop Habit Tracker/Grafo.png?raw=true">
    </li>
    <li><h2>Estructura de carpetas</h2>
        <img src="https://github.com/asabogalc31/-201920_MISO4208/blob/master/Images/Arquitectura/Loop Habit Tracker/Estructura carpetas.PNG?raw=true">
        <p><strong>Exploración de las carpetas</strong>
<p>La aplicación está dividida en 4 módulos:</p>
            <ul>
                <li>Android-base</li>
                <li>Android-pickers</li>
                <li>unhabits-android</li>
                <li>unhabits-core</li>
            </ul>
<p>Todos los módulos tienen algunos archivos en Java y otros en Kotlin. Cada módulo tiene la estructura típica de un proyecto Android con su archivo manifest, los archivos de código fuente, los archivos assets (carpetas assets, res). La carpeta de test unitarios se encuentra en el módulo unhabits-core</p>

        </p>
    </li>
    <li><h2>Información adicional</h2>
         <ul>
            <li><b>Versión actual:</b> 1.7.10</li>
            <li><b>Versión de Android:</b> 4.0.3 y versiones posteriores</li>
            <li><b>Última actualización:</b> 15 de julio de 2019</li>
         </ul>
    </li>
</ul>