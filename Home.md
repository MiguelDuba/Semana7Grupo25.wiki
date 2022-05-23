# Descripción de las estrategias de generación de datos

Se utilizaron diferentes métodos para la ejecución de cada estrategia de generación de datos. 

Uno de los objetivos de esta actividad era utilizar diferentes estrategias de generación de datos para generar el mismo tipo de dato en diferentes escenarios, con el fin de descubrir y analizar la mejor forma de realizar un tipo de estrategia para un tipo de dato o de campo.

## Estrategia pool de datos a-priori:

Un método utilizado consiste en la elaboración de un archivo .json en la carpeta fixtures con diferentes arrays de los datos necesarios para las pruebas. Algunos de los datos donde se observó ventaja en el uso de este tipo de generación de datos fueron:
* En datos como la contraseña y el usuario de ingreso, no se utilizaron varios datos en un array sino solo uno para evitar errores en las pruebas, por ejemplo en algunas del login.
* Datos como varios caracteres especiales seguidos, los cuales pueden ser difíciles de generar con un faker. 
* Facilidad para el formato especial de algunos campos, Por ejemplo, el caso del formato RGB que la librería Faker incluye con el símbolo #


## Estrategia pool de datos pseudo aleatorio dinámico:

Un método utilizado consiste en la creación de una función que genera los pool de los datos necesarios para las pruebas a partir de datos generados aleatoriamente. Esta función se ejecuta al principio de la ejecución de la prueba y durante la ejecución de cada escenario se obtienen los datos del pool generado. Algunos de los datos donde se observó ventaja en el uso de este tipo de generación de datos fueron:
* En datos como correos con más de 75 caracteres donde la longitud se podía obtener con un random de esa cantidad de letras pero se requiere que tenga la estructura de un correo lo cual es más complicado en un faker (ej: dlkgndf@correo.com, con una longitud de 75 caracteres)
* Para tener un poco más de control con la generación de pool diferentes del mismo tipo de dato como por ejemplo en datos como contraseñas que se desea que sean diferentes pero aleatorias, ya que si son completamente aleatorias existe la baja probabilidad de que salga la misma.

## Estrategia datos aleatorios:

Para la generación de datos aleatorios se utilizaba directamente el faker en el campo a evaluar generando el tipo de dato necesario. Este tipo de estrategia es ideal para datos en los cuales no es tan relevante el contenido del campo o no afecte otras funcionalidades. Algunos de los datos donde se observó ventaja en el uso de este tipo de generación de datos fueron:
* En datos como los que usan límite máximo de caracteres (ej: 250, o 500), ya que se puede fácilmente crear un random de la cantidad de caracteres necesaria
* En el uso de datos numéricos
* La generación es sencilla 
* En desventaja se considera que no se puede referenciar luego la misma variable