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
                    <li>Device Farm AWS con 1000 minutos de prueba gratis.</li>
                    <li>1 máquina física.</li>
                    <li>1 PaaS (Base de datos SQL en Azure)</li>
                    <li>Samsung Galaxy S9 Android 9.0</li>
                    <li>Xhoras por tres integrantes del grupo</li>
                </ul>
            </li>
            <li><h3>Tiempo disponible para pruebas</h3>
              <p align="justify">
                X horas equivalentes al X% del tiempo total disponible (12 horas) por persona, para el desarrollo de las pruebas de esta aplicación en el Sprint 5.
              </p>
            </li>
            <li><h3>¿Cobertura o densidad de defectos?</h3>
              <p align="justify">
                  Enfoque en la detección de defectos de la aplicación a probar
              </p>
            </li>
            <li><h3>Enfoque</h3>
              <p align="justify">
                 Para el Sprint 5 el equipo tiene como enfoque la realización de las pruebas semi automáticas para realizar la detección de defectos sobre la aplicación.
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
            <li>Detectar defectos del producto a través de la realización de monkey testing y BDT.</li>
        </ul>
    </li>
<li><h2>Version software de pruebas</h2>
        <ul>
            <li>Calabash-android 0.9.12</li>
        </ul>
    </li>
    <li><h2>Funcionalidades a probar</h2>
Create and configure an account:

| Escenario                                                           | Resultado |
| -------------                                                       | ------------- |
| Create an app account and enable the crash report sending           |  :heavy_check_mark: |
| Create an app account and disable the crash report sending          |  :heavy_check_mark: |
| Create an app account and create the default finance accounts       |  :heavy_check_mark: |
| Create an app account without creating the default finance accounts |  :heavy_check_mark: |

Create accounts and subaccounts:

| Escenario                                                             | Resultado |
| -------------                                                         | ------------- |
| Create an account with several names and descriptions (outline data)  |  :heavy_check_mark: |
| Create an account with an empty name                                  |  :heavy_check_mark: |
| Create an account with an empty description                           |  :heavy_check_mark: |
| Create an account without select the placeholder account checkbox     |  :heavy_check_mark: |
| Create an account and select the placeholder account checkbox         |  :heavy_check_mark: |
| Create an account and add it to favorites                             |  :heavy_check_mark: |
| Create a subaccount with several names and descriptions (outline data)|  :heavy_check_mark: |
| Create a subaccount with an empty name                                |  :heavy_check_mark: |
| Create a subaccount with an empty description                         |  :heavy_check_mark: |
| Create a subaccount without select the placeholder account checkbox   |  :heavy_check_mark: |
| Create a subaccount and select the placeholder account checkbox       |  :heavy_check_mark: |
| Create a subaccount and add it to favorite                            |  :heavy_check_mark: |
 </li>
<li><h2>Resultados</h2>
No se detectaron errores en las pruebas. 
</li>
    <li><h2>Tipos y niveles de pruebas</h2>
        <ul>
            <li><b>Tipo de prueba:</b> BDT y monkey testing</li>
            <li><b>Nivel de prueba:</b> Pruebas de sistema</li>
        </ul>
    </li>
</ul>
