# Actividad 2 — Reporte de Buenas Prácticas y Documentación de Código

**Alumno:** Viveros Mejia Luar Antonio
**Grupo:** DSM-G3
**Fecha:** 14/ Enero
**Unidad:** 1

## 1. Objetivo del reporte
- poder identificar buenas practicas para el desarrollo profesional de sowtare
- 

## 2. Buenas prácticas de codificación
### 2.1 Nombres de variables
- Reglas: Mostrar nombres claros y significaticos
- evitar abrebiaturas que ouedan confundir
- tener codigo limpio y ordenado
- mantener el codigo segun el lenguaje
- usar el ingles de forma conciente
- Ejemplo:
-incorrcto java
int x = 5;
int y = 10;
int z = x + y;
System.out.println(z);
-correcto 
int numberOne = 5;
int numberTwo = 10;
int sum = numberOne + numberTwo;
System.out.println(sum);
-incorrecto phyton
def f(a,b): return a+b
- correcto
def add_numbers(a, b):
    return a + b


### 2.2 Comentarios
- Cuándo comentar:
- para poder señalar, decribir o explicar una clase, funcion o metodo
- para entender la logica que no es evidente a simple vista
- descrinir los valores y parametros de rentorno dentro del codigo
- Qué evitar:
- comentar codigos obvios para el desarrollador
- los comentarios desactualizados o fuera de lugar
- comentarion que repite lo que dice el codigo

### 2.3 Estructura del código
- Indentación:
mantener la identacion uniforme para tener una mejor legilibilidad del codigo
- Modularidad:
poder dividir el programa en fragmentos dividido en metodos pequeños, funciones y codigos reutilizables
- Evitar duplicidad:
reutilizar funciones en lugar de copiar el mimso codigo varias veces

## 3. Documentación del código
### 3.1 Estándares
- Estándar elegido:
java: javadoc
phyton: docstrings
- Elementos recomendados:
valores de entorno, descripsion general, valor de retorno y si aplica usar excepciones

### 3.2 Herramientas / enfoque
- README / generadores / extensiones:
Javadoc (java), Sphinx y pydoc (Phyton)
una de las extenciones mas utilizadas son Intellij, PyCharm vs code
- Ventajas:
- ayuda a facilitar y leer el codigo para tener mejor comprension
- permiten tener una documentacion automatica
- ayudan a tener un mejor trabajo en equipo

## 4. Ejemplos prácticos
### 4.1 Antes / Después (Ejemplo 1)
**Antes:**
 (Java)
int a = 5;
int b = 10;
int c = a + b;

**Después**
int firstNumber = 5;
int secondNumber = 10;
int sumResult = firstNumber + secondNumber;


### 4.2 Antes / Después (Ejemplo 2)

**Antes:**
(Phyton)

def f(x,y): return x*y



**Después**
def calculate_product(number_one, number_two):
    return number_one * number_two


### 4.3 Ejemplo de documentación
(java)
/**
 * Calculates the area of a rectangle.
 *
 * @param width width of the rectangle
 * @param height height of the rectangle
 * @return area of the rectangle
 */
public int calculateArea(int width, int height) {
    return width * height;
}
(Phyton)

def calculate_area(width, height):
    """
    Calculates the area of a rectangle.

    :param width: width of the rectangle
    :param height: height of the rectangle
    :return: area of the rectangle
    """
    return width * height


## 5. Recomendaciones finales

- Tener parcticas limpias y ordenadas desde imicio del desarrollo
- tener documentaciones del codigo mientras se programa
- tener los nombres claros y consistentes facil de ente der

## 6. Fuentes consultadas

1. Oracle Java Documentation

1. PEP 8 y PEP 257 — Python Software Foundation

1. Documentación oficial de Javadoc y Sphinx

 