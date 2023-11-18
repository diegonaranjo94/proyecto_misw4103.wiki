# ResembleJs

## Pros:

* Es muy fácil de implementar, solo se requieren las rutas de las imágenes a comparar y la ruta de la ubicación de la imagen generada por 
  la comparación.

* Es gratis y open source. 

* Es muy flexible, ya que al realizar el análisis, devuelve un conjunto de datos junto con una imagen. Esta característica resulta especialmente útil en la elaboración de informes, ya que permite una amplia personalización en la presentación de resultados.

* Es compatible con varios tipos de imágenes comunes, como PNG, JPEG, y GIF, lo que amplía su utilidad.

* La base en JavaScript permite su integración sin problemas con otros frameworks, bibliotecas y herramientas de desarrollo web, facilitando su uso en distintos entornos y proyectos. Permitiendo que se pueda utilizar tanto en entornos de servidor como en navegadores web.

* Al realizar el análisis, retorna un array de información y una imagen, cosa que permite realizar reportes de forma personalizada 

## Contras:

* Puede experimentar dificultades con grandes volúmenes de imágenes o al comparar imágenes de alta resolución, lo que podría afectar su rendimiento.

* Para realizar reportes o implementar la herramienta, se necesita conocimiento medio de programación.

# BackstopJs

## Pros:

* Fácil implementación, posee un CLI que realiza toda la configuración necesaria del entorno. 

* Genera automáticamente un reporte visual e interactivo.

* Permite simular acciones del usuario.

* Puede capturar y comparar páginas web enteras, lo que facilita la detección de diferencias visuales en diseños complejos y múltiples elementos de una página.

## Contras:

* Para realizar comparaciones se debe estar modificando constantemente el JSON de configuración, situación impráctica si se requieren automatizar las pruebas.

* La información que retorna sobre las comparativas no se puede manipular, ya que lo que retorna es un reporte visual, cosa que imposibilitará una análisis automatizado o el guardado de los datos en una base de datos.

* Los escenarios pueden ser complejos de configurar para una persona sin conocimiento de pruebas o programación.
