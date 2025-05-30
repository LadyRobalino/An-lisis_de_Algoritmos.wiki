# 📘 ANÁLISIS DE ALGORITMOS  
## 🧩 UNIDAD 1 – SEMANA 1  

---

## 📑 ÍNDICE

1. [¿Qué son los algoritmos?](#qué-son-los-algoritmos)
2. [Algoritmia](#algoritmia)
3. [Eficiencia](#eficiencia)
4. [Eficiencia de algoritmos](#eficiencia-de-algoritmos)
5. [Análisis empírico](#análisis-empírico-de-algoritmos)
6. [Análisis teórico](#análisis-teórico-de-algoritmos)
7. [Caso medio y caso peor](#caso-medio-y-caso-peor)
8. [Notación matemática](#notación)
9. [Demostración](#demostración)
    - [Por contradicción](#1-demostración-por-contradicción)
    - [Por inducción matemática](#2-demostración-por-inclusión-matemática)
10. [Principio de inducción matemática](#principio-de-inducción-matemática)
11. [Resumen de eficiencia](#eficiencia-de-algoritmos-final)

---

## ¿QUÉ SON LOS ALGORITMOS?

Un algoritmo es un conjunto de pasos para efectuar un cálculo, bien sea a mano o, más comúnmente, en una máquina.

![image](https://github.com/user-attachments/assets/3c9f0078-ade5-4199-bdc7-10c452636c92)

📌 Un algoritmo calcula una función `f`. La entrada es una variable independiente, relacionada con las salidas y el análisis de tiempo y espacio.

### Ejemplo: Clasificar una secuencia de números en orden creciente

![image](https://github.com/user-attachments/assets/ae09837d-f877-4a45-9427-09519e35caa5)

---

## ALGORITMIA

- Estudio de algoritmos  
- Ciencia que evalúa el efecto de factores externos sobre algoritmos  
- Ciencia que diseña nuevos algoritmos para tareas concretas  
- Tratamiento sistemático para diseñar y analizar algoritmos eficientes

📌 Ejemplo:

![image](https://github.com/user-attachments/assets/c2c497db-e38b-4c5d-8412-d2a7ba49c3d4)

### Conclusión:

- La algoritmia estudia propiedades de los algoritmos y ayuda a elegir la mejor solución.  
- Una buena elección puede ahorrar tiempo y dinero.  
- A veces, es la diferencia entre resolver o no un problema.

---

## EFICIENCIA

Un algoritmo debe ser rápido y utilizar la menor cantidad de recursos posibles.  
Es una relación entre tiempo de ejecución y espacio utilizado.

---

## EFICIENCIA DE ALGORITMOS

### Pregunta clave:
> ¿Cómo decidir entre varios algoritmos cuál es el adecuado?

### Métodos:
- Enfoque empírico  
- Enfoque teórico  

---

## ANÁLISIS EMPÍRICO DE ALGORITMOS

### Pasos:
1. Escribe el programa  
2. Mide el tiempo de ejecución  
3. Ejecuta con entradas de distintos tamaños  
4. Grafica los resultados

📌 Ejemplo: Sumar de 1 a `n`

![image](https://github.com/user-attachments/assets/c83b06ac-2f38-47c2-b93f-5a5fbf9cbfe4)

### Desventajas:
- Se necesita implementar el algoritmo  
- No es representativo para todas las entradas  
- Requiere el mismo entorno para comparar

---

## ANÁLISIS TEÓRICO DE ALGORITMOS

- Analiza matemáticamente los recursos necesarios en función del tamaño de entrada  
- Usa pseudocódigo y define `T(n)` (tiempo de ejecución)  
- Independiente del entorno hardware/software  
- Considera todas las entradas posibles

### Principio de Invariancia

> "Dos implementaciones distintas de un mismo algoritmo no diferirán en eficiencia en más de una constante multiplicativa."

📐 Si `t₁(n)` y `t₂(n)` son los tiempos:
```math
∃ c, d > 0 : t₁(n) ≤ c⋅t₂(n) ∧ t₂(n) ≤ d⋅t₁(n), para n suficientemente grande
```

---

## CASO MEDIO Y CASO PEOR

- Tiempo y espacio pueden variar entre entradas del mismo tamaño  

📌 Ejemplo: ordenación por inserción y selección

### Tipos de análisis:
- **Peor caso**: tiempo máximo  
- **Mejor caso**: tiempo mínimo  
- **Caso promedio**: tiempo medio

![image](https://github.com/user-attachments/assets/6da7bb90-ce64-4c25-9922-9721b7da205c)

📌 Otro ejemplo:

![image](https://github.com/user-attachments/assets/78527785-c061-435e-9ddd-56ee5eb369a5)

---

## NOTACIÓN

### Teoría de conjuntos
- `N = {0, 1, 2, 3, ...}`  
- `Z = {..., -2, -1, 0, 1, 2, ...}`

### Notación matemática
- Símbolos comunes:

![image](https://github.com/user-attachments/assets/5e2fe61c-e175-4b0a-8f66-4d4d88d13dc7)

### Cálculo proposicional
- Valores: verdadero/falso  
- Variables booleanas  
- Conectores: ∧ (y), ∨ (o), ¬ (no), →, ↔  
- Construcción de fórmulas

### Otros elementos:
- Funciones y relaciones  
- Cuantificadores  
- Sumas y productos  
- Logaritmos  

---

## DEMOSTRACIÓN

Para elegir un algoritmo adecuado se requiere:
- Establecer propiedades matemáticas  
- Probarlas formalmente

### 1. DEMOSTRACIÓN POR CONTRADICCIÓN

- Demostración indirecta  
- Se prueba que la negación lleva a una contradicción

📌 Ejemplo:

![image](https://github.com/user-attachments/assets/c222c5fd-793c-4418-a1cc-948c78e8f495)  
![image](https://github.com/user-attachments/assets/eb1fdc63-77c6-46f1-945a-263e14489242)

---

### 2. DEMOSTRACIÓN POR INCLUSIÓN MATEMÁTICA

- Usada para demostrar propiedades de corrección y eficiencia  
- Basada en establecer propiedades lógicas con pasos formales

📌 Ejemplo:

![image](https://github.com/user-attachments/assets/b9050ec7-4681-4d5e-af02-c7200f3b2c57)

---

## PRINCIPIO DE INDUCCIÓN MATEMÁTICA

Usado para probar afirmaciones válidas para todos los números naturales.

### Tres pasos:
1. **Caso base**  
2. **Hipótesis de inducción**  
3. **Paso inductivo**

---

## EFICIENCIA DE ALGORITMOS (FINAL)

Un algoritmo eficiente resuelve problemas en menos tiempo y espacio, lo cual es crucial cuando:

- 📊 El volumen de datos es muy grande  
- 🕒 Se requiere respuesta en tiempo real (ej. videojuegos, GPS)  
- 🧠 Hay recursos limitados o alta concurrencia

📌 Ejemplo: ordenar 1 millón de elementos

![image](https://github.com/user-attachments/assets/3f65702b-8242-409f-be1b-e76f3678568d)

> Puede representar una diferencia entre segundos y horas
