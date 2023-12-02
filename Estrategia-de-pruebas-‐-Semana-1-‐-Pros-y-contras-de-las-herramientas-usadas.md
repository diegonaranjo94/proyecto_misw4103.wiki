### Uso de `@badeball/cypress-cucumber-preprocessor`

Estamos utilizando la librería [@badeball/cypress-cucumber-preprocessor](https://github.com/badeball/cypress-cucumber-preprocessor)  para la implementación de pruebas durante la semana 1 del proyecto. Esta librería integra Cypress, un poderoso framework de pruebas web, con Cucumber, permitiéndonos escribir casos de prueba utilizando el lenguaje Gherkin.

### Ventajas:
  - Gherkin permite escribir pruebas en un lenguaje cercano al natural, facilitando la comprensión para no programadores.
  - Cypress es conocido por su facilidad de instalación y uso.
  - Cypress Proporciona acceso directo al DOM, lo que permite pruebas más precisas y detalladas.
  - La librería Combina la potencia de Cypress para pruebas web con la expresividad y estructura de Cucumber para casos de prueba.

### Desventajas:
  - La integración puede requerir una configuración adicional, lo que podría ser complicado para usuarios nuevos o menos experimentados.
  - Requiere un entendimiento claro de cómo se integran ambos sistemas para mantener las pruebas.
  - Al combinar dos herramientas, puede haber un aumento en la sobrecarga de procesamiento y recursos.
  - Aunque Cypress es potente, puede tener limitaciones en ciertos escenarios de prueba, especialmente en aplicaciones complejas o en pruebas específicas de cross-browser.
  - La curva de aprendizaje puede ser empinada al tener que dominar tanto Cypress como Cucumber para su integración efectiva.

### Uso de `ResembleJs` 

Estamos empleando la herramienta [ResembleJs](https://www.npmjs.com/package/resemblejs) para análisis visual en nuestras pruebas durante la semana 1 del proyecto. ResembleJs es una biblioteca que nos permite realizar comparaciones visuales entre imágenes. Con esta herramienta, podemos evaluar visualmente diferencias y similitudes entre capturas de pantalla, facilitando la detección de cambios en la interfaz gráfica de la aplicación bajo prueba.

### Ventajas:
  - Es muy fácil de implementar, solo se requieren las rutas de las imágenes a comparar y la ruta de la ubicación de la imagen generada por 
  la comparación.
  - Es gratis y open source. 
  - Es muy flexible, ya que al realizar el análisis, devuelve un conjunto de datos junto con una imagen. Esta característica resulta especialmente útil en la elaboración de informes, ya que permite una amplia personalización en la presentación de resultados.
  - Es compatible con varios tipos de imágenes comunes, como PNG, JPEG, y GIF, lo que amplía su utilidad.
  - La base en JavaScript permite su integración sin problemas con otros frameworks, bibliotecas y herramientas de desarrollo web, facilitando 
  su uso en distintos entornos y proyectos. Permitiendo que se pueda utilizar tanto en entornos de servidor como en navegadores web.
  - Al realizar el análisis, retorna un array de información y una imagen, cosa que permite realizar reportes de forma personalizada 

### Desventajas:

  - Puede experimentar dificultades con grandes volúmenes de imágenes o al comparar imágenes de alta resolución, lo que podría afectar su rendimiento.
  - Para realizar reportes o implementar la herramienta, se necesita conocimiento medio de programación.

