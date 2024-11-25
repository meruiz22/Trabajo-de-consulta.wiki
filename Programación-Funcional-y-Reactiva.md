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
   val xar: Double = (a + b) / 2.0
  (b - a)* (f(a) + 4 * f(xar) + f(b))/6.0
}
```

### 2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.

![image](https://github.com/user-attachments/assets/b055347a-f14d-4e04-8d2e-390302be8792)

 ```scala
val funcion1: Double => Double = (x: Double) => -x * x + 8 * x - 12
val resultado1: Double = integracion(funcion1, 3.0, 5.0)
val error1 : Double= calcularError(7.33, resultado1)
```
![image](https://github.com/user-attachments/assets/f222bd57-8131-4a93-a06d-091594ff2244)

 ```scala
val funcion2 : Double => Double = (x: Double) => 3 * x * x
val resultado2: Double = integracion(funcion2, 0.0, 2.0)
val error2: Double = calcularError(8.0, resultado2)
```
![image](https://github.com/user-attachments/assets/08625e66-a336-411a-b74f-fd685a48e4e9)

 ```scala
val funcion3 : Double => Double = (x: Double) => x + 2 * x * x - Math.pow(x, 3) + 5 * Math.pow(x, 4)
val resultado3: Double = integracion(funcion3, -1.0, 1.0)
val error3: Double = calcularError(3.333, resultado3)
```
![image](https://github.com/user-attachments/assets/c1901d28-be17-4cfe-ba47-15559342d79c)
 ```scala
val funcion4 : Double => Double = (x: Double) => (2 * x + 1) / (x * x + x)
val resultado4: Double = integracion(funcion4, 1.0, 2.0)
val error4: Double  = calcularError(1.09861, resultado4)
```
![image](https://github.com/user-attachments/assets/80524f31-d3ef-4eb6-b61c-88eb02891ff2)
 ```scala
val funcion5 : Double => Double = (x: Double) => Math.exp(x)
val resultado5: Double = integracion(funcion5, 0.0, 1.0)
val error5: Double = calcularError(1.71828, resultado5)
```
![image](https://github.com/user-attachments/assets/bfab4311-606e-44ac-a144-cb05e891582b)
 ```scala
val funcion6 : Double => Double = (x: Double) => 1 / (x - 1)
val resultado6: Double = integracion(funcion6, 2.0, 3.0)
val error6: Double = calcularError(0.828427, resultado6)
```
![image](https://github.com/user-attachments/assets/a2616305-0006-4beb-bd0e-d2efc24394fb)
 ```scala
val funcion7 : Double => Double = (x: Double) => 1 / (1 + x * x)
val resultado7: Double = integracion(funcion7, 0.0, 1.0)
val error7: Double = calcularError(0.785398, resultado7)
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

## Funcion 

 ```scala
// Integración Simpson 1/3
def integracion(f: Double => Double, a: Double, b: Double): Double =
  val xar: Double = (a + b) / 2.0
  (b - a)* (f(a) + 4 * f(xar) + f(b))/6.0

// Función para calcular el error
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}


// Integral 1: ∫ 3,5 (-x^2 + 8x - 12) dx
val funcion1: Double => Double = (x: Double) => -x * x + 8 * x - 12
val resultado1: Double = integracion(funcion1, 3.0, 5.0)
val error1 : Double= calcularError(7.33, resultado1)


// Integral 2: ∫_0^2 3x^2 dx
val funcion2 : Double => Double = (x: Double) => 3 * x * x
val resultado2: Double = integracion(funcion2, 0.0, 2.0)
val error2: Double = calcularError(8.0, resultado2)


// Integral 3: ∫ -1,1 (x + 2x^2 - x^3 + 5x^4) dx
val funcion3 : Double => Double = (x: Double) => x + 2 * x * x - Math.pow(x, 3) + 5 * Math.pow(x, 4)
val resultado3: Double = integracion(funcion3, -1.0, 1.0)
val error3: Double = calcularError(3.333, resultado3)


// Integral 4: ∫ 12 (2x + 1) / (x^2 + x) dx
val funcion4 : Double => Double = (x: Double) => (2 * x + 1) / (x * x + x)
val resultado4: Double = integracion(funcion4, 1.0, 2.0)
val error4 = calcularError(1.09861, resultado4)


// Integral 5: ∫ 0,1 e^x dx
val funcion5 : Double => Double = (x: Double) => Math.exp(x)
val resultado5: Double = integracion(funcion5, 0.0, 1.0)
val error5: Double = calcularError(1.71828, resultado5)


// Integral 6: ∫ 2,3 1 / (x - 1) dx
val funcion6 : Double => Double = (x: Double) => 1 / (x - 1)
val resultado6: Double = integracion(funcion6, 2.0, 3.0)
val error6: Double = calcularError(0.828427, resultado6)


// Integral 7: ∫ 0,1 1 / (1 + x^2) dx
val funcion7 : Double => Double = (x: Double) => 1 / (1 + x * x)
val resultado7: Double = integracion(funcion7, 0.0, 1.0)
val error7: Double = calcularError(0.785398, resultado7)
```
