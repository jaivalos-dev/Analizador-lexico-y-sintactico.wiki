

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


## Declaración de Variables

Para declarar variables en nothyp, se utiliza la siguiente sintaxis:

| Tipo de dato     | Ejemplo                     | Explicación                               |
|------------------|-----------------------------|-------------------------------------------|
| Enteros          | `nombreVar ¡= n1`           | Se declara una variable de tipo entero.   |
| String           | `nombreVar ¡= 'hola'`      | Se declara una variable de tipo cadena de caracteres. |
| Valores booleanos| `nombreVar ¡= SSD or HDD`  | Se declara una variable de tipo booleano con los valores `SSD` (verdadero) o `HDD` (falso). |
| Flotantes        | `nombreVar ¡= n1`           | Se declara una variable de tipo flotante. |

En cada declaración, `nombreVar` es el nombre de la variable que estás creando y `n1` es el valor inicial que le asignas. La sintaxis `¡=` se utiliza para asignar un valor a una variable. Por ejemplo, en la declaración `nombreVar ¡= 'hola'`, la variable `nombreVar` se inicializa con el valor `'hola'`.


## Palabras claves de Nothyp 

### Control de flujo:

El control de flujo en nothyp se refiere a las estructuras y palabras clave utilizadas para controlar el orden de ejecución de las instrucciones en un programa. Las principales palabras clave de control de flujo en nothyp incluyen:

| Palabra Clave    | Descripción |
|------------------|-------------|
| **Condicionales**|             |
| `UTP`            | Se utiliza para ejecutar un bloque de código si una condición específica es verdadera. La condición se evalúa y si es verdadera, se ejecuta el bloque de código asociado. Si la condición es falsa, se omite el bloque de código o se ejecuta un bloque alternativo si se proporciona mediante la cláusula `FTP`. |
| `FTP`            | Se utiliza en conjunto con la condicional `UTP` para ejecutar un bloque cuando la condición de `UTP` es falsa. Esto significa que si la condición de `UTP` no se cumple, se ejecutará el bloque de código dentro de `FTP`. |

**Ejemplo de condicional:**


```
n1 numero_
n2 numero_
total numero_
encender <ejemplo_utp> [
    pantalla |‘Bienvenido’|_
    pantalla |’Ingrese un numero mayor a 0’|_
    enchufe -> n1_
    pantalla |’Ingrese otro numero mayor a 0’|_
    enchufe -> n2_
    utp n1 ->!= 1 [
        utp n2 ->!= 1 [
            total != n1 ? n2_
        ] ftp [
            pantalla |’numero ’|; n2 ;|’ no valido’|_
            reiniciar <ejemplo_utp>_
        ]	
    ] ftp [
        pantalla |’numero ’|; n1 ;|’ no valido’|_
        reiniciar <ejemplo_utp>_
    ]
]
apagar <ejemplo_utp>
```

![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/75461051/5d65d47b-430e-4255-b845-63ad51458130)


| Palabra Clave    | Descripción |
|------------------|-------------|
| **Ciclos**       |             |
| `Procesador`     | Esta estructura ejecuta un bloque de código para iterar sobre una secuencia de elementos, como listas, diccionarios, etc. La variable de control toma el valor de un elemento de la secuencia y se ejecuta un bloque de código asociado. |
| `HDMI`           | Esta estructura ejecuta un bloque de código mientras una condición específica sea verdadera. La condición siempre se evalúa antes de cada iteración de ciclo. Si la condición es verdadera, se ejecuta el bloque de código asociado. Luego, la condición se vuelve a evaluar. Si la condición sigue siendo verdadera, el ciclo se continúa ejecutando, se detiene cuando la condición se evalúa como falsa. |
| `DisplayPort`    | Esta estructura ejecuta un bloque de código al menos una vez y luego evalúa una condición para determinar si debe repetirse nuevamente. |
| `Desconectar`    | Se utiliza para salir de un bucle (`Procesador` o `HDMI`) antes de que se complete normalmente. |

**Ejemplo de ciclo `procesador`:**

```ruby
i numero_
encender <ejemplo_procesador> [
    pantalla |‘Bienvenido’|_
    procesador i ¡= 0, i <-!= 10, i ?? [ 
        pantalla |’Conteo de 0 a 10: ’|; i_
    ]
desconectar
]
apagar <ejemplo_procesador>
```
![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/75461051/332510e9-8161-4745-b58e-7fac7c8298fe)


**Ejemplo de ciclo `hdmi`:**

```html
contador numero_
encender <ejemplo_hdmi> [
    pantalla |‘Bienvenido’|_
    hdmi contador <-!= 10 [
        pantalla |’El valor del contador es:  ’|; contador_
        contador != contador ? 1
    ]
desconectar
]
apagar <ejemplo_hdmi>
```
![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/75461051/50c6ba61-28a1-4bc2-8452-e703fcd3d608)


**Ejemplo de ciclo `Display_port`:**

```js
contador numero_
encender <ejemplo_display_port> [
    pantalla |‘Bienvenido’|_
    contador = 0_
    display [
        pantalla |’El valor del contador ahora es: ’|; contador_
        port contador <-¡= 10
    ]
]
apagar <ejemplo_display_port>
```
![image](https://github.com/jaivalos-dev/Analizador-lexico-y-sintactico/assets/75461051/ab38091d-8225-4e9d-b836-be86a293fb6b)


| Palabra Clave    | Descripción |
|------------------|-------------|
| **Valores Booleanos**|          |
| `SSD`            | Representa el valor booleano verdadero. |
| `HDD`            | Representa el valor booleano falso. |

Estas palabras clave de control de flujo son fundamentales en la programación en nothyp y te permiten tomar decisiones y repetir acciones en función de ciertas condiciones. ¡Explora y experimenta con estas palabras clave para controlar el flujo de ejecución de tus programas en nothyp!

### Declaraciones de variables y funciones

| Palabra Clave    | Descripción |
|------------------|-------------|
| `Pantalla` | Nos permite imprimir un texto o un valor. |
| `Automata` | Si queremos crear una clase tendremos que crearla con el nombre de `automata`, esta se usara para definir una nueva clase definida por el usuario. |
| `Software` | Si queremos crear una clase tendremos que crearla con el nombre de `software`. |
| `Servidor` | Si queremos invocar un método tenderemos que hacerlo con la palabra `servidor`. |
| `Voip` | Utilizamos la palabra `Voip` para declarar una variable de tipo entero. |
| `Wifi` | Utilizaremos la palabra `wifi` para declarar una constante, por ejemplo PI. |


### Valor nulo 

| Palabra Clave    | Descripción |
|------------------|-------------|
| `IP` | Se usa para indicar la falta de un valor especifico en una variable, función o expresión. |

## Tipos de Datos

| Tipo Númerico   | Descripción |
|------------------|-------------|
| `Voip` | En este tipo se incluyen los numeros enteros (0 - 9)|
| `DNS` | En este tipo de dato se incluyen los numeros decimales (3.1416)|
| Tipo String | Descripción |
| `Http` | En este tipo de variable se incluyen todo el alfabeto de nuestro lenguaje. |
| Lista de datos |  Descripción |
| `TCP` | Usararemos `TCP` para declarar un lista de valores. |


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





## Modificadores de Acceso

* Public

Public = SistemaOP

Para declarar una sentencia public, se utiliza la palabra reservada <span class="blue-text">SistemaOP</span>. Ejemplo:
````
automata usuario [
    sistemaop string nombre_
    sistemaop string apellidos_
]
````

* Private

Private = Software

Para declarar una sentencia private, se utiliza la palabra reservada <span class="blue-text">Software</span>. Ejemplo:
````
automata usuario [
    software string nombre_
    software string apellidos_
]
````

## Clases, atributos, contructores e instancias

* Clases

Class = Automata

Para declarar una clase, se utiliza la palabra reservada <span class="blue-text">Automata</span>. Ejemplo:
````
Automata nombreCompleto <nombre texto, apellido texto, edad numero >[

]
````
* Sub clases

Extends = compilador

La palabra clave compilador es usada en declaraciones de clase o expresiones de clase para crear una clase hija. Ejmeplo:
````
Automata nombreCompleto [
 
Automata edad compilador nombreCompleto [
  ]
]
````

* Atributos

var = ram

Los atributos de un objeto se refieren a las variables que están asociadas a ese objeto y que pueden ser accesibles a través de la notación de punto.
````
ram != miVariable  != 5_
````

* Constructores 

Constructor = software 

Sólo puede haber un método especial con el nombre de "software" en una clase. Ejemplo:

````
software nombreCompleto[
	nombre != nombreCompleto<nombre>_
	apellido != nombreCompleto<apellido>_
	edad != nombreCompleto<edad>_
]

````
 
* Instancia

Se le llama instanciar una clase, crear un objeto o crear una instancia a la acción de crear un nuevo objeto basado en una clase particular. Esta acción la realizamos a través de la palabra clave DVI

new = DVI
````
ram person1 != DVI Persona1 |'Alice', 30|_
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

## Impresión de información a consola o a una ventana emergente

Imprimir 'Hello World' en Nothyp es realmente muy sencillo, como en idiomas similares para principiantes. Para imprimir algo en la consola solo necesitas usar la función "pantalla".

```python
pantalla|’ Hola Mundo’|_
```

Como puedes ver en el ejemplo anterior, cada línea de código debe terminar con un guión bajo "_", y cada vez que quieras imprimir algo en la consola o en una ventana emergente, debe estar dentro de barras verticales, "|", para determinar la longitud de la frase o texto que quieres imprimir.

## Enumeraciones

Al igual que en diferentes lenguajes, las enumeraciones sirven para representar un grupo de constantes en el lenguaje de programación. 
Para definir una enumeración en este lenguaje de programación, debe utilizar el módulo "puerto", como en el siguiente ejemplo:

```ruby
Puerto <Elemento>[
Fuego != 1_
Agua != 2_
Tierra != 3_
]
% Imprimiría “Fuego” %
pantalla|Elemento.1|_ 
% Imprimiría “1” %
pantalla|Elemento.1.Vale|_ 
```

## Bloques de código

Los bloques de código son secciones del código que se agrupan para ejecutarse como una unidad. Sirven para organizar el código, para evitar confusiones en la estructura y para controlar cómo se ejecuta el código. 

En Nothyp, los bloques de código se definen entre corchetes, "[" y "]", que sirven como símbolo de inicio y finalización. 
Cada parte del código que está dentro de los corchetes inicial y final está destinada a estar bajo la misma instrucción y pertenecer al mismo bloque del código.

A modo de ejemplo, así es como declaramos un "while" en Nothyp:

```js
hdmi contador <-!= 5 ejecutar[
	pantalla|’ Total de la suma: ’|; total_
	contador != contador ? 1
]
```
