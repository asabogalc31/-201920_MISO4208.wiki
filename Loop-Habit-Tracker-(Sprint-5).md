<ul>
    <li><h2>Descripción</h2>
       <p align="justify">
          Loop Habit Tracker es una aplicación móvil que ayuda al usuario a crear y mantener buenos hábitos, permitiéndole alcanzar sus objetivos a largo plazo. Los gráficos y estadísticas detallados le muestran cómo sus hábitos mejoraron con el tiempo.
       </p>
    </li>
    <li><h2>Contexto de ejecución</h2>
        <ul>
            <li><h3>Presupuesto de pruebas</h3>
                <ul>
                    <li>Device Farm AWS con 1000 minutos de prueba gratis.</li>
                    <li>1 máquina física</li>
                    <li>1 PaaS (Base de datos SQL en Azure)</li>
                    <li>Samsung Galaxy S9 Android 9.0</li>
                    <li>X horas por tres integrantes del grupo</li>
                </ul>
            </li>
            <li><h3>Tiempo disponible para pruebas</h3>
              <p align="justify">
               10 horas equivalentes al tiempo total disponible por persona, para el desarrollo de las pruebas de esta aplicación en el Sprint 5.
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
La aplicación está dirigida a personas que  desean crear buenos hábitos y quieren hacer seguimiento de su progreso a lo largo del tiempo. Permite establecer recordatorios de actividades que se repiten cada cierto tiempo (hábitos) y llevar un control estadístico de su cumplimiento.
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
</li>
<li><h2>Resultados</h2>
No se detectaron errores en las pruebas. 
    </li>
    <li><h2>Tipos y niveles de pruebas</h2>
        <ul>
            <li><b>Tipo de prueba: BDT y monkey testing</b></li>
            <li><b>Nivel de prueba: Pruebas de sistema</b></li>
        </ul>
    </li>
</ul>
