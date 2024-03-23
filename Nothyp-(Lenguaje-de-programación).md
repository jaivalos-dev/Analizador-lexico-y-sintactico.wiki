Nothyp es un nuevo lenguaje de programación, inspirado en la necesidad de enseñar a la nueva generación a programar. 

## Lenguaje

## Alfabeto

## Declaración de Variables

## Palabras claves### ## 

## Tipos de Datos

## Operadores

* Asignación
* Aritméticos
* Igualdad y relacionales

## Sentencias de control

## Ciclos

## Modificadores de Acceso
Javier2
## Clases, atributos, contructores e instancias

* Clases

Class = Automata

Para declarar una clase, se utiliza la palabra reservada Automata.

* Sub clases

Extends = compilador

La palabra clave compilador es usada en declaraciones de clase o expresiones de clase para crear una clase hija.

* Atributos

var = ram

Los atributos de un objeto se refieren a las variables que están asociadas a ese objeto y que pueden ser accesibles a través de la notación de punto.

* Constructores 

Constructor = software 

Sólo puede haber un método especial con el nombre de "software" en una clase.
 
* Instancia

Se le llama instanciar una clase, crear un objeto o crear una instancia a la acción de crear un nuevo objeto basado en una clase particular. Esta acción la realizamos a través de la palabra clave DVI

new = DVI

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

* Método estático

La palabra clave teclado define un método estático para una clase.

Static = teclado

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
