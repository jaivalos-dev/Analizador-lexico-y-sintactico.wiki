# Nothyp (Lenguaje de programación)

**Nothyp** es un lenguaje de programación diseñado para ser simple, intuitivo y potente. Con una sintaxis clara y flexible, nothyp es ideal tanto para programadores principiantes como para expertos que buscan una herramienta eficiente y fácil de usar.

En esta wiki, encontrarás toda la información necesaria para empezar a programar en nothyp incluyendo referencias de funciones, ejemplos de código y mucho más. ¡Explora y descubre todo lo que puedes lograr con nothyp!

## Alfabeto

Nothyp tiene un amplio abecedario, que incluye letras, números y caracteres especiales, la lista completa de los caracteres aceptados por el lenguaje es: 

~~~
A, B, C, ..., Z
a, b, c, ..., z
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
( ) = ¿ ? + * ¡ ! < > | “ ” / \ ; , 
~~~

## Bloques de código

Los bloques de código son secciones del código que se agrupan para ejecutarse como una unidad. Sirven para organizar el código, para evitar confusiones en la estructura y para controlar cómo se ejecuta el código. 

En Nothyp, los bloques de código se definen entre corchetes, "[" y "]", que sirven como símbolo de inicio y finalización. 
Cada parte del código que está dentro de los corchetes inicial y final está destinada a estar bajo la misma instrucción y pertenecer al mismo bloque del código.

Es importante mencionar que cada linea de codigo debe terminar con el caracter guión bajo: "_"

A modo de ejemplo, así es como declaramos un ciclo "hdmi" en Nothyp:

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/8ddd0676-646f-48f1-b1e0-ac1c507f0c80)

## Impresión de información a consola

Imprimir 'Hello World' en Nothyp es realmente muy sencillo, como en lenguajes similares para principiantes. Para imprimir algo en la consola solo necesitas usar la función "pantalla".

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/bf72b4ac-04b0-4471-9fb4-c65b50c9f143)

Como puedes ver en el ejemplo anterior, cada vez que quieras imprimir algo en la consola, debe estar dentro de barras verticales, "|", para determinar la frase o texto que quieres imprimir.

## Tipos de Datos

| Tipo Númerico    | Descripción                                                                | 
|------------------|----------------------------------------------------------------------------|
| `numero`         | En este tipo se incluyen números enteros, como 0, 1, -1, 100, etc.         |
| `DNS`            | En este tipo se incluyen números decimales, como 3.1416, 2.0, -0.5, etc.   |

| Tipo String      | Descripción                                                                |
|------------------|----------------------------------------------------------------------------|
| `Http`           | En este tipo se incluyen cadenas de texto que pueden contener letras, números y otros caracteres especiales. |

| Tipo Booleano      | Descripción                                                                |
|------------------|----------------------------------------------------------------------------|
| `Disco`           | Es aquel tipo de dato que solo acepta los valores: `SSD` (verdadero) o `HDD` (falso). |
| `SSD`             | Representa el valor booleano verdadero. |
| `HDD`             | Representa el valor booleano falso. |

| Lista de datos   | Descripción                                                                |
|------------------|----------------------------------------------------------------------------|
| `TCP`            | Se utiliza `TCP` para declarar un lista de valores.                        |


## Declaración de Variables

Para declarar variables en nothyp, se utiliza la siguiente sintaxis:

| Tipo de dato     | Ejemplo                     | Explicación                                           |
|------------------|-----------------------------|-------------------------------------------------------|
| Enteros          | `nombreVar numero_`         | Se declara una variable de tipo entero.               |
| String           | `nombreVar Http_`           | Se declara una variable de tipo cadena de caracteres. |
| Valores booleanos| `nombreVar disco_`          | Se declara una variable de tipo booleano con los valores `SSD` (verdadero) o `HDD` (falso). |
| Flotantes        | `nombreVar DNS_`            | Se declara una variable de tipo flotante.             |

En cada declaración, `nombreVar` es el nombre de la variable que estás creando y la palabra siguiente es el tipo de dato para terminar siempre con un "_". 

La sintaxis `¡=` se utiliza para asignar un valor a una variable. Por ejemplo, en la variable `nombreVar ¡= 'hola'`, la variable `nombreVar` se le asigna con el valor `'hola'`.

### Valor nulo 
| Palabra Clave    | Descripción |
|------------------|-------------|
| `IP` | Se usa para indicar la falta de un valor especifico en una variable, función o expresión. |

## Estructura de datos avanzada

Al igual que en diferentes lenguajes, existen estructuras de datos que sirven para representar un grupo de variables en el lenguaje de programación. 
Para definir un diccionario en este lenguaje de programación, debe utilizar la palabra reservada "TCP", como en el siguiente ejemplo:

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/b8e0ec5b-79e0-46e5-b08b-34ba99f40fe0)


## Operadores

### Aritméticos

1. Suma (`?`):

   ```
   resultado ¡= 5 ? 3`
   ```
   Resultado: Se suma `5` y `3`, y se asigna el resultado (`8`) a `resultado`.

2. Resta (`¿`):

   ```
   resultado ¡= 10 ¿ 6`
   ```
   Resultado: Se resta `6` de `10`, y se asigna el resultado (`4`) a `resultado`.

3. Multiplicación (`°`):

   ```
   resultado ¡= 3 ° 4`
   ```
   Resultado: Se multiplica `3` por `4`, y se asigna el resultado (`12`) a `resultado`.

4. División (`\`):

   ```
   resultado ¡= 20 \ 5`
   ```
   Resultado: Se divide `20` entre `5`, y se asigna el resultado (`4`) a `resultado`.

### Operadores de Asignación

1. Asignación (`¡=`):

   ```nothyp
   x ¡= 5
   ```
   Resultado: Se asigna el valor 5 a la variable x.

2. Suma y Asignación (`?!=`):

   ```nothyp
   y ¡= 10
   y ?!= 5
   ```
   Resultado: Se suma 5 al valor actual de y (que es 10) y se asigna el resultado (15) a la variable y.

3. Resta y asignación (`¿!=`):

   ```nothyp
   z ¡= 20
   z ¿!= 8
   ```
   Resultado: Se resta 8 al valor actual de z (que es 20) y se asigna el resultado (12) a la variable z.

4. Multiplicación y asignación (`°!=`):

   ```nothyp
   a ¡= 3
   a °!= 4
   ```
   Resultado: Se multiplica el valor actual de a (que es 3) por 4 y se asigna el resultado (12) a la variable a.

5. División y asignación (`\!=`):

   ```nothyp
   b ¡= 16
   b \!= 4  
   ```
   Resultado: Se divide el valor actual de b (que es 16) por 4 y se asigna el resultado (4) a la variable b.


### Igualdad y Relacionales

1. Menor que (`<-`):

   ```
   resultado ¡= 5 <- 10`
   ```

2. Mayor que (`->`):

   ```
   resultado ¡= 15 -> 10`
   ```

3. Igualdad (`¡==!`):

   ```
   resultado ¡= 5 ¡==! 5`
   ```

4. Menor o igual que (`<-¡=`):

   ```
   resultado ¡= 10 <-¡= 10`
   ```

5. Mayor o igual que (`->=!`):

   ```
   resultado ¡= 20 ->=! 15`
   ```



## Control de flujo:

El control de flujo en nothyp se refiere a las estructuras y palabras clave utilizadas para controlar el orden de ejecución de las instrucciones en un programa. Las principales palabras clave de control de flujo en nothyp incluyen:

| Palabra Clave    | Descripción |
|------------------|-------------|
| **Condicionales**|             |
| `UTP`            | Se utiliza para ejecutar un bloque de código si una condición específica es verdadera. La condición se evalúa y si es verdadera, se ejecuta el bloque de código asociado. Si la condición es falsa, se omite el bloque de código o se ejecuta un bloque alternativo si se proporciona mediante la cláusula `FTP`. |
| `FTP`            | Se utiliza en conjunto con la condicional `UTP` para ejecutar un bloque cuando la condición de `UTP` es falsa. Esto significa que si la condición de `UTP` no se cumple, se ejecutará el bloque de código dentro de `FTP`. |

**Ejemplo de condicional:**

En este primer ejemplo, se crean 3 variables "n1", "n2", y "total" de tipo número. 

Inicializamos un programa con el nombre "ejemplo_utp", el ejemplo solicita al usuario que ingrese los valores de las variables n1 y n2, luego se realizan las condicionales, en donde se valida si n1 y n2 son igual o mayores a 1, de ser así se realiza la suma de los número y se guarda en la variable total. De no ser así, el programa imprime un dato en consola en donde indica el error en los datos y vuelve a ejecutar el código con la palabra reservada "reiniciar" + "nombre_programa"

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/75461051/5d65d47b-430e-4255-b845-63ad51458130)


| Palabra Clave    | Descripción |
|------------------|-------------|
| **Ciclos**       |             |
| `Procesador`     | Esta estructura ejecuta un bloque de código para iterar sobre una secuencia de elementos, como listas, diccionarios, etc. La variable de control toma el valor de un elemento de la secuencia y se ejecuta un bloque de código asociado. |
| `HDMI`           | Esta estructura ejecuta un bloque de código mientras una condición específica sea verdadera. La condición siempre se evalúa antes de cada iteración de ciclo. Si la condición es verdadera, se ejecuta el bloque de código asociado. Luego, la condición se vuelve a evaluar. Si la condición sigue siendo verdadera, el ciclo se continúa ejecutando, se detiene cuando la condición se evalúa como falsa. |
| `DisplayPort`    | Esta estructura ejecuta un bloque de código al menos una vez y luego evalúa una condición para determinar si debe repetirse nuevamente. |
| `Desconectar`    | Se utiliza para salir de un bucle (`Procesador` o `HDMI`) antes de que se complete normalmente. |

**Ejemplo de ciclo `procesador`:**

El ejemplo muestra una cuenta de 0 a 10, el ciclo procesador necesita una variable con un valor inicial, en este caso "i", luego realiza una condición en donde se indica que la variable no puede pasar de ese valor, por ultimo se indica la iteración que lleva la variable, en este caso se utiliza ?? para definir que se suma un valor en cada iteración. 

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/75461051/710fc1bc-1bf5-4631-9211-a8c8dff73074)

**Ejemplo de ciclo `hdmi`:**

Este ejemplo es igual al anterior, en este caso se realiza una cuenta de 0 a 10, el ciclo hdmi solicita una variable de entrada, en este caso "contador" que indica que mientras la variable "contador" sea menor o igual a 10 se realizará el bloque de código que está dentro del ciclo.

Dentro del código del ciclo, se puede trabajar la variable contador y se aumenta según las necesidades del programa. 

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/61b07de0-acc0-4aba-a41c-204cdda94a11)


**Ejemplo de ciclo `Display_port`:**

Este ciclo es igual al ciclo "hdmi" con la única diferencia que en este caso nos aseguramos que el código se realice al menos una vez, en este ejemplo la cuenta sería de 0 a 10, debido a que se ejecuta una primer vez, cuando contador es igual a 0 y luego se le suma 1 en cada iteración. 

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/b7adf758-3b9b-4683-b3fc-06b133236d75)


Estas palabras clave de control de flujo son fundamentales en la programación en nothyp y te permiten tomar decisiones y repetir acciones en función de ciertas condiciones. ¡Explora y experimenta con estas palabras clave para controlar el flujo de ejecución de tus programas en nothyp!

## Automata (Clase)

En nothyp, se utiliza la palabra reservada `automata` para crear plantillas para crear objetos. Encapsulan datos con código para trabajar en esos datos. Los automatas en Nothyp están construidos sobre prototipos pero también tienen algo de sintaxis y semántica que son únicos de los automatas.

**Ejemplo**:

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/9cd6b5e6-83d4-4910-9cb0-a8bf2c574d26)
    
### Compilador (Subclase)

En Nothyp, se utiliza la palabra reservada `compilador` en declaraciones de clase o expresiones de clase para crear una clase hija y heredar todos los metodos y caracteristicas de la clase principal.

**Ejemplo**:

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/379b2dce-d13e-4b96-95f7-ba70ff438bec)
    
En este ejemplo, la clase `nombreCompleto` se utiliza como clase base para la clase `edad`, que extiende las características y comportamientos de la clase `nombreCompleto` mediante la palabra clave `compilador`. Esto significa que la clase `edad` hereda todos los atributos y métodos de la clase `nombreCompleto` y puede tener sus propios atributos y métodos adicionales.


### Software (Constructor)
En Nothyp, el constructor es un método especial con el nombre de `Software`que se utiliza para inicializar objetos cuando se crean instancias de una clase. El constructor `Software` se encarga de asignar valores iniciales a los atributos de un objeto. Es importante destacar que en una misma clase solo puede haber un método especial con el nombre de `Software`, los metodos deben ir seguidos de || para los valores que estos pueden recibir.

**Ejemplo**:

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/d5b00144-e43d-4d70-88c8-53c4b44fd275)

### Instancias

En Nothyp, instanciar una clase significa crear un nuevo objeto basado en una clase particular. Esto implica que el nuevo objeto heredará las características y comportamientos definidos en la clase. La acción de instanciar una clase se realiza utilizando la palabra clave `DVI` seguida del nombre de la clase y los valores necesarios para inicializar el objeto.

**Ejemplo**:

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/1f6b6725-b419-480f-882c-bf6435af81c8)

En este ejemplo, se crea una instancia de la clase `Persona1` con el nombre `person1` y se inicializan los atributos `nombre` y `edad` con los valores `'Alice'` y `30` respectivamente. Esto crea un nuevo objeto `person1` que puede ser utilizado en el programa para representar a una persona con nombre y edad específicos.

### Ejemplo completo de automata: 

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/152330639/e4a31c72-687e-4199-a93c-7b0270cd69d5)

El código proporcionado define una clase `Sumador` en Nothyp que encapsula la lógica para realizar sumas. A continuación se explica cada parte del código:

1. Se define la clase `Sumador` utilizando la palabra clave `automata`.
2. En el constructor `Software`, se inicializa el atributo `resultado` en 0 para almacenar el resultado de las sumas.
3. Se define el método `sumar` que toma un número como parámetro y lo suma al resultado actual almacenado en `resultado`.
4. Se define el método `obtenerResultado` que devuelve el resultado actual almacenado en `resultado`.
5. Se crea una instancia de la clase `Sumador` llamada `sumador` utilizando la palabra clave `DVI`.
6. Se utilizan los métodos `Sumar` para sumar los números 5, 10 y 15 al resultado almacenado en `sumador`.
7. Finalmente, se utiliza el método `obtenerResultado` para obtener el resultado de las sumas realizadas y mostrarlo en pantalla.

En resumen, el código define una clase `Sumador` que permite realizar sumas y obtener el resultado de manera sencilla en Nothyp.







<!--

### Modificadores de Acceso

* Public

Public = SistemaOP

Para declarar una sentencia public, se utiliza la palabra reservada $\color{blue}{SistemaOP}$ Ejemplo:
````
automata usuario [
    sistemaop string nombre_
    sistemaop string apellidos_
]
````

* Private

Private = www

Para declarar una sentencia private, se utiliza la palabra reservada $\color{blue}{www}$ Ejemplo:
````
automata usuario [
    www string nombre_
    www string apellidos_
]
````



## Alcances de variables

El alcance de una variable se refiere a la parte del código en la que esa variable es visible y accesible.

* Variables Globales

Son aquellas declaradas fuera de cualquier función o bloque. Estas variables son accesibles desde cualquier parte del código.

var = ram

* Variables Locales

Son aquellas declaradas dentro de una función o bloque. Estas variables solo son accesibles dentro de esa función o bloque y utilizan la palabra clave que las variables locales.

var = ram

* Variables de Función

Las variables declaradas con ram dentro de una función tienen alcance de función, lo que significa que solo son accesibles dentro de esa función.

var = ram



## Métodos, parametros

* Método

La palabra clave servidor define al método para una clase.

Function = servidor
````
servidor saludar[
pantalla|’Hola! Mi nombre es: ‘|;nombreCompleto<nombre>;|’ Mi apellido es: ’|;nombreCompleto<apellido>
]

````

* Método estático

La palabra clave teclado define un método estático para una clase.

Static = teclado
````
Automata suma [
  // Método estático para sumar dos números
  teclado sum |a, b|_
    enchufe-> a ? b _
  ]
````

* Parámetros

Los parámetros son los nombres que aparecen en la definición de una función.

Nombre = modem
-->
