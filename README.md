
# Quantum Graph Coloring

**Máster Universitario en Computación Cuántica** — Universidad Nebrija  
**Asignatura:** Modelos de Programación Cuántica  
**Modelo de computación:** Adiabático  
**Grupo:** 2  
**Curso académico:** 2026/2027

> **Estado del proyecto:** En desarrollo.

---

## 1. Descripción del proyecto

Este proyecto estudia el problema de coloreado de grafos (*Graph Coloring*) mediante modelos de optimización combinatoria formulados como **QUBO** (*Quadratic Unconstrained Binary Optimization*).

Se analizan y comparan distintas codificaciones binarias del problema y diferentes métodos de resolución clásicos y cuánticos utilizando **Python** y el ecosistema **D-Wave Ocean SDK**, con foco en:

- **One-Hot Encoding**
- **Logarithmic Encoding**

Para ambas representaciones se evalúan la calidad de las soluciones, la complejidad computacional, el número de variables binarias y la escalabilidad.

---

## 2. Objetivos

- Formular matemáticamente el problema de *Graph Coloring*.
- Transformar las restricciones y funciones objetivo en modelos QUBO.
- Implementar **One-Hot Encoding** y **Logarithmic Encoding**.
- Estudiar problemas con un número fijo de colores ($K$-coloreado / factibilidad).
- Estudiar la minimización del número de colores utilizados.
- Resolver instancias mediante algoritmos clásicos y cuánticos.
- Analizar el comportamiento de los modelos sobre grafos planos, no planos y aleatorios.
- Comparar la escalabilidad y el rendimiento de las distintas formulaciones.
- Ejecutar los modelos en hardware cuántico real de D-Wave.

---

## 3. Tecnologías utilizadas

| Tecnología | Finalidad |
| :--- | :--- |
| **Python** | Lenguaje de programación principal |
| **NumPy** | Construcción y manipulación matricial |
| **NetworkX** | Generación, clasificación y análisis de grafos |
| **Pandas** | Registro y análisis de resultados experimentales |
| **D-Wave Ocean SDK** | Modelado y resolución de problemas de optimización binaria |
| **dimod** | Representación de modelos binarios y ejecución de *samplers* |
| **Google Colab** | Entorno de experimentación |
| **Visual Studio Code** | Entorno de desarrollo |
| **Git y GitHub** | Control de versiones y colaboración |

---

## 4. One-Hot Encoding — $K$ constante

### 4.1. Definición del problema

Sea un grafo simple y no dirigido:

$$
G = (V,E)
$$

donde:

- $V$ es el conjunto de vértices.
- $E$ es el conjunto de aristas.
- $K$ es el número de colores disponibles.

El objetivo consiste en asignar un color a cada vértice de forma que todo vértice tenga exactamente un color y dos vértices adyacentes no compartan el mismo color.

### 4.2. Variables de decisión

Se define una variable binaria por cada par vértice-color:

$$
x_{u,c} \in \{0,1\}
$$

donde:

- $x_{u,c}=1$: el vértice $u$ recibe el color $c$.
- $x_{u,c}=0$: el vértice $u$ no recibe el color $c$.

El número total de variables binarias es:

$$
N = \lvert V\rvert \cdot K
$$

### 4.3. Función objetivo

Con el número de colores $K$ fijado de antemano, esta formulación evalúa la existencia de una coloración válida (problema de factibilidad), sin minimizar el número de colores empleados:

$$
\min f(x)=0
$$

### 4.4. Restricciones

**R1 (unicidad de color por vértice):** cada vértice debe tener exactamente un color.

$$
\sum_{c=0}^{K-1}x_{u,c}=1
\qquad \forall u\in V
$$

**R2 (restricción de adyacencia):** dos vértices adyacentes no pueden compartir el mismo color.

$$
\sum_{c=0}^{K-1}x_{u,c}x_{v,c}=0
\qquad \forall (u,v)\in E
$$

### 4.5. Hamiltoniano

Las restricciones se incorporan mediante términos de penalización no negativos:

$$
H(x)=A\,H_{R1}(x)+B\,H_{R2}(x)
$$

con:

$$
H_{R1}(x)=
\sum_{u\in V}
\left(\sum_{c=0}^{K-1}x_{u,c}-1\right)^2
$$

$$
H_{R2}(x)=
\sum_{(u,v)\in E}
\sum_{c=0}^{K-1}x_{u,c}x_{v,c}
$$

En la implementación actual se emplean penalizaciones unitarias ($A=B=1$). Como $H(x)\geq 0$ para toda asignación binaria, una configuración es factible si y solo si:

$$
H(x)=0
$$

### 4.6. Representación QUBO

El Hamiltoniano se expresa en forma cuadrática binaria mediante una matriz triangular superior $Q$:

$$
H(x)=x^TQx+\lvert V\rvert
$$

| Contribución / Caso | Valor en $Q$ / *Offset* |
| :--- | :---: |
| Términos lineales ($x_{u,c}^2\to x_{u,c}$) | $-1$ |
| Distintos colores del mismo vértice ($x_{u,c}x_{u,c'}$, $c\neq c'$) | $+2$ |
| Mismo color en vértices adyacentes ($x_{u,c}x_{v,c}$, $(u,v)\in E$) | $+1$ |
| Resto de interacciones | $0$ |
| *Offset* constante | $\lvert V\rvert$ |

### 4.7. Indexación de las variables binarias

Para mapear pares $(u,c)$ a un índice lineal $i\in\{0,\dots,\lvert V\rvert K-1\}$ se utiliza:

$$
i=uK+c
$$

La correspondencia inversa recupera el vértice y el color mediante división entera y módulo:

$$
u=\left\lfloor\frac{i}{K}\right\rfloor,
\qquad c=i\bmod K
$$

Esta indexación permite construir la matriz QUBO, decodificar muestras binarias y verificar las restricciones del problema.

---

## 5. Métodos de resolución

### ExactSolver

Método de búsqueda exhaustiva que evalúa las:

$$
2^{\lvert V\rvert K}
$$

configuraciones binarias posibles.

Garantiza encontrar el mínimo global, pero su coste exponencial limita su uso en la implementación actual a problemas de hasta **18 variables binarias**.

### Simulated Annealing

Metaheurística clásica inspirada en el recocido térmico, útil para instancias mayores sin enumerar todo el espacio de estados.

No garantiza encontrar el mínimo global.

Configuración actual:

| Parámetro | Valor |
| :--- | :---: |
| Número de lecturas (`num_reads`) | 100 |
| Número de barridos (`num_sweeps`) | 1000 |
| Semilla (`seed`) | 42 |

### Quantum Annealing

Resolución mediante recocido cuántico en hardware D-Wave, basado en la evolución temporal de un Hamiltoniano.

Su ejecución sobre una QPU real está prevista en fases posteriores del proyecto.

---

## 6. Experimentación

El código genera y resuelve automáticamente distintas familias de grafos de forma parametrizable, modificando el número de vértices, los colores disponibles y las propiedades estructurales:

- Grafos completos.
- Ciclos pares e impares.
- Grafos bipartitos completos.
- Grafos planos.
- Grafos no planos.
- Grafos aleatorios mediante el modelo Erdős-Rényi.

En la versión actual se han probado instancias de hasta **100 vértices** y **600 variables binarias**.

---

## 7. Métricas de evaluación

Los resultados se consolidan en tablas de **Pandas** para comparar métodos y configuraciones.

| Métrica | Descripción |
| :--- | :--- |
| **Grafo** | Identificador o familia del grafo evaluado |
| **Sampler** | Algoritmo o *solver* utilizado |
| **Vértices** | Número de vértices ($\lvert V\rvert$) |
| **Aristas** | Número de aristas ($\lvert E\rvert$) |
| **Colores disponibles** | Valor de $K$ |
| **Variables binarias** | Dimensión del vector binario |
| **Grafo plano** | Clasificación de planaridad del grafo |
| **Densidad** | Proporción de aristas existentes respecto al máximo posible |
| **Interacciones cuadráticas** | Número de términos cuadráticos no nulos |
| **Energía** | Mejor energía obtenida, incluyendo el *offset* |
| **Factibilidad** | Cumplimiento efectivo de las restricciones |
| **Tiempo de ejecución** | Tiempo de resolución y recuperación de la mejor muestra |

La factibilidad de cada solución se verifica de forma independiente al Hamiltoniano, comprobando directamente las restricciones del problema.

El tiempo de ejecución registrado actualmente no incluye la construcción de la matriz QUBO.

---

## 8. Escalabilidad y limitaciones

Con **One-Hot Encoding**, el número de variables crece linealmente respecto al número de vértices y al número de colores, manteniendo fijo el otro parámetro:

$$
N=\lvert V\rvert K
$$

La representación matricial densa presenta una complejidad espacial:

$$
\mathcal{O}\left((\lvert V\rvert K)^2\right)
$$

Supuestos actuales de la implementación:

- Grafos simples y no dirigidos, sin bucles ni autoaristas.
- Grafos con al menos un vértice.
- Vértices indexados mediante enteros consecutivos desde cero.
- Número entero positivo de colores ($K\geq 1$).
- Muestras binarias completas.

**Interpretación de la energía:**

Con `ExactSolver`, tras una búsqueda exhaustiva completa, una energía mínima estrictamente positiva certifica que no existe una coloración válida con ese número de colores.

Con `Simulated Annealing`, una energía positiva indica únicamente que no se ha encontrado una solución factible con los parámetros configurados.

---

## 9. Organización del repositorio

El flujo de trabajo sigue una estructura de ramas para integrar cambios de forma ordenada mediante *Pull Requests*.

| Rama | Finalidad |
| :--- | :--- |
| `main` | Versiones estables y revisadas |
| `develop` | Integración general del proyecto |
| `feature/one-hot` | Desarrollo de *One-Hot Encoding* |
| `feature/logarithmic` | Desarrollo de *Logarithmic Encoding* |

---

## 10. Ejecución del proyecto

Los *notebooks* pueden ejecutarse en **Google Colab** o en un entorno **Jupyter** local con Python y las dependencias del proyecto instaladas.

Para instalar las dependencias:

```bash
pip install -r requirements.txt
```

Para reproducir los experimentos, se recomienda ejecutar las celdas en orden desde un entorno limpio y ajustar los parámetros desde las celdas de configuración correspondientes.

---

**Universidad Nebrija** — Máster Universitario en Computación Cuántica

Proyecto académico en optimización combinatoria y computación cuántica · Grupo 2 · Curso **2026/2027**
