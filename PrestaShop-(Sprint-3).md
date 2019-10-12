<ul>
    <li><h2>Descripción</h2>
       <p align="justify">
          PrestaShop es una aplicación web de comercio electrónico de código abierto, comprometida a proporcionar la mejor experiencia de carrito de compras tanto para comerciantes como para clientes. Está escrito en PHP, es altamente personalizable, admite todos los principales servicios de pago, está traducido a muchos idiomas y está localizado para muchos países, tiene un diseño totalmente receptivo,etc. 
       </p>
    </li>
    <li><h2>Contexto de ejecución</h2>
        <ul>
            <li><h3>Presupuesto de pruebas</h3>
                <ul>
                    <li>2 Maquinas virtuales</li>
                    <li>45.3 horas por dos integrantes del grupo</li>
                </ul>
            </li>
            <li><h3>Tiempo disponible para pruebas</h3>
              <p align="justify">
                 15.1 horas equivalentes al 125.83% del tiempo total disponible (12 horas) por persona, para el desarrollo de las pruebas de esta aplicación en el Sprint 1.
              </p>
            </li>
            <li><h3>¿Cobertura o densidad de defectos?</h3>
              <p align="justify">
                 Para el Sprint 3 el equipo tiene como enfoque la realización de las pruebas semi automáticas para realizar la detección de defectos y cambios sobre la aplicación.
              </p>
            </li>
            <li><h3>Enfoque</h3>
              <p align="justify">
                 Dado que el producto ya existe, el equipo se va a enfocar en la detección de defectos de la aplicación a probar. Por lo anterior, para el Sprint 3 el equipo va a tener un enfoque funcional en las pruebas del producto.
              </p>
            </li>
            <li><h3>Contexto de uso</h3>
              <p align="justify">
                  La aplicación es usada por dos tipos de usuario: el usuario administrativo y el cliente.
              </p>
              <p align="justify">
                  El usuario administrativo tiene la capacidad de creación, administración y seguimiento de productos. Por otra parte, el cliente puede realizar la adquisición, compra y pago de los artículos del carrito de compras.
              </p>
            </li>
        </ul>
    </li>
    <li><h2>Objetivos del proceso de pruebas</h2>
        <ul>
            <li>Detectar defectos del producto a través de la realización de random testing.</li>
            <li>Detectar errores del producto a través de la realización de rippers.</li>
            <li>Detectar cambios del producto a través de la realización de VRT.</li>
        </ul>
    </li>
    <li><h2>Version software de pruebas</h2>
        <ul>
            <li>Prestashop 1.7.7</li>
            <li>CypressIO 3.4.1</li>
            <li>Puppeteer 1.20.0</li>
        </ul>
    </li>
    <li><h2>Funcionalidades a probar</h2>
        <ul>
            <li>Administrativos
               <ul>
                   <li>Detectar cambios de GUI.</li>
                   <li>Creación de artículos de la tienda</li>
               </ul>
            </li>
            <li>Usuarios
               <ul>
                   <li>Usuarios invitados pueden comprar uno o más items</li>
                   <li>Usuarios crean cuentas y pueden comprar uno o más items</li>
                   <li>Eliminar productos del carrito.</li>
                   <li>Validar el valor de compra de cada item del carrito.</li>
                   <li>Detectar cambios de GUI.</li>
               </ul>
            </li>
        </ul>
    </li>
    <li><h2>Tipos y niveles de pruebas</h2>
        <ul>
            <li><b>Tipo de prueba:</b> Ripper Testing, VRT, BDT</li>
            <li><b>Nivel de prueba:</b> Pruebas de sistema</li>
        </ul>
    </li>
</ul>
