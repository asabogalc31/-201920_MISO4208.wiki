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
                15.1 horas equivalentes al 111.11% del tiempo total disponible (12 horas) por persona, para el desarrollo de las pruebas de esta aplicación en el Sprint 3.
              </p>
            </li>
            <li><h3>¿Cobertura o densidad de defectos?</h3>
              <p align="justify">
                  Enfoque en la detección de defectos de la aplicación a probar
              </p>
            </li>
            <li><h3>Enfoque</h3>
              <p align="justify">
                 Para el Sprint 3 el equipo tiene como enfoque la realización de las pruebas semi automáticas para realizar la detección de defectos sobre la aplicación.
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

Para estas pruebas se implementaron los siguientes custom steps:

```ruby

Given /^I start the app the first time$/ do
    #Touch on next of the first screen
    touch("android.support.v7.widget.AppCompatButton id:'btn_save'")
    #Touch on next of the second screen
    touch("android.support.v7.widget.AppCompatButton id:'btn_save'")
    touch("android.support.v7.widget.AppCompatButton id:'btn_save'")
    sleep 1        
    touch("android.support.v7.widget.AppCompatCheckedTextView text:'Disable crash reports'")
    touch("android.support.v7.widget.AppCompatButton id:'btn_save'")
    touch("android.support.v7.widget.AppCompatButton id:'btn_save'")
    sleep 1
    touch("android.support.v7.widget.AppCompatButton id:'button1'")
end

Given /^I start the app and press next$/ do
    touch("android.support.v7.widget.AppCompatButton id:'btn_save'")
end

And /^I choose a random currency$/ do
    touch(query("android.support.v7.widget.AppCompatCheckedTextView")[rand(4)])
end

And /^I enable the crash report sending$/ do
    touch("android.support.v7.widget.AppCompatCheckedTextView text:'Automatically send crash reports'")
end

And /^I disable the crash report sending$/ do
    touch("android.support.v7.widget.AppCompatCheckedTextView text:'Automatically send crash reports'")
end

And /^I close the new in this version pop up$/ do
    touch("android.support.v7.widget.AppCompatButton id:'button1'")    
end

Then /^I press create account$/ do    
    touch("android.support.design.widget.FloatingActionButton id:'fab_create_account'")
end

Then /^I press create subaccount$/ do    
    touch("android.support.design.widget.FloatingActionButton id:'fab_create_transaction'")
end

Then /^I press create transaction$/ do    
    touch("android.support.design.widget.FloatingActionButton id:'fab_create_transaction'")
end

Then /^I enter "([^\"]*)" into input "([^\"]*)"$/ do |text, id|
    enter_text("android.support.design.widget.TextInputLayout id:'#{id}'", "#{text}")    
end

Then /^I enter "([^\"]*)" into amount$/ do |text|
    enter_text("org.gnucash.android.ui.util.widget.CalculatorEditText id:'input_transaction_amount'", "#{text}")    
end

Then /^I enter "([^\"]*)" into description$/ do |text|
    enter_text("android.support.v7.widget.AppCompatAutoCompleteTextView id:'input_transaction_name'", "#{text}")    
end

Then /^I enter the account name$/ do    
    touch("android.support.design.widget.TextInputLayout id:'name_text_input_layout'")         
    enter_text("android.support.design.widget.TextInputLayout id:'name_text_input_layout'", "Account name")
end

Then /^I enter the account description$/ do    
    touch("android.support.design.widget.TextInputLayout id:'description_input_layout'")         
    enter_text("android.support.design.widget.TextInputLayout id:'description_input_layout'", "Account description")
end

Then /^I select "([^\"]*)" from the spinner "([^\"]*)"$/ do |item_identifier, spinner_identifier|
    touch("android.widget.Spinner * marked:'#{spinner_identifier}'")
    touch("android.support.v7.widget.AppCompatCheckedTextView text:'#{item_identifier}''")
end

Then /^I select a random element from the spinner "([^\"]*)"$/ do |spinner_identifier|    
    touch("android.widget.Spinner * marked:'#{spinner_identifier}'")
    elementId = query("android.support.v7.widget.AppCompatCheckedTextView", :text) [rand(0..query("android.support.v7.widget.AppCompatCheckedTextView", :text).size)]
    touch("android.support.v7.widget.AppCompatCheckedTextView text:'#{elementId}''")
end

And /^I hide the keyboard$/ do
    perform_action('hide_soft_keyboard') 
end

And /^I press save$/ do
    touch("android.support.v7.view.menu.ActionMenuItemView id:'menu_save'")         
end

And /^I wait (\d+) seconds$/ do |value|
    sleep value
end

And /^I wait 1 second$/ do
    sleep 1
end
```
También se usó la consola de Calabash para encontrar las clases y ids de los distintos elementos.

Monkey Testing

Se implementó una prueba con 200000 eventos sobre GNUCash con la siguiente instrucción:

```adb shell monkey -p org.gnucash.android --ignore-crashes --throttle 100 -v --pct-syskeys 0 200000 > log.txt```

A continuaciòn se explica lo que hacen los parámetros usados.  Ignore crashes, permite que a pesar de que haya un crash el monkey no se detenga y siga generando eventos sobre la aplicación, que vuelve a correr después del crash. De esta forma se ejecutan la totalidad de eventos.  El parámetro Throttle permite fijar el tiempo entre evento (en este caso 100 ms). Pct syskeys disminuye la probabilidad de que el monkey ejecute eventos sobre el sistema. De todos modos ponerlo en su valor mínimo no detuvo del todo ese tipo de eventos por lo que finalmente lo que se hizo fue fijar la pantalla (screen pinning), para evitar eventos sobre opciones del dispositivo (WiFi, Bluetooth...) y hacer que se lleven a cabo solo sobre la app.
</li>
<li><h2>Resultados</h2>
Las pruebas con Calabash no detectaron ningún error. En el caso del monkey se detectó el siguiente Crash (Device Samsung S9 Android 9.0, pinned screen, seed:1570849464303)::

`CRASH: org.gnucash.android (pid 9678)`
`// Short Msg: java.lang.IllegalArgumentException`
`// Long Msg: java.lang.IllegalArgumentException: the bind value at index 1 is null`
`// Build Label: samsung/starqltezh/starqltechn:9/PPR1.180610.011/G9600ZHU5CSI2:user/release-keys`
`// Build Changelist: G9600ZHU5CSI2`
`// Build Time: 1567693032000`
`// java.lang.IllegalArgumentException: the bind value at index 1 is null`
`// 	at android.database.sqlite.SQLiteProgram.bindString(SQLiteProgram.java:192)`
`// 	at android.database.sqlite.SQLiteProgram.bindAllArgsAsStrings(SQLiteProgram.java:228)`
`// 	at android.database.sqlite.SQLiteDirectCursorDriver.query(SQLiteDirectCursorDriver.java:49)`
`// 	at android.database.sqlite.SQLiteDatabase.rawQueryWithFactory(SQLiteDatabase.java:1865)`
`// 	at android.database.sqlite.SQLiteDatabase.queryWithFactory(SQLiteDatabase.java:1712)`
`// 	at android.database.sqlite.SQLiteDatabase.query(SQLiteDatabase.java:1583)`
`// 	at android.database.sqlite.SQLiteDatabase.query(SQLiteDatabase.java:1751)`
`// 	at org.gnucash.android.db.adapter.DatabaseAdapter.fetchAllRecords(DatabaseAdapter.java:506)`
`// 	at org.gnucash.android.db.adapter.CommoditiesDbAdapter.getCommodity(CommoditiesDbAdapter.java:112)`
`// 	at org.gnucash.android.app.GnuCashApplication.setDefaultCurrencyCode(GnuCashApplication.java:303)`
`// 	at org.gnucash.android.ui.wizard.FirstRunWizardActivity.onClick(FirstRunWizardActivity.java:153)`
`// 	at android.view.View.performClick(View.java:7333)`
`// 	at android.widget.TextView.performClick(TextView.java:14160)`
`// 	at android.view.View.performClickInternal(View.java:7299)`
`// 	at android.view.View.onKeyUp(View.java:14249)`
`// 	at android.widget.TextView.onKeyUp(TextView.java:8803)`
`// 	at android.view.KeyEvent.dispatch(KeyEvent.java:3374)`
`// 	at android.view.View.dispatchKeyEvent(View.java:13304)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1912)`
`// 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:686)`
`// 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1869)`
`// 	at android.app.Activity.dispatchKeyEvent(Activity.java:3446)`
`// 	at android.support.v7.app.AppCompatActivity.dispatchKeyEvent(AppCompatActivity.java:534)`
`// 	at android.support.v7.view.WindowCallbackWrapper.dispatchKeyEvent(WindowCallbackWrapper.java:58)`
`// 	at android.support.v7.app.AppCompatDelegateImplBase$AppCompatWindowCallbackBase.dispatchKeyEvent(AppCompatDelegateImplBase.java:316)`
`// 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:564)`
`// 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6035)`
`// 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:5890)`
`// 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:5343)`
`// 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:5396)`
`// 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:5362)`
`// 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:5521)`
`// 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:5370)`
`// 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:5578)`
`// 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:5343)`
`// 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:5396)`
`// 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:5362)`
`// 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:5370)`
`// 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:5343)`
`// 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:5396)`
`// 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:5362)`
`// 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:5554)`
`// 	at android.view.ViewRootImpl$ImeInputStage.onFinishedInputEvent(ViewRootImpl.java:5723)`
`// 	at android.view.inputmethod.InputMethodManager$PendingEvent.run(InputMethodManager.java:3407)`
`// 	at android.view.inputmethod.InputMethodManager.invokeFinishedInputEventCallback(InputMethodManager.java:2854)`
`// 	at android.view.inputmethod.InputMethodManager.finishedInputEvent(InputMethodManager.java:2845)`
`// 	at android.view.inputmethod.InputMethodManager$ImeInputEventSender.onInputEventFinished(InputMethodManager.java:3384)`
`// 	at android.view.InputEventSender.dispatchInputEventFinished(InputEventSender.java:141)`
`// 	at android.os.MessageQueue.nativePollOnce(Native Method)`
`// 	at android.os.MessageQueue.next(MessageQueue.java:326)`
`// 	at android.os.Looper.loop(Looper.java:181)`
`// 	at android.app.ActivityThread.main(ActivityThread.java:6990)`
`// 	at java.lang.reflect.Method.invoke(Native Method)`
`// 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:494)`
`// 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1445)`    
</li>
    <li><h2>Tipos y niveles de pruebas</h2>
        <ul>
            <li><b>Tipo de prueba:</b> BDD y monkey testing</li>
            <li><b>Nivel de prueba:</b> Pruebas de sistema</li>
        </ul>
    </li>
</ul>
