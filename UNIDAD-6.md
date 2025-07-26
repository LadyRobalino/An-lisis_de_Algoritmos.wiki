# 📘 ANÁLISIS DE ALGORITMOS  
## 🧩 UNIDAD 6 – ALGORITMOS PROBABILISTAS

---

## 📑 ÍNDICE

1. [Algoritmos Probabilistas – Introducción](#algoritmos-probabilistas--introducción)
2. [Ejemplo Inicial: Tesoro, dragón, elfo](#ejemplo-inicial-tesoro-dragón-elfo)
3. [Características de los algoritmos probabilistas](#características-de-los-algoritmos-probabilistas)
4. [Deterministas vs Probabilistas](#deterministas-vs-probabilistas)
5. [Tiempos de ejecución](#tiempos-de-ejecución)
6. [Tipos y casos de algoritmos probabilistas](#tipos-y-casos-de-algoritmos-probabilistas)
7. [Concepto de probabilidad](#concepto-de-probabilidad)
8. [Generación de números pseudoaleatorios](#generación-de-números-pseudoaleatorios)
9. [Taller práctico](#taller-práctico)

---

## ALGORITMOS PROBABILISTAS – INTRODUCCIÓN

Un algoritmo probabilista es aquel que toma decisiones aleatorias durante su ejecución.  
Se utilizan cuando:

- El costo de evaluar todas las opciones es muy alto.
- No es necesario obtener siempre el mismo resultado.
- Se acepta una solución con cierto margen de error.

---

## EJEMPLO INICIAL: TESORO, DRAGÓN, ELFO

### Situación:

<img width="168" height="203" alt="image" src="https://github.com/user-attachments/assets/eb2dff2f-9eac-4190-a73d-436f7a477a88" />


- En A o B hay un tesoro de `x` lingotes de oro.
- Cada noche un dragón se lleva `y` lingotes.
- Viajar a A o B toma 5 días.
- En el punto O puedes esperar 4 días y resolver el misterio con una computadora.
- Un elfo ofrece darte la respuesta a cambio de 3 noches de dragón (`3y`).

### Análisis:

- Si esperas en O: obtienes `x - 9y`
- Si pagas al elfo: `x - 8y`
- Si lanzas una moneda:
  - Aciertas: `x - 5y`
  - Fallas: `x - 10y`
  - Valor esperado: `x - 7.5y` (mejor que otras opciones)

---

## CARACTERÍSTICAS DE LOS ALGORITMOS PROBABILISTAS

- Se permiten errores o repeticiones si la probabilidad es baja.
- Pueden dar diferentes resultados en ejecuciones distintas con los mismos datos.
- Se repite la ejecución si se produce un error (como bucle infinito o división por 0).
- Se incrementa la confiabilidad ejecutando múltiples veces.

---

## DETERMINISTAS VS PROBABILISTAS

| Característica | Algoritmo Determinista | Algoritmo Probabilista |
|----------------|-------------------------|-------------------------|
| Resultado      | Siempre el mismo        | Puede variar            |
| Error permitido| No                      | Sí, si es poco probable |
| Bucle infinito | No permitido            | Permitido si es raro    |
| Eficiencia     | Difícil de analizar     | Muy difícil de analizar |
| Uso de azar    | No                      | Sí                      |

---

## TIEMPOS DE EJECUCIÓN

### Tiempo promedio:
- Se aplica a algoritmos deterministas.
- Es el tiempo medio considerando todas las entradas posibles del mismo tamaño.

### Tiempo esperado:
- Se aplica a algoritmos probabilistas.
- Es el tiempo medio considerando las elecciones aleatorias internas en una misma entrada.

| Concepto         | Tiempo Promedio                 | Tiempo Esperado                    |
|------------------|----------------------------------|-------------------------------------|
| Tipo de algoritmo| Determinista                     | Probabilista                        |
| Variabilidad     | En la entrada                    | En el comportamiento interno        |
| Promedio sobre   | Todas las entradas posibles      | Todas las ejecuciones posibles      |
| Entrada          | Varía                            | Fija                                |
| Uso              | Evaluar rendimiento general      | Evaluar comportamiento esperado     |

---

## TIPOS Y CASOS DE ALGORITMOS PROBABILISTAS

### Casos comunes:

- Generación de números pseudoaleatorios
- Algoritmos de Monte Carlo
- Algoritmos de Las Vegas

---

## CONCEPTO DE PROBABILIDAD

La probabilidad se define como:


### Ejemplo:

Conjunto `{1, 2, 3, 4, 5, 6}`

- Probabilidad de sacar 1 o 6: `2 / 6 = 0.333`
- Probabilidad de sacar número par: `3 / 6 = 0.5`

Valores válidos de probabilidad:


---

## GENERACIÓN DE NÚMEROS PSEUDOALEATORIOS

Los números pseudoaleatorios:

- Son generados por algoritmos deterministas.
- Simulan aleatoriedad estadística.
- Se utilizan en algoritmos probabilistas, simulaciones, criptografía, etc.

---

### MÉTODO DEL GENERADOR CONGRUENCIAL LINEAL

Es el método más usado para generar secuencias pseudoaleatorias.

### Fórmula:



#### Donde:

- `Xₙ` es el valor actual (semilla inicial `X₀`)
- `a`, `c`, `m` son constantes cuidadosamente elegidas



## 🔚 CONCLUSIÓN

Los algoritmos probabilistas permiten resolver problemas complejos de forma más rápida, sacrificando precisión por eficiencia o simplicidad.  
Aunque su análisis es más complicado, su uso está justificado en contextos como:

- Criptografía  
- Simulación de eventos aleatorios  
- Optimización probabilística

---
