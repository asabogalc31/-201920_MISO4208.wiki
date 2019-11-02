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
                    <li>1 máquina en Azure con base de datos Sql Server.</li>
                    <li>Samsung Galaxy S9 Android 9.0</li>
                    <li>13.3 horas por dos integrantes del grupo</li>
                </ul>
            </li>
            <li><h3>Tiempo disponible para pruebas</h3>
              <p align="justify">
                4.66 horas equivalentes al 38.88% del tiempo total disponible (12 horas) por persona, para el desarrollo de las pruebas de esta aplicación en el Sprint 4.
              </p>
            </li>
            <li><h3>¿Cobertura o densidad de defectos?</h3>
              <p align="justify">
                  Enfoque en la detección de defectos de la aplicación a probar
              </p>
            </li>
            <li><h3>Enfoque</h3>
              <p align="justify">
                 Para el Sprint 4 el equipo tiene como enfoque la realización de las pruebas semi automáticas para realizar la detección de defectos sobre la aplicación.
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
 Create habits

| Escenario                                                           | Resultado |
| -------------                                                       | ------------- |
| Create habits with several names                                    |  :heavy_check_mark: |
| Create a habit and leave the name field empty                       |  :heavy_check_mark: |
| Create a habit that repeats every day                               |  :heavy_check_mark: |
| Create a habit that repeats every week                              |  :heavy_check_mark: |
| Create a habit that repeats two times per week                      |  :heavy_check_mark: |
| Create a habit that repeats five times per week                     |  :heavy_check_mark: |
| Create a habit of number type with several names                    |  :heavy_check_mark: |
| Create a habit of number type and leave the name field empty        |  :heavy_check_mark: |

Custom steps implementados para estas pruebas

```ruby
Given /^I start the app the first time$/ do
    #Touch on next of the first screen
    touch("android.support.v7.widget.AppCompatImageButton id:'next'")
    #Touch on next of the second screen
    touch("android.support.v7.widget.AppCompatImageButton id:'next'")    
    touch("android.support.v7.widget.AppCompatImageButton id:'done'")
end

Then /^I enter "([^\"]*)" into input "([^\"]*)"$/ do |text, id|
    enter_text("android.support.v7.widget.AppCompatEditText id:'#{id}'", "#{text}")    
end

Then /^I enter "([^\"]*)" into input unit$/ do |text|
    enter_text("org.isoron.uhabits.activities.habits.edit.views.ExampleEditText id:'tvUnit'", "#{text}")    
end

And /^I wait (\d+) seconds$/ do |value|
    sleep value
end

And /^I wait 1 second$/ do
    sleep 1
end
```

Monkey Testing

Se implementó una prueba con 200000 eventos sobre GNUCash con la siguiente instrucción:

```adb shell monkey -p org.gnucash.android --ignore-crashes --throttle 100 -v --pct-syskeys 0 200000 > log.txt```

A continuaciòn se explica lo que hacen los parámetros usados.  Ignore crashes, permite que a pesar de que haya un crash el monkey no se detenga y siga generando eventos sobre la aplicación, que vuelve a correr después del crash. De esta forma se ejecutan la totalidad de eventos.  El parámetro Throttle permite fijar el tiempo entre evento (en este caso 100 ms). Pct syskeys disminuye la probabilidad de que el monkey ejecute eventos sobre el sistema. De todos modos ponerlo en su valor mínimo no detuvo del todo ese tipo de eventos por lo que finalmente lo que se hizo fue fijar la pantalla (screen pinning), para evitar eventos sobre opciones del dispositivo (WiFi, Bluetooth...) y hacer que se lleven a cabo solo sobre la app.
    </li>
<li><h2>Resultados</h2>
  No se detectaron errores en ambas pruebas.
</li>
    <li><h2>Tipos y niveles de pruebas</h2>
        <ul>
            <li><b>Tipo de prueba:</b> BDT y monkey testing</li>
            <li><b>Nivel de prueba:</b> Pruebas de sistema</li>
        </ul>
    </li>
</ul>
