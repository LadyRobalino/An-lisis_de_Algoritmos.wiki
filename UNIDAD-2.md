# 📘 UNIDAD 2 – Análisis de Algoritmos

---

## 📑 Índice

1. 🔍 [¿Qué es el análisis de algoritmos?](#-análisis-de-algoritmos)
2. 🧮 [Notación Asintótica](#-notación-asintótica)
   - 📈 [Crecimiento de funciones](#-crecimiento-de-funciones)
   - 📉 [Simplificación de expresiones](#-simplificación-de-expresiones)
   - 🧠 [Ejemplo práctico](#-ejemplo)
3. 🧠 [Factores que afectan el tiempo de ejecución](#-factores-que-afectan-el-tiempo-de-ejecución)
4. ⏱️ [Tasa de crecimiento](#-tasa-de-crecimiento)
5. 🏁 [Conclusión](#-conclusión)

---

## 🔍 Análisis de Algoritmos

El análisis de algoritmos permite entender **cómo crece el tiempo de ejecución** de un algoritmo cuando el **tamaño de la entrada aumenta**. Esto nos da una medida de su eficiencia, independientemente del lenguaje o máquina usada.

---

## 🧮 Notación Asintótica

La **notación asintótica** se utiliza para describir cómo se comporta una función cuando su entrada crece indefinidamente.

---

### 📈 Crecimiento de funciones

- Permite saber cómo crece el tiempo de ejecución.
- Se basa en funciones cuyo dominio son los números naturales (**ℕ**).
- Muestra el comportamiento **a gran escala** (para valores grandes de `n`).
- Se enfoca en la **tasa de crecimiento**.

🖼️ **Ilustración – Crecimiento de funciones:**

![Crecimiento de funciones](https://raw.githubusercontent.com/LadyRobalino/An-lisis_de_Algoritmos/main/images/crecimiento.png)

---

### 📉 Simplificación de expresiones

- Se eliminan las constantes y los términos no dominantes.
- Solo importa el **comportamiento dominante** cuando `n` tiende a infinito.

> Por ejemplo:  
> Si `T(n) = 6n² + 100n + 300`, al crecer `n`, el término `6n²` dominará a los demás.  
> Por eso, decimos que el tiempo de ejecución es del orden de **n²**.

🖼️ **Ejemplo visual de simplificación:**

![Simplificación de funciones](https://raw.githubusercontent.com/LadyRobalino/An-lisis_de_Algoritmos/main/images/simplificacion.png)

---

### 🧠 Ejemplo

`text`
`T(n) = 6n² + 100n + 300`


`Para n grande, 6n² > 100n + 300`

Se descartan los términos menos relevantes.

Resultado final: T(n) ∈ O(n²) (crece como n²)

***


🖼️ Representación del crecimiento de O(n²):

🧠 Factores que afectan el tiempo de ejecución

🖥️ Velocidad del hardware (procesador, memoria).

💻 Lenguaje de programación y compilador usado.

⚙️ Condiciones del sistema operativo o carga del sistema.

***


⏱️ Tasa de crecimiento

La eficiencia de un algoritmo se analiza desde dos perspectivas clave:

¿Cuánto tiempo tarda el algoritmo en ejecutarse según el tamaño de entrada n?

¿Qué tan rápido crece esa función cuando n aumenta?

Esto se conoce como eficiencia asintótica, y es crucial para elegir el algoritmo adecuado cuando se trabaja con grandes cantidades de datos.

🖼️ Comparación visual de diferentes órdenes de crecimiento:


***

### 🏁 Conclusión

La notación asintótica es una herramienta poderosa que permite medir y comparar la eficiencia de diferentes algoritmos, centrándose en el crecimiento del tiempo de ejecución cuando el tamaño de la entrada es grande.