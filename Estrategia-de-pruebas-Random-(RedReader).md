# Descripción de la app



# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 4 horas semanales 2 personas
* 10 horas semanales por máquina.

## Recursos del proyecto: 

* Máquina local Windows y Mac
* Apk
* Emulador Android Studio
 
# Objetivos del proceso de pruebas.

* Encontrar el máximo de eventos que soporta la aplicación.
* Encontrar defectos en la aplicación.
* Generar la semilla para pruebas de regresión.

# Funcionalidades a probar 

Realizar pruebas aleatoriamente con el siguiente comando:

~~~
$ adb shell monkey -p org.quantumbadger.redreader -v 10000
~~~

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Random testing  |