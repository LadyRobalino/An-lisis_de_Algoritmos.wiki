# 📘 ANÁLISIS DE ALGORITMOS  
## 🧩 UNIDAD 4 – ALGORITMOS VORACES

---

## 📑 ÍNDICE

1. [¿Qué son los algoritmos voraces?](#qué-son-los-algoritmos-voraces)
2. [Ventajas y desventajas](#ventajas-y-desventajas)
3. [Problemas comunes](#problemas-comunes)
   - [Problema del cambio de monedas](#problema-del-cambio-de-monedas)
   - [Árbol de recubrimiento mínimo](#árbol-de-recubrimiento-mínimo)
4. [Grafos](#grafos)
5. [Algoritmo de Kruskal](#algoritmo-de-kruskal)
6. [Algoritmo de Prim](#algoritmo-de-prim)
7. [Grafos dirigidos](#grafos-dirigidos)
8. [Talleres](#talleres)

---

## ¿QUÉ SON LOS ALGORITMOS VORACES?

Un **algoritmo voraz** es una estrategia que:

- Toma **decisiones óptimas locales** en cada paso  
- Es **rápido y eficiente**  
- Aplica en problemas de **optimización**
- No siempre garantiza una solución óptima global

> Siguen una **heurística voraz** con la esperanza de encontrar una solución global óptima a través de soluciones locales.

<img width="369" height="235" alt="image" src="https://github.com/user-attachments/assets/d492b8f8-dee4-4007-af55-1b830a48e295" />

---

## VENTAJAS Y DESVENTAJAS

### ✅ Ventajas

- Fáciles de implementar  
- Eficientes para muchos problemas  
- A veces encuentran soluciones óptimas  

### ❌ Desventajas

- No aplicables a todos los problemas  
- Óptimo local ≠ Óptimo global  
- Difícil encontrar la función de selección correcta

---

## PROBLEMAS COMUNES

### 🪙 Problema del cambio de monedas

> Dar una cantidad de cambio utilizando el menor número de monedas posible.


Estrategia:

- Seleccionar la moneda de mayor valor que no exceda el total restante  
- Repetir hasta llegar a cero

---

### 🌳 Árbol de recubrimiento mínimo

> Conectar todos los vértices de un grafo no dirigido con el menor costo posible y sin ciclos.

<img width="169" height="168" alt="image" src="https://github.com/user-attachments/assets/d09a5293-19e8-4950-9db8-212a44c1aa4d" />

Aplicaciones:

- Redes de distribución eléctrica  
- Redes de comunicación

---

## GRAFOS

### 🔗 ¿Qué es un grafo?

Un grafo `G = (V, E)` consiste en:

- `V`: conjunto de **vértices**  
- `E`: conjunto de **aristas** (pares de vértices)

Tipos:

- **No dirigido**: las conexiones no tienen sentido de dirección  
- **Dirigido**: las aristas tienen dirección `(v, w)`

---

## ALGORITMO DE KRUSKAL

> Algoritmo voraz para encontrar el árbol de recubrimiento mínimo en un grafo no dirigido.

### ⚙️ Pasos:

1. Ordenar todas las aristas por peso  
2. Agregar la arista más liviana que no forme un ciclo  
3. Repetir hasta conectar todos los vértices

<img width="624" height="257" alt="image" src="https://github.com/user-attachments/assets/5a1c2235-f22f-4740-9e8d-95f0f2ecd711" />
> Requiere una estructura de conjuntos disjuntos para detectar ciclos

---

## ALGORITMO DE PRIM

> Otro algoritmo para encontrar el árbol de recubrimiento mínimo, comenzando desde un vértice.

### ⚙️ Pasos:

1. Elegir un vértice inicial  
2. Agregar la arista más liviana que conecte un vértice visitado con uno no visitado  
3. Repetir hasta visitar todos los vértices

<img width="500" height="183" alt="image" src="https://github.com/user-attachments/assets/9f332741-b4c9-49c2-b30e-495824d6fd93" />

> Similar pero se enfoca en el árbol de recubrimiento.

---

## GRAFOS DIRIGIDOS

> En un **grafo dirigido**, cada arista tiene una dirección específica: `(v, w)`, donde `v` es la cola y `w` es la cabeza.

<img width="208" height="160" alt="image" src="https://github.com/user-attachments/assets/19cd7a7d-4544-4706-9f39-ca80b8b28e27" />

Características:

- Representan relaciones asimétricas  
- Usados en rutas, dependencias, flujos, etc.

---


> 📚 Esta unidad es clave para dominar técnicas eficientes de resolución de problemas de optimización. Los algoritmos voraces, aunque no perfectos, son una herramienta poderosa en programación competitiva y sistemas reales.
