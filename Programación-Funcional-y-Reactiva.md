# Higher Order Functions 
## Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método estable lo siguiente:

![image](https://github.com/user-attachments/assets/f8de2387-ea58-4343-82c1-28d87c87329a)

En donde: 

![image](https://github.com/user-attachments/assets/cd74edac-750e-4875-91f3-3d0421a00bef)

Un ejemplo de aproximación es el siguiente:

![image](https://github.com/user-attachments/assets/11930fe8-1c30-4d69-8891-0fb3195e56d6)

Utilizando los conceptos expuestos anteriormente debe: 

### Crear una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda
analizar lo siguiente:
#### 1. El tipo de dato que devolverá la función integración 
El tipo de valor que devuelve la función es un Double  
#### 2. ¿Cuáles son los parámetros que recibe la función?  
Los parámetros que que recibe la función es una función y dos valores de tipos double 

 ```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xar = (a + b) / 2.0
  (b - a)* (f(a) + 4 * f(xar) + f(b))/6.0
}
```

### 2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.

![image](https://github.com/user-attachments/assets/b055347a-f14d-4e04-8d2e-390302be8792)

 ```scala
val funcion1 = (x: Double) => -x * x + 8 * x - 12
```
![image](https://github.com/user-attachments/assets/f222bd57-8131-4a93-a06d-091594ff2244)

 ```scala
val funcion2 = (x: Double) => 3 * x * x
```
![image](https://github.com/user-attachments/assets/08625e66-a336-411a-b74f-fd685a48e4e9)

 ```scala
val funcion3 = (x: Double) => x + 2 * x * x - Math.pow(x, 3) + 5 * Math.pow(x, 4)
```
![image](https://github.com/user-attachments/assets/c1901d28-be17-4cfe-ba47-15559342d79c)
 ```scala
val funcion4 = (x: Double) => (2 * x + 1) / (x * x + x)
```
![image](https://github.com/user-attachments/assets/80524f31-d3ef-4eb6-b61c-88eb02891ff2)
 ```scala
val funcion5 = (x: Double) => Math.exp(x)
```
![image](https://github.com/user-attachments/assets/bfab4311-606e-44ac-a144-cb05e891582b)
 ```scala
val funcion6 = (x: Double) => 1 / (x - 1)
```
![image](https://github.com/user-attachments/assets/a2616305-0006-4beb-bd0e-d2efc24394fb)
 ```scala
val funcion7 = (x: Double) => 1 / (1 + x * x)
```

3. Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/user-attachments/assets/ae21e864-0bed-459f-8883-2ec4bbf990b5)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

 ```scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```
