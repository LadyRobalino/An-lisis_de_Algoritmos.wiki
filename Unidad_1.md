# ANÁLISIS DE ALGORITMOS
# UNIDAD 1
## SEMANA 1

### ¿QUÉ SON LOS ALGORITMOS?

Es un conjunto de pruebas para efectuar algún calculo, bien sea a mano, más frecuentemente, en una 
máquina.

![image](https://github.com/user-attachments/assets/3c9f0078-ade5-4199-bdc7-10c452636c92)

Un algoritmo calcula una función f. La entrada es una variable independiente básica en relación a 
la que se producen las salidas del algoritmo, y también los análisis de tiempo y espacio.

Un ejemplo, se necesita clasificar una seceuncia de números en un orden creciente:

![image](https://github.com/user-attachments/assets/ae09837d-f877-4a45-9427-09519e35caa5)

***

### ALGORITMIA:
**-Estudio de algoritmos**

**-Ciencia que permite evaluar el efecto de factores externos sobre algoritmos disponibles.**

**-Ciencia que indica la forma de diseñar un nuevo algoritmo para una
tarea concreta.**

**-Tratamiento sistemático de técnicas fundamentales para el
diseño y análisis de algoritmos eficientes.**

EJEMPLO:

![image](https://github.com/user-attachments/assets/c2c497db-e38b-4c5d-8412-d2a7ba49c3d4)

-**En conclusión**

✦ La algoritmia estudia las propiedades de los algoritmos y nos ayuda a elegir la solución más 
adecuada en cada situación.

✦ En muchos casos, una buena elección ahorra tiempo y dinero.

✦ En algunos casos, una buena elección marca la diferencia entre poder resolver un problema y no 
poder hacerlo.

***

### EFICIENCIA

* Un algoritmo debe der rápido y usar la menor cantidad de recursos. Es una relación entre los 
recursos consumidos.

### EFICIENCIA DE ALGORITMOS

Pregunta:
✦ ¿Cómo decidir entre varios algoritmos cuál es el adecuado?

• Análisis de algoritmos:

✦ Enfoque empírico

✦ Enfoque teórico


***

### ANÁLISIS EMPIRÍCO DE ALGORITMOS

• Escribe el programa

• Incluye instrucciones para medir el tiempo de ejecución

• Ejecuta el programa con entradas de diferentes tamaños

• Representa gráficamente los resultados

Ejemplo:

* Dado un número n, desarrolle un método para sumar de 1 a n,

 Escribe el programa:


![image](https://github.com/user-attachments/assets/c83b06ac-2f38-47c2-b93f-5a5fbf9cbfe4)


### Desventajas:

✦ Es necesario implementar el algoritmo

✦ Los resultados pueden no ser indicativos para otras entradas

✦ Se requiere del mismo entorno para comparar dos algoritmos


***

### ANÁLISIS TEÓRICO DE ALGORITMOS

• Determinar matemáticamente la cantidad de recursos necesarios para cada uno de los algoritmos
 en función del tamaño de los casos considerados.

• Función de “Tiempo de ejecución”

• Toma en cuenta todas las entradas posibles 

• Pseudocódigo

• Define T(n) en función del tiempo de ejecución.

• Independencia con el entorno hardware/software

✦ Ejecución del tiempo de ejecución:

✦ Representar el tiempo de ejecución de un algoritmo en función del
tamaño de la entrada.

✦ T(n) = número de operaciones ejecutadas por un algoritmo para
procesar una entrada según el tamaño

✦ Las operaciones primitivas toman una cantidad constante de tiempo

✦ Reglas de estimaciones:

Secuencial, bucles, bucles anidados, If/else,

### Principio de invariancia: 

“Dos implementaciones distintas de un mismo algoritmo no diferirán en su eficiencia en más de 
alguna constante multiplicativa”.

✦ Sea: t1 (n) y t2 (n) segundos

✦ Entonces existen constantes positivas c y d, tales que:

✦ t1 (n) <= c t2 (n) y t2 (n) <= d t1 (n) siempre que n sea suficientemente grande.


***

### CASO MEDIO Y CASO PEOR

✦Tiempo y espacio pueden variar considerablemente entre dos ejemplares distintos del mismo tamaño.

✦ Ejemplo: ordenación por inserción y selección (texto base)

### ANÁLISIS

• Tipos de análisis:

✦ Peor caso: indica el mayor tiempo obtenido, teniendo en consideración todas las entradas posibles.

✦ Mejor caso: indica el menor tiempo obtenido, teniendo en
consideración todas las entradas posibles.

✦ Media: (Caso promedio), indica el tiempo medio obtenido,
considerando todas las entradas posibles

![image](https://github.com/user-attachments/assets/6da7bb90-ce64-4c25-9922-9721b7da205c)


EJEMPLO:

![image](https://github.com/user-attachments/assets/78527785-c061-435e-9ddd-56ee5eb369a5)


***

### NOTACIÓN

Teoría de conjuntos:

✦ Cardinalidad

✦ N = {0,1,2,3,...

Notación matemática
✦ Símbolos que se utilizan: 
![image](https://github.com/user-attachments/assets/5e2fe61c-e175-4b0a-8f66-4d4d88d13dc7)

✦ Cálculo proposicional

-Valores de verdad (verdadero o falso)

-Variable booleana

-Conjunción, disyunción, negación

-Construir fórmulas booleanas a partir de variables booleanas, constantes, conectivas y paréntesis

Enteros, Reales e intervalos:

✦ Z = {..., -2, -1, 0, 1, 2, ...}, N

• Funciones y relaciones

• Cuantificadores

• Sumas y productos

• Logaritmos


***

### DEMOSTRACIÓN

Para decidir el algoritmos más adecuado, es necesario:

✦ Establecer las propiedad matemáticas de los algoritmos

✦ Demostrar matemáticamente

✦ Dos técnicas útiles en Algoritmia:

_ Demostración por contradicción

_ Demostración por inducción matemática

### 1: DEMOSTRACIÓN POR CONTRADICCIÓN

• Prueba indirecta.

• Demostrar la veracidad de una sentencia demostrando que su negación da lugar a una contradicción.

• Ejemplo:

![image](https://github.com/user-attachments/assets/c222c5fd-793c-4418-a1cc-948c78e8f495)
![image](https://github.com/user-attachments/assets/eb1fdc63-77c6-46f1-945a-263e14489242)

### 2: DEMOSTRACIÓN POR INCLUSIÓN MATEMÁTICA

• Demostrar propiedades acerca de corrección y eficiencia de algoritmos.

• Determinar qué propiedades es preciso probar.

• Ejemplo:

![image](https://github.com/user-attachments/assets/b9050ec7-4681-4d5e-af02-c7200f3b2c57)


***

PRINCIPIO DE INDUCCIÓN MATEMÁTICA

• Es una técnica de demostración lógica muy utilizada en matemáticas, especialmente para probar
 afirmaciones que se aplican a todos los números naturales (o a una parte de ellos, a partir de cierto punto.

• Tres pasos:

✦ Caso base    ✦ Hipótesis de inducción   ✦ Demostración


***

### EFICIENCIA DE ALGORITMOS

• Qué tan bien resuelve un algoritmo un problema en
términos de tiempo y espacio (memoria):

Un algoritmo eficiente resuelve el problema más rápido, lo
cual es crucial cuando:

✦ El tamaño de los datos es muy grande.

✦ Se requiere una respuesta en tiempo real (por ejemplo, en videojuegos, transacciones bancarias, navegación GPS).

✦ El sistema tiene recursos limitados o muchos usuarios simultáneos.

• Ejemplo:

✦ Ordenar un millón de elementos con un algoritmo de eficiencia:

![image](https://github.com/user-attachments/assets/3f65702b-8242-409f-be1b-e76f3678568d)

✦ Puede hacer una diferencia de segundos frente a horas



