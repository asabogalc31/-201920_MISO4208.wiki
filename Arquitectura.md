<h1>Proceso exploratorio y de adquisición de conocimiento de la aplicación</h1>
<ul>
        <li><h3>PrestaShop</h3>
      <table>
          <tr>
            <td><b>Código</b></td>
            <td><b>Descripción</b></td>
          </tr>
          <tr>
            <td>HU1:</td>
            <td>Como administrador de la página quiero crear un articulo con su descripción, para que esta se vea publicada en el menú del cliente y este pueda comprar el articulo</td>
          </tr>
          <tr>
            <td>HU2:</td>
            <td>Cómo usuario comprador quiero ver el listado de los articulos que se venden en el sistema PrestaShop, para poder elegir el articulo que quiero comprar.</td>
          </tr>
          <tr>
            <td>HU3:</td>
            <td>Cómo administrador quiero poder agregar inventario de un articulo, para que este se muestre en el listado de articulos del comprador como disponible.</td>
          </tr>
          <tr>
            <td>HU4:</td>
            <td>Cómo administrador quiero poder agregar los métodos de envío que les puedo ofrecer a mis compradores, para que el comprador pueda elegir el que mejor se acomode a sus necesidades</td>
          </tr>
          <tr>
            <td>HU5:</td>
            <td>Cómo usuario quiero poder mi carrito de compras con los articulos que he seleccionado de la lista de articulos, para conocer la descripción de los articulos que voy a comprar y su respectivo precio</td>
          </tr>
		  <tr>
            <td>HU6:</td>
            <td>Cómo administrador quiero poder categorizar los articulos que voy a vender, para poderlos agrupar y que el comprador pueda consultarlos según su categoría</td>
          </tr>
      </table>      
    </li>
    <li><h3>GNUCash</h3>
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
    <li><h3>Loop Habit Tracker</h3>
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
</ul>

<h1>Diseño del sistema</h1>
<ul>
    <li><h3>Diagrama Arquitectura de Hardware</h3>
        <img src="https://www.lucidchart.com/publicSegments/view/527b6b3d-d0f9-44a8-bc87-48565bf9918f/image.png">
        <p align="justify">El sistema que se pretende desarrollar para la solicitud de ejecución de pruebas, va a ser una aplicación web, la cual hace uso de una base datos en donde se va a persistir la información de los requerimientos. Así mismo, se va a tener un repositorio para los scripts de pruebas a ejecutar; este último, debe taener conexión con el web server en donde se encuentra alojado el sitio.</p>
        <p align="justify">El web server tendrá una conexión a una cola de peticiones, donde llegarán los requerimientos de ejecución de pruebas. De igual manera, se establece una conexión entre la cola y un servicio que se encargará de desplegar las instancias donde se realizarán las pruebas.</p>
    </li>
    <li>
        <h3>Diagrama Arquitectura de Componentes</h3>
        <img src="https://www.lucidchart.com/publicSegments/view/b4e61fc7-6102-42b6-8f7f-96a5717e81f5/image.png">
        <p align="justify">El proceso inicia cuando se realiza la creación de una solicitud de pruebas, esta solicitud ingresa a la cola en donde espera la consulta por parte del worker principal. Este último, se encarga de tomar la información de la solicitud y asigna la tarea a un worker especializado en la ejecución de dicho tipo de prueba. Cuando hablamos de la información que se encola en una solicitud, esperamos tener al menos la siguiente información: el tipo de prueba, la ubicación del script y el nombre de la herramienta con la que se va a ejecutar el script. </p>
	<p align="justify">Cada worker que opera tiene asignada una herramienta en la cual se especializa para ejecutar las pruebas. Una vez se ha realizado el proceso de ejecución, la herramienta devolverá la información del resultado de ejecución, y un reporteador se encargará de procesar y presentar los resultados en un archivo formateado y este se almacenará en un repositorio de documentos para ser accedido las veces que sean requeridas por el usuario.</p>	
    </li>
</ul>