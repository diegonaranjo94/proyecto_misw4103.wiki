## Instrucciones de uso

Para correr los test de cypress-cucumber-scenarios

```bash
cd cypress-cucumber-scenarios
```

```bash
npm i
```


```bash
npm run cypress:run
```

Para correr los test de cypress-scenarios

```bash
cd cypress-cucumber-scenarios
```

```bash
npm i
```

```bash
cypress run --browser chrome
```

## Estrategias de Prueba y su Integración en Escenarios

Este documento detalla las estrategias de prueba empleadas, evidenciando la implementación de tres enfoques cruciales en el proceso de prueba: **pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio**.

### Estrategias Utilizadas

#### Pool de Datos A-Priori
Se han empleado conjuntos de datos predefinidos y estáticos para validar el comportamiento de la aplicación bajo condiciones específicas. Estos conjuntos representan casos de uso comunes y situaciones conocidas que permiten evaluar el comportamiento esperado.

En ejemplo de esto sería lo siguiente:

```bash
Feature: Login


Scenario: Login Scenario 
      Given I navigate to page of Ghost
      And I wait for 3 seconds
      And I enter email "<email>"
      And I wait for 2 seconds
      And I enter password "<password>"
      And I wait for 2 seconds
      And I click login
      And I wait for 2 seconds
      Then I check dashboard URL

@positive
Examples:
    | email                                 | password |     
    | s.menaz@uniandes.edu.co               | pruebas2023 |

@negative
Examples:
    | email                                 | password |   
    | s.menaz@uniandes.edu.co               | 123      |
```


#### Escenario Pseudo Aleatorio
El uso de generación de datos pseudo aleatorios dinámicos mediante herramientas como Faker ha permitido la creación de casos de prueba con valores para emails y contraseñas. Esta estrategia simula situaciones de entrada de datos no válidos, proporcionando un enfoque más amplio para evaluar la resistencia y la capacidad de manejo de la aplicación.

Faker se implemento en los test de cypress de la siguiente manera:

```js
When("I enter fake email", () => {
  cy.get("form").within(() => {
    ln.setUserName(locators.email_input, faker.internet.exampleEmail());
    cy.wait(2000);
  });
});
```

#### 3. Escenario Aleatorio
Durante el proceso de pruebas, se empleó la herramienta Faker para la generación de datos dinámicos y no válidos. Faker proporcionó una solución efectiva para crear valores aleatorios que se utilizaron en la simulación de casos de prueba específicos, en este caso, la introducción de datos inválidos en campos como el correo electrónico y contraseñas.

Un ejemplo de faker para la generación de datos aleatorios:
```js
When("I enter invalid number values to email input", () => {
  cy.get("form").within(() => {
    ln.setUserName(
      locators.email_input,
      faker.random.numeric(42, { allowLeadingZeros: true })
    );
    cy.wait(2000);
  });
});
```


### Notas

- Es necesario mencionar que en los escenarios de **cypress-cucumber-scenarios**, se utilizó la siguiente librería, para poder usar cucumber junto con cypres: [badeball/cypress-cucumber-preprocessor](https://github.com/badeball/cypress-cucumber-preprocessor).