# 📘 ANÁLISIS DE ALGORITMOS

---

## 📑 ÍNDICE

- [🔹 Semana 6 – Estructuras de Control](#📅-semana-6--estructuras-de-control)
  - [🎯 ¿Qué son las estructuras de control?](#🎯-qué-son-las-estructuras-de-control)
  - [🔹 Estructuras Secuenciales](#🔹-estructuras-secuenciales)
  - [🔁 Bucle Para](#🔁-bucle-para)
  - [🔂 Bucle Mientras](#🔂-bucle-mientras)
  - [🌀 Recursión](#🌀-recursión)
- [📅 Semana 7 – Recurrencias](#📅-semana-7--recurrencias)
  - [🔍 ¿Qué son las recurrencias?](#🔍-qué-son-las-recurrencias)
  - [🛠️ Cómo resolver una recurrencia](#🛠️-cómo-resolver-una-recurrencia)
  - [📌 Pasos sugeridos](#📌-pasos-sugeridos)

---

## 📅 SEMANA 6 – ESTRUCTURAS DE CONTROL

### 🎯 ¿Qué son las estructuras de control?

✅ Son instrucciones que permiten **modificar el flujo de ejecución** de un algoritmo.  
🔄 Permiten que el algoritmo:
- Tome **decisiones**
- **Repita procesos**
- Siga una **secuencia ordenada**

---

### 🔹 Estructuras Secuenciales

🟦 Ejecutan instrucciones una tras otra, en el orden escrito.  
❌ No requieren condiciones ni decisiones.  
🧱 Son la base de estructuras más complejas.

📌 Ejemplo:
```plaintext
Leer A
Leer B
C ← A + B
Imprimir C
```

---

### 🔁 Bucle Para

♻️ Ejecutan un bloque de instrucciones un número determinado de veces.  
🧠 Se usan cuando **sabemos cuántas veces** repetir el ciclo.

📌 Ejemplo:
```plaintext
Para i ← 1 hasta n hacer
   Instrucción(es)
FinPara
```

---

### 🔂 Bucle Mientras

🔄 Ejecuta un bloque **mientras se cumpla** una condición.  
❓ Ideal cuando **no sabemos** cuántas veces se repetirá.

📌 Ejemplo:
```plaintext
x ← 1
Mientras x ≤ 5 hacer
   Imprimir x
   x ← x + 1
FinMientras
```

---

### 🌀 Recursión

📌 Técnica en la cual una función se **llama a sí misma** para resolver un problema.  
🧠 Útil cuando el problema se puede **dividir en subproblemas similares**.

#### 🧩 Elementos Clave:
- 🟢 **Caso base**: Detiene la recursión.
- 🟡 **Caso recursivo**: Llama a la función con una entrada modificada.

📌 Ejemplo – Factorial:
```plaintext
Función factorial(n)
   Si n = 0 entonces
      retornar 1
   Sino
      retornar n * factorial(n - 1)
FinFunción
```

📉 Variación Logarítmica:
> El contador se incrementa solo en potencias de 2:  
> i = 1, 2, 4, 8, 16, ..., 2^k  
> ✅ Donde k = log₂(n) →  
> **T(n) = O(log n)**

---

## 📅 SEMANA 7 – RECURRENCIAS

### 🔍 ¿Qué son las recurrencias?

🧮 Son expresiones matemáticas que **modelan el tiempo de ejecución** de algoritmos recursivos.  
🔁 Definen una función usando **una versión más pequeña de sí misma**.

📌 Ejemplo clásico:
> n! = n × (n − 1)!

---

### 🛠️ Cómo resolver una recurrencia

✅ Métodos comunes:
- Ecuación característica
- Inducción matemática
- Suposiciones inteligentes

---

### 📌 Pasos sugeridos

1. 🧮 Calcular los primeros valores  
2. 🧠 Identificar un patrón  
3. 🧾 Proponer una fórmula general  
4. 📏 Demostrar por inducción u otro método

---


---

🔚 **¡Fin de la unidad!**  

