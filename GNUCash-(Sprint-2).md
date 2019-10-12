<ul>
    <li><h2>Descripción</h2>
       <p align="justify">
          GnuCash Android es una aplicación complementaria de seguimiento de gastos para GnuCash (computadora de escritorio) diseñada para Android. Le permite registrar transacciones sobre la marcha y luego importar los datos a GnuCash para el escritorio. La aplicación es compatible con Android 4.4 KitKat (nivel de API 19) y superior. 
       </p>
    </li>
    <li><h2>Contexto de ejecución</h2>
        <ul>
            <li><h3>Presupuesto de pruebas</h3>
                <ul>
                    <li>1 máquina en Azure con base de datos Sql Server.</li>
                    <li>45.3 horas por cada integrante del equipo</li>
                </ul>
            </li>
            <li><h3>Tiempo disponible para pruebas</h3>
              <p align="justify">
                 15.1 horas equivalentes al 125.83% del tiempo total disponible (12 horas) por persona, para el desarrollo de las pruebas de esta aplicación en el Sprint 1. 
              </p>
            </li>
            <li><h3>¿Cobertura o densidad de defectos?</h3>
              <p align="justify">
                 Para el Sprint 2 el equipo tiene como enfoque la realización de las pruebas semi automáticas para realizar la detección de defectos sobre la aplicación.
              </p>
            </li>
            <li><h3>Enfoque</h3>
              <p align="justify">
                 Dado que el producto ya existe, el equipo se va a enfocar en la detección de defectos de la aplicación a probar. Por lo anterior, para el Sprint 2 el equipo va a tener un enfoque funcional en las pruebas del producto.
              </p>
            </li>
            <li><h3>Contexto de uso</h3>
              <p align="justify">
                  La aplicación está dirigida a pequeños negocios y a personas que desean llevar control de sus finanzas. El usuario puede usar cuentas que salen por defecto, para distintos rubros
              </p>
            </li>
        </ul>
    </li>
    <li><h2>Objetivos del proceso de pruebas</h2>
        <ul>
            <li>Detectar defectos del producto a través de la realización de monkey testing y BDD.</li>
        </ul>
    </li>
    <li><h2>Vesrion software de pruebas</h2>
        <ul>
            <li>Calabash-android 0.9.12</li>
        </ul>
    </li>
    <li><h2>Funcionalidades a probar</h2>
        <p> Para las siguientes funcionalidades, se va a realizar el desarrollo de pruebas de tipo BDD usando Calabash
        </p>
        <ul>
            <li>Configurar cuenta</li>
            <li>Agregar montos a la lista de bienes por defecto (efectivo, cuenta corriente, cuenta de ahorros)</li>
        </ul>
        <p> Las posibles acciones aleatorias a realizar en la aplicación se van a probar a través de monkey testing, haciendo uso de ADB.</p>
    </li>
    <li><h2>Tipos y niveles de pruebas</h2>
        <ul>
            <li><b>Tipo de prueba:</b> BDD y monkey testing</li>
            <li><b>Nivel de prueba:</b> Pruebas de sistema</li>
        </ul>
    </li>
</ul>
