# **ALGORITMOS** 15/03/2026



##### un algoritmo es un como una receta de cocina.



###### Ejemplo 



1. Buscar una taza
2. Poner café en la taza
3. Calentar agua
4. Verter agua en la taza
5. Revolver
6. FIN



##### Características



* Preciso: Cada paso debe estar claramente definido (sin ambigüedades)
* Finito: Debe terminar en algún momento (no puede ser infinito)
* Definido: Si sigues los pasos con los mismos datos, siempre obtendrás el mismo resultado



##### Analogía útil:



* Algoritmo = La receta escrita en papel (lógica)
* Java = Los ingredientes y utensilios específicos (herramientas)



##### TIPOS DE ALGORITMOS - SECUENCIAL

##### TIPOS DE ALGORTIMOS - CONDICIONALES



SE EJECUTAN UNOS TRAS OTROS, EN ORDEN.

algoritmos secuenciales ---> algoritmo para lavarse los dientes



\- Tomar el cepillo.

\- Poner pasta dental.

\- Cepillar los dientes.

\- Enjuagarse.

\- Guardar el cepillo.



##### otro ejemplo de algoritmos secuenciales



* Leer la base.
* Leer la altura.
* Multiplicar base × altura ÷ 2.
* Mostrar resultado.



##### Algoritmo para encender una computadora:



1\. 	Presionar el botón de encendido.

2\. 	Esperar que cargue el sistema operativo.

3\. 	Ingresar usuario y contraseña.

4\. 	Acceder al escritorio.

##### &#x20;

##### Algoritmo para calcular el promedio de tres notas:



1\. 	Leer nota1, nota2, nota3.

2\. 	Sumar las tres notas.

3\. 	Dividir entre 3.

4\. 	Mostrar el promedio.



###### EJERCICIOS 



###### Problema: Convertir dólares a pesos mexicanos.

###### Pasos del algoritmo:



\- Leer la cantidad en dólares.

\- Leer el tipo de cambio actual (ej. 1 USD = 17 MXN).

\- Multiplicar dólares × tipo de cambio.

\- Mostrar el resultado en pesos.



10 dólares 

tipo de cambio 17.93

10\*17.93

resultado = 179.3



###### Problema: Calcular el promedio de 3 calificaciones.

###### Pasos del algoritmo:



* Leer nota1, nota2 y nota3.
* Sumar las tres notas.
* Dividir la suma entre 3.
* Mostrar el promedio.



nota 1 = 10 nota2 = 10 nota3 =9

notas+nota2+nota3

10+10+9

29/3

promedio = 9.6



###### Problema: Calcular el área de un círculo.

###### Pasos del algoritmo:



* Leer el radio del círculo.
* Calcular área = π × radio².
* Mostrar el resultado.



radio =5 cm

formula  pi(3.1416)\*5(5)



25\*3.1416 cm2 





##### ¿Qué son los algoritmos condicionales?

##### Son aquellos en los que el flujo de ejecución depende de una condición.



• 	Si la condición se cumple (verdadero), se ejecuta un bloque de pasos.

• 	Si no se cumple (falso), se ejecuta otro bloque o se termina.





###### Ejemplos de Algoritmos Condicionales



###### 1\. Determinar si un número es par o impar

###### Pasos:

1\. 	Leer un número.

2\. 	Verificar si el número dividido entre 2 tiene residuo 0.

3\. 	Si el residuo es 0 → mostrar "El número es par".

4\. 	Si no → mostrar "El número es impar".



NUMERO X= 13

13/2= 6.5 

6.5 par no es 

6.5 impar si es



###### 2\. Calcular si un estudiante aprueba o reprueba

###### Pasos:



\- Leer la nota final del estudiante.

\- Si la nota ≥ 60 → mostrar "Aprobado".

\- Si la nota < 60 → mostrar "Reprobado".



80+70+60+50+100 = 360/5 = 72

si la nota ≥ 60 → mostrar "Aprobado " --->> APROBADO CALIFICACION 72

Si la nota < 60 → mostrar "Reprobado"



###### 3\. Verificar acceso a un sistema

###### Pasos:

1\. 	Leer usuario y contraseña.

2\. 	Si coinciden con los datos registrados → mostrar "Acceso permitido".

3\. 	Si no coinciden → mostrar "Acceso denegado".

Uso: Seguridad informática, aplicaciones web.



USUARIO 1 

CONTRASEÑA 123



USUARIO --1--

CONTRASEÑA --124- "Acceso denegado"



Usuario --1--

contraseña --123-- "Acceso permitido"



Los algoritmos condicionales permiten que el programa tome decisiones, lo que los hace mucho más útiles en la vida real que los secuenciales.



#### Son algoritmos que repiten un bloque de instrucciones mientras se cumpla una condición o hasta que se alcance un número determinado de repeticiones.



ejemplo



\- Iniciar contador en 1.

\- Mostrar el valor del contador.

\- Incrementar contador en 1.

\- Repetir mientras el contador ≤ 10.



ejemplo 2



\- Leer el valor de N.

\- Iniciar suma en 0 y contador en 1.

\- Mientras contador ≤ N:

\- Sumar contador a la suma.

\- Incrementar contador en 1.

\- Mostrar la suma total.



ejemplo 3



\- Leer contraseña ingresada por el usuario.

\- Mientras la contraseña ≠ "1234":

\- Mostrar "Contraseña incorrecta, intente de nuevo".

\- Leer nuevamente la contraseña.

\- Cuando sea correcta, mostrar "Acceso permitido".

















