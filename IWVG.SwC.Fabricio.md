# Release 1.0

## Descripción general

El hito inicia el viernes 23 de Septiembre de 2016, y finalizará el miércoles 28 de Septiembre de 2016.
El hito incluirá:
- 1 mejora para la clase Point (con su respectivo test)
- 1 mejora para la clase User (con su respectivo test)
- 1 mejora para la clase DecimalCollection (con su respectivo test)
- 3 mejoras para la clase Fraction (con sus respectivos tests)

## Flujo de trabajo

- Se sacarán ramas a partir de la rama `develop`
- Todo el trabajo de las mejoras se las realizará en un rama independiente. El nombre de la rama será el título de la mejora: por ejemplo: `Feature1`
- Al finalizar se realizará un merge sobre `develop`.

## Mejoras

### Feature1
Se realizará una mejora para la clase Point. Se agregará un método que consiste en invertir las coordenadas de una instancia de Point. Por lo tanto si existe una instancia de Punto `x = 1; y = 2` el método deberá cambiar a `x=2; y = 1`. El método no deberá retornar nada.
*Criterio de aceptación:* Test unitario que ejecute el método, y compruebe que se invirtieron los valores de una instancia.
Fecha máxima de entrega: Lunes 26 de Septiembre de 2016

### Feature2
Se realizará una mejora para la clase User. Se agregará un método que consiste devolver el nombre y la inicial del apellido. Por lo tanto si mi instancia tiene: `name: "Fabricio"; familyName: "Flores"` deberá retornar un String `Fabricio F.`
*Criterio de aceptación:* Test unitario que ejecute el método, y compruebe que el método devuelve el nombre y la inicial del apellido.
Fecha máxima de entrega: Lunes 26 de Septiembre de 2016

### Feature3
Se realizará una mejora para la clase DecimalCollection. Se agregará un método que consiste multiplicar todos los valores de la colección. El método deberá retornar el resultado de la multiplicación de todos los valores.
*Criterio de aceptación:* Test unitario que ejecute el método, y compruebe que el método devuelve el resultado de la multiplicación de todos los valores.
Fecha máxima de entrega: Lunes 26 de Septiembre de 2016

### Feature4
Se realizará una mejora para la clase Fraction. Se agregará un método que devuelva si la fracción es propia. Una fracción es propia cuando el numerador es menor al denominador. El método deberá retornar un booleano.
*Criterio de aceptación:* Test unitario que ejecute el método, y devuelva si una fracción es propia.
Fecha máxima de entrega: Lunes 26 de Septiembre de 2016

### Feature5
Se realizará una mejora para la clase Fraction. Se agregará un método que devuelva la fracción en un formato visible para el usuario. Por ejemplo: `4/5, 6/3, 2/2`. Se debe sobreescribir el método toString de Object.
*Criterio de aceptación:* Test unitario que ejecute el método, y devuelva el formato deseado en String.
Fecha máxima de entrega: Lunes 26 de Septiembre de 2016

### Feature6
Se realizará una mejora para la clase Fraction. Se agregará un método que consiste en invertir el numerador con el denominador. Por lo tanto si existe una instancia `numerador = 1; denominador = 2` el método deberá cambiar a `numerador=2; denominador = 1`. El método no deberá retornar nada.
*Criterio de aceptación:* Test unitario que ejecute el método, y compruebe que se invirtieron los valores de una instancia.
Fecha máxima de entrega: Lunes 26 de Septiembre de 2016