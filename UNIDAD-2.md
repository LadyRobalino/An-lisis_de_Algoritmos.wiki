# Análisis de Algoritmos

## NOTACIÓN ASINTÓTICA

• Saber cómo crece el tiempo de ejecución, cuando el tamaño
de la entrada crece. Esto es la eficiencia asintótica del
algoritmo.

• “Asintótica” porque analiza el comportamiento de las
funciones en el límite, es decir, su tasa de crecimiento.

• Se describe por medio de una función cuyo dominio es, los
números naturales (Ν)

• La notación asintótica captura el comportamiento de la
función para valores grandes de N.

• El tiempo de ejecución de un algoritmo depende de cuánto tiempo le tome a una computadora ejecutar las líneas de código del algoritmo.

• DEPENDE DE:

• La velocidad de la computadora,

• El lenguaje de programación y el compilador

• Otros factores.

**Tiempo de ejecución en base a dos ideas:**

• ¿Cuánto tiempo se tarda el algoritmo, en términos del tamaño
de su entrada?

• Qué tan rápido crece una función con el tamaño de la entrada.
A esto lo llamamos la tasa de crecimiento del tiempo de
ejecución.
 
Para esto:

Tenemos que simplificar la función para extraer la parte más
importante y dejar de lado las partes menos importantes.

_Ejemplo:_

Supón que un algoritmo, que corre con un entrada de tamaño
n, se tarda 6n 2 + 100n + 300 instrucciones de máquina.

• Eliminar los términos no dominantes.

_Supón que un algoritmo, que corre_
_con un entrada de tamaño n, se_
_tarda 6n2 + 100n + 300_
_instrucciones de máquina. El_
_término 6n2 se vuelve más grande_
_que el resto de los términos, 100n +_
_300, una vez que n se hace_
_suficientemente grande, 20_
_aproximadamente._

![image](https://github.com/user-attachments/assets/4d34b5bb-dcff-4be6-b1bc-5e20c08537b1)

Diríamos que el tiempo de ejecución de este algoritmo
crece como n 2 , descartando el coeficiente 6 y los
términos restantes 100n + 300.

• En realidad no importa qué coeficiente usemos; siempre
que el tiempo de ejecución sean **2 + bn + c**, para algunos
números **a > 0, b, y c**, siempre habrá un valor de n para el
cual an 2 sea mayor que bn+c, y esta diferencia **aumenta**
**a medida que n aumenta.**

• Al descartar los términos menos
significativos y los coeficientes constantes,
podemos enfocarnos en la parte importante
del tiempo de ejecución de un algoritmo (su
tasa de crecimiento).

• Cuando descartamos los coeficientes
constantes y los términos menos
significativos, usamos notación asintótica.


***

## NOTACIÓN "PARA EL ORDEN DE"

• Métrica para determinar la eficiencia de los algoritmos.

• Por ejemplo, decir que el tiempo de ejecución T(n) de un
programas en O(n 2 ).

• Se lee: “o mayúscula de n al cuadrado” o tan solo “o de n al
cuadrado”.

• Significa: que existen constantes enteras positivas c y n 0 tales
que para n mayor o igual que n 0 , se tiene que: 
![image](https://github.com/user-attachments/assets/8355bc7f-74e6-4ce0-9baa-5b50883a66de)

• Se dice que **O(f(n)) define un "orden de complejidad”.**

• Así tendremos:

• Orden constante: **O(1)**

• Orden Logaritmico:** O(log n)**

• Orden Lineal: **O(n)**

• Orden cuadrático: **O(n 2 )**

• Orden exponencial. **O(a n) (a>2)**

• Orden factorial: **O(n!)**

• La mejor técnica para
diferenciar la eficiencia de
los algoritmos es el
estudio de los órdenes de
complejidad.

• En el análisis de
algoritmos se considera
usualmente el caso peor.

![image](https://github.com/user-attachments/assets/7b4a7c63-8487-4dea-abf5-a019379fb0a3)

**_Aspectos importantes:_**

• Si un programa se va a utilizar sólo algunas veces, el costo de
su escritura y depuración es el dominante, rara vez el tiempo
de ejecución influye en el costo total.

• Si se van a utilizar entradas pequeñas, la velocidad de
crecimiento de tiempo de ejecución puede resultar irrelevante.

• En algoritmos numéricos, la precisión y la estimación son tan
importantes como la eficiencia.

![image](https://github.com/user-attachments/assets/74602545-4445-4299-a38e-05d304823337)

Regla del máximo: 
![image](https://github.com/user-attachments/assets/2a2ce1c7-cd55-4a22-99f6-7633708a1622)

_**Ejemplo:**_

• Supónga que tiene 3 pasos específicos de una programa cuyos
tiempos de ejecución son:

![image](https://github.com/user-attachments/assets/01bf6110-0c07-46af-b100-020996016dd3)

• Entonces, el tiempo de ejecución de los dos primeros pasos
ejecutados en secuencia es:

![image](https://github.com/user-attachments/assets/1d481e55-8033-4b61-94bf-88604c8fd538)

• El tiempo de ejecución de los tres juntos es:

**En conclusión:**

El tiempo de ejecución de una secuencia 1ija de pasos, dentro de un factor
constante, es igual al tiempo de ejecución del paso con **mayor tiempo de**
**ejecución.**

• En raras ocasiones dos pasos pueden tener tiempos de
ejecución inusuales.

_**• Por ejemplo:**_

![image](https://github.com/user-attachments/assets/9e5fb229-c244-45fd-adb5-3f101b3b92ba)

_• Matemáticamente se representa:_

![image](https://github.com/user-attachments/assets/599db5d3-8b13-4291-83cb-a787ad64a64c)

El conjunto de todas las funciones 
![image](https://github.com/user-attachments/assets/d5d00eb8-6885-40a5-baf6-1bf88069c0df)

tales que 
![image](https://github.com/user-attachments/assets/21857bda-d90f-4080-a3c3-202f7a89e7c7)

para todo 
![image](https://github.com/user-attachments/assets/f561d609-26aa-4033-b68b-e88afa5a1919)

para una constante positiva real c y para un umbral entero 
![image](https://github.com/user-attachments/assets/e4a8d044-9671-4e9b-84db-c43e8a9cfdea)

Supongamos dos funciones T 1 (n) y T 2 (n) que son
representativos de dos algoritmos que solucionan un
mismo problema.
• Si

![image](https://github.com/user-attachments/assets/3b349f7f-5986-42de-acd1-7764d58f85e4)

• Entonces

![image](https://github.com/user-attachments/assets/42c55115-e9e5-4a66-9fd6-a5ca9dee40ae)

Concluye que T 2 (n) tiene mejor comportamiento computacional
que T 1 (n) para valores de n suficientemente grandes.

![image](https://github.com/user-attachments/assets/c14e7fb5-1e2d-463c-8898-8ee17400e61b)
![image](https://github.com/user-attachments/assets/229afccb-13cc-41ab-9fb8-58fcbde66b6a)

`Práctica:` 

Demostrar para valores n grandes

**Ejercicio**

![image](https://github.com/user-attachments/assets/e3568428-2a99-4eb3-8271-88f8cab31740)


***

# SEMANA 5

**Notación “para el orden de”**

![image](https://github.com/user-attachments/assets/0162437c-4338-4f53-af09-6f8ee3f5b282)
![image](https://github.com/user-attachments/assets/46b9f2fb-45eb-404f-9a5a-88ca166fea83)

EL f(n) ESTÁ EN EL ORDEN DE (t(n))?


***

**Notación**

• Regla del umbral

• 𝑡(𝑛) ∈ 𝑂(𝑓 𝑛 ) si y sólo si existe una constante real positiva,
para cada numero natural n.

• Regla de máximos:

• 𝑂 𝑓 𝑛 + 𝑔 𝑛 = 𝑂(𝑚á𝑥 𝑓 𝑛 , 𝑔 𝑛 )

***

**Notación Omega**

• La notación Ω(f(n)) se utiliza para describir una cota
inferior asintótica.

• Significa que el algoritmo no puede ejecutarse más
rápido que una cierta función f(n) en el mejor de los
casos, cuando el tamaño de la entrada es lo
suficientemente grande.

**• Definición formal:**

• Un algoritmo es Ω(f(n)) si existen constantes positivas d y n₀ tales
que, para todo n ≥ n₀, se cumple:

𝑇(𝑛) ≥ 𝑐𝑓(𝑛)

• Dónde:

• T(n) es el tiempo de ejecución del algoritmo para una entrada de tamaño n.

• d es una constante positiva

• n0 es el tamaño mínimo de entrada a partir del cual se cumple la
desigualdad.

• Permite establecer el mejor tiempo de ejecución posible
de un algoritmo.

• Es útil para establecer límites mínimos de eficiencia que
ningún algoritmo puede superar para cierto problema.

• También se usa para mostrar que ciertos problemas no
pueden resolverse más rápido que un cierto orden de
complejidad.

![image](https://github.com/user-attachments/assets/334ffec4-f763-41b4-a6a6-ba1c5838786e)


***

**Notación Theta**

![image](https://github.com/user-attachments/assets/d69c8f0e-7c4e-4205-a27d-ab89ebaf4224)

`**{𝑡: ℕ → ℝ !" |(∃𝑐, 𝑑 ∈ ℝ # ) ∀𝑛 ∈ ℕ [𝑑𝑓(𝑛) ≤ 𝑡(𝑛) ≤ 𝑐𝑓(𝑛)]}**`

***

**Notación Omega**

![image](https://github.com/user-attachments/assets/d44ae6da-8e2e-4659-a15b-3c104d22e572)

· El bucle se ejecuta exactamente n veces, independientemente de cualquier otro
factor.

· En cada iteración del bucle, se realiza al menos una operación (la adición y la
asignación).

Dado este comportamiento, podemos afirmar que el número de operaciones
realizadas por el algoritmo es al menos n. Por lo tanto, la función tiene una
complejidad de tiempo que es Q(n). Esto se puede formalizar diciendo que existe una
constante c (por ejemplo, c = 1) y un no (por ejemplo, no = 1), tal que para todo
n 2 n0, el número de operaciones es al menos c · n.

***

**Notación Theta**

• Se utiliza el símbolo Θ

• Acotar el tiempo de ejecución de un algoritmo tanto por
encima como por debajo mediante múltiplos reales
positivos posiblemente distintos de una misma función.

• `𝑡 𝑛` está en Theta de `𝑓(𝑛) o 𝑡 𝑛` está en el orden exacto
de `𝑓 𝑛`.

• Se denota: `𝑡 𝑛 ∈ Θ(𝑓 𝑛 )`

• `Θ 𝑓 𝑛 = 𝑂(𝑓 𝑛 ) ∩ Ω(𝑓 𝑛 )`

***

**Notación**

• Notación O

`• 𝑂 𝑓 𝑛 = {𝑡: ℕ → ℝ !" |(∃𝑐 ∈ ℝ # ) ∀𝑛 ∈ ℕ [𝑡(𝑛) ≤ 𝑐𝑓(𝑛)]}`

***

**Notación Omega**

`• Ω 𝑓 𝑛 = {𝑡: ℕ → ℝ !" |(∃𝑑 ∈ ℝ # ) ∀𝑛 ∈ ℕ [𝑡(𝑛) ≥ 𝑑𝑓(𝑛)]}`

***

** Notación Theta**

`• Θ 𝑓 𝑛 = 𝑂(𝑓 𝑛 ) ∩ Ω(𝑓 𝑛 )`
`• {𝑡: ℕ → ℝ !" |(∃𝑐, 𝑑 ∈ ℝ # ) ∀𝑛 ∈ ℕ [𝑑𝑓(𝑛) ≤ 𝑡(𝑛) ≤ 𝑐𝑓(𝑛)]}`

_**Ejemplos**_

• Dado el siguiente:

`𝑡 𝑛 = 2𝑛 + 10`

Determine si:

`𝑡 𝑛 ∈ 𝑂 𝑛 ?`

**Demostración**

• Regla del límite

• Nos permite comparar dos funciones en cuanto a la notación
asintótica se refiere.

• Se debe calcular el siguiente límite: 
![image](https://github.com/user-attachments/assets/45096343-6da5-4b60-8626-759892fa9309)

• Se dan 3 resultados:

![image](https://github.com/user-attachments/assets/f09ff3ae-9ef8-4183-a5d2-0c1fbe6fe529)

![image](https://github.com/user-attachments/assets/3c5c2753-9163-452c-9f85-20688425b40d)

![image](https://github.com/user-attachments/assets/35d84aa3-5d98-4065-9c74-ada3e95ba1ba)

Ejemplo
1. ¿Qué significa que el tiempo de ejecución de un
algoritmo está “en el orden excto de f(n)?
2. Demostrar que:
• 𝑇 𝑛 = 5 ∗ 2 $ + 𝑛 % está en el orden exacto de 2 $
























