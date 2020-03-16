# Descripción de la app

Un cliente no oficial de código abierto para reddit. Sus principales características es que es ligero, rápido, las descargas se comprimen para ahorrar ancho de banda, soporte para múltiples cuentas, tiene varios temas y cuenta con un visor de imágenes incorporado, visor de álbumes imgur, reproductor GIF y reproductor webm / mp4 / gifv.

**Aplicación android**: https://play.google.com/store/apps/details?id=org.quantumbadger.redreader&hl=es

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 2.5 horas semanales de 2 personas. 

## Recursos del proyecto: 

* Máquina local windows y Mac
* Aplicación VRT del taller 6
 
# Objetivos del proceso de pruebas.

Comparar las imágenes de la versión limpia vs la modificada obtenidas en las pruebas Random. <br/>
Usar ResembleJs para realizar las pruebas VRT.
Seleccionar los screenshots a comparar.

# Funcionalidades a probar 

* Articles
* Account
* Themes
* Settings
* About

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de aceptación | Pruebas de regresión  |

# Resultados

## Aplicación limpia

* Ejecución 

* Comparación

## Defectos encontrados:

1. Mal direccionamiento de Front Page
2. Mal direciconamiento de All Subredits
3. Mal direccionamiento de Themes
4. Opción de Account no funciona.
5. No muestra etiquetas en las opciones de configuración
6. Orden diferente para las opciones de About
7. La opción What's new detiene la aplicación.
8. La etiqueta View in External Browser es ahora View in MISO4208 Browser
9. El tema de color Rojo lo pone como Fucsia.
10. Al modificar el tema y dar atrás la aplicación se detiene.
11. No muestra la etiqueta Subscribed Subreddits

En el siguiente [link](https://github.com/dtmaciasca/parcial1_pruebas/wiki/Defectos-RedReader) se explica como replicar los defectos.
