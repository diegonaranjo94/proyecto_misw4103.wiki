# Kraken

### Pros
1. *Basado en JavaScript:* Kraken utiliza JavaScript, facilitando la adopción para equipos familiarizados con este lenguaje.

2. *Soporte multi-navegador:* Kraken es compatible con múltiples navegadores, permitiendo probar la compatibilidad de una aplicación en diferentes entornos.

3. *Potencial para proyectos específicos:* Para ciertos proyectos y contextos, la estructura y la filosofía de Kraken pueden alinearse bien, ofreciendo una solución adecuada.

4. *Personalización:* La capacidad de personalizar las pruebas según los requisitos específicos del proyecto puede ser una ventaja para aquellos que necesitan flexibilidad en sus casos de prueba.

### Contras
1. *Documentación limitada:* La documentación de Kraken podría ser más completa y detallada, la resolución de problemas o la implementación de características más avanzadas deberían hacer parte de la documentación.

2. *Preparación del entorno:* Configurar y mantener el entorno de prueba puede ser un desafío, ya que Kraken puede requerir una configuración específica que llega a ser muy complicada.

3. *Curva de aprendizaje:* La curva de aprendizaje puede ser empinada, especialmente para aquellos no familiarizados con JavaScript o el ecosistema de herramientas asociado, Esto junto con la falta de documentación lleva a muchos problemas a la hora de solucionar errores.

4. *Percepción de calidad y actualización:* Kraken puede no estar recibiendo actualizaciones o mejoras tan frecuentemente como otros marcos de prueba E2E.

5. *Menos comunidad activa:* En comparación con algunos otros marcos de prueba E2E, la comunidad de usuarios de Kraken puede ser más pequeña, lo que puede traducirse en menos recursos y menos soluciones disponibles en línea.

6. *Entorno de ejecución especifico:* Por el momento la version de node recomendada para ejecutar kraken es la 16.14.2, esto puede ser un desafio para algunos desarrolladores pues puede implicar utilizar más de una version de node en paralelo opara ejecutar aplicaciones y ejecutar laas pruebas.

# Cypress

### Pros

1. *Facilidad de uso:* Cypress ofrece una interfaz intuitiva y fácil de usar, lo que facilita mucho la creación y ejecución de pruebas incluso para aquellos nuevos en el E2E testing.

2. *Tiempo real y recarga automática:* Cypress proporciona una recarga automática en tiempo real, permitiendo ver los cambios inmediatamente y facilitando el proceso de desarrollo y depuración.

3. *JavaScript como lenguaje de prueba:* Al igual que Kraken, Cypress utiliza JavaScript, lo que puede ser beneficioso para equipos ya familiarizados con este lenguaje.

4. *Documentación exhaustiva:* Cypress cuenta con una documentación detallada y extensa, lo que facilita la comprensión y la resolución de problemas.

5. *Visibilidad directa en el DOM:* Cypress permite la observación directa del DOM durante la ejecución de las pruebas, facilitando la comprensión de cómo interactúan las pruebas con la aplicación.

### Contras

1. *Requiere conocimientos de JavaScript:* Aunque puede considerarse un pro, para aquellos que no están familiarizados con JavaScript, puede haber una curva de aprendizaje inicial.

2. *No es adecuado para pruebas de carga o estrés:* Cypress está diseñado principalmente para pruebas de extremo a extremo y no es la opción ideal para pruebas de carga o estrés de alta escala.

3. *Requiere control sobre la aplicación:* Cypress funciona mejor cuando se tiene control total sobre la aplicación, lo que podría ser un inconveniente para pruebas en aplicaciones que interactúan con servicios de terceros o sistemas externos.

4. *Limitaciones en pruebas paralelas:* Cypress tiene ciertas limitaciones en términos de ejecución de pruebas en paralelo, lo que podría ser una preocupación para proyectos que requieren un alto rendimiento en este aspecto.