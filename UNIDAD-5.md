# 📘 ANÁLISIS DE ALGORITMOS  
## 🧩 UNIDAD 5 – DIVIDE Y VENCERÁS

---

## 📑 ÍNDICE

1. [¿Qué es Divide y Vencerás?](#qué-es-divide-y-vencerás)
2. [Búsqueda Binaria](#búsqueda-binaria)
3. [Ordenación](#ordenación)
   - [Ordenación por Fusión (Merge Sort)](#ordenación-por-fusión-merge-sort)
   - [Ordenación Rápida (QuickSort)](#ordenación-rápida-quicksort)
4. [Búsqueda de la Mediana](#búsqueda-de-la-mediana)
5. [Multiplicación de Matrices](#multiplicación-de-matrices)
6. [Exponenciación](#exponenciación)
7. [Talleres](#talleres)

---

## ¿QUÉ ES DIVIDE Y VENCERÁS?

Es una estrategia de diseño de algoritmos que:

1. **Divide** el problema en subproblemas más pequeños del mismo tipo.
2. **Conquista** resolviendo cada subproblema recursivamente.
3. **Combina** las soluciones para obtener la solución del problema original.

Este enfoque es aplicable a muchos algoritmos eficientes como Merge Sort, QuickSort, búsqueda binaria, etc.


<img width="647" height="233" alt="image" src="https://github.com/user-attachments/assets/4f19ab81-5987-4541-89e3-05b132661947" />


---

## BÚSQUEDA BINARIA

Es un algoritmo eficiente para buscar un elemento en una lista ordenada.  
Reduce el tamaño del problema a la mitad en cada paso.

### 🔍 Proceso:

1. Compara el elemento `x` con el valor medio de la lista.
2. Si `x` es menor, se repite la búsqueda en la mitad izquierda.
3. Si `x` es mayor, se repite en la mitad derecha.
4. Se repite hasta encontrar el valor o que el subarreglo esté vacío.

### ⏱️ Complejidad temporal:

- **Mejor caso:** `O(1)`  
- **Peor caso y promedio:** `Θ(log n)`

---

## ORDENACIÓN

La ordenación es un proceso fundamental en ciencias de la computación.  
El enfoque Divide y Vencerás se aplica ampliamente en algoritmos como Merge Sort y QuickSort.

---

### 🔁 ORDENACIÓN POR FUSIÓN (MERGE SORT)

Se basa en:

1. **Dividir** la lista en mitades.
2. **Ordenar** recursivamente cada mitad.
3. **Fusionar** las mitades ordenadas en una sola lista ordenada.

#### Ejemplo de pasos:

- Lista original: 54 26 93 17 77 31 44 55 20  
- Paso 1: Dividir en mitades  
- Paso 2: Aplicar recursivamente  
- Paso 3: Fusionar los resultados ordenados

<img width="359" height="215" alt="image" src="https://github.com/user-attachments/assets/3e07121a-5cb8-4b81-b1fa-c0854ec67cdc" />


#### Función de recurrencia:


### 📈 Complejidad:

- **Mejor caso:** `Θ(n log n)`  
- **Peor caso:** `Θ(n log n)`  
- **Estable y eficiente en datos grandes**

---

### ⚡ ORDENACIÓN RÁPIDA (QUICKSORT)

Divide la lista con base en un pivote:

1. Elige un pivote.
2. Particiona los elementos en menores y mayores que el pivote.
3. Aplica recursión en ambas sublistas.
4. Concatenar izquierda + pivote + derecha.

#### Ejemplo:

- Lista: 6 2 3 8 11 9 1 10 5 7 5 4 12  
- Selecciona un pivote (ej. 6)  
- Divide en menores [2 3 1 5 5 4], pivote [6], mayores [8 11 9 10 7 12]  
- Repite para cada parte

### 📈 Complejidad:

- **Promedio:** `O(n log n)`  
- **Peor caso:** `O(n²)` (cuando la lista ya está ordenada)  
- **Ventaja:** uso eficiente de memoria (en el lugar)

---

## BÚSQUEDA DE LA MEDIANA

La **mediana** es el valor medio de un conjunto ordenado.

- Si `n` es impar: el valor en la posición `(n+1)/2`
- Si `n` es par: el promedio de los dos valores centrales

💡 Existen algoritmos de búsqueda de la mediana en `Θ(n)` en el mejor caso con técnicas como "Median of Medians".

---

## MULTIPLICACIÓN DE MATRICES

### ✅ Multiplicación tradicional:

Para matrices `A (n×n)` y `B (n×n)`:



- Complejidad: `Θ(n³)`

---

### ✨ Algoritmo de Strassen

Reduce el número de multiplicaciones:

- Usa 7 multiplicaciones en lugar de 8
- Divide matrices en submatrices más pequeñas
- Eficiente para matrices grandes

#### Ejemplo (resumen de pasos):

1. Dividir las matrices en submatrices
2. Calcular productos parciales
3. Combinar los productos para obtener el resultado final

---

## EXPONENCIACIÓN

La **exponenciación rápida** permite calcular `xⁿ` en tiempo logarítmico.

### 🔢 Estrategia:

- Si `n` es par:  
  `xⁿ = (x^(n/2))²`  
- Si `n` es impar:  
  `xⁿ = x × (x^((n-1)/2))²`

### 📈 Complejidad:

- De `O(n)` tradicional → `O(log n)` con divide y vencerás


## 🔚 CONCLUSIÓN

La técnica de **Divide y Vencerás** es una de las más poderosas y fundamentales en el diseño de algoritmos. Permite resolver problemas complejos de forma eficiente y escalable.

---


