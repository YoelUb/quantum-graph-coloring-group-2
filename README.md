# Quantum Graph Coloring

**Universidad Nebrija · Máster Universitario en Computación Cuántica**  
Modelos de Programación Cuántica · Modelo adiabático · Grupo 2 · Curso 2026/2027

[Cuadernos y datos](#cuadernos-y-datos) · [Resultados](#resultados) · [Ejecución](#ejecución) · [Modelos matemáticos](#modelos-matemáticos) · [Reproducibilidad](#reproducibilidad) · [Conclusiones](#conclusiones)

**¿Por qué un grafo de 10.000 aristas necesitó solo 4 qubits físicos y uno de 200 aristas necesitó 409?** Los dos tenían 200 vértices y se podían colorear con dos colores. En el bipartito completo, la CPU pudo agrupar cada partición en un solo vértice. En el ciclo, los 200 vértices llegaron al modelo de optimización.

Este proyecto estudia cómo influyen la estructura del grafo, la codificación binaria y el preprocesamiento clásico en el coste de resolver el problema de coloreado de grafos (*Graph Coloring*).

Formulamos el problema como **optimización binaria cuadrática sin restricciones** (*Quadratic Unconstrained Binary Optimization*, QUBO). Comparamos el recocido simulado en CPU (*Simulated Annealing*, SA) con el recocido cuántico en un procesador de D-Wave (QPU).

## Cuadernos y datos

| Estudio | Pregunta experimental | Implementación | Resultados |
| --- | --- | --- | --- |
| **V1 · One-Hot con K fijo** | ¿Existe una coloración válida con hasta K colores? | [Cuaderno V1](one_hot/One_Hot_Graph_Coloring_K%28cte%29.ipynb) | [Excel V1](docs/One-hot/RESULTS/One_Hot_K_Constante_Resultados_Finales.xlsx) |
| **V2 · Minimización directa** | ¿Cuántos colores usa el mejor coloreado al ofrecer 5 o 10? | [Cuaderno V2](one_hot/One_Hot_Minimize_Colors_QUBO.ipynb) | [Excel V2](docs/One-hot/RESULTS/One_Hot_Minimize_Colors_Resultados_Final_QUBO.xlsx) |
| **V2 · Paleta amplia** | ¿Cómo cambia la calidad de la solución al ofrecer 100 colores? | [Cuaderno K=100](one_hot/One_Hot_Minimize_Colors_QUBO%28k=100%29.ipynb) | [Excel de SA](docs/One-hot/RESULTS/One_Hot_Minimize_Colors_Resultados_K100.xlsx) |
| **V3 · Método híbrido** | ¿Qué puede simplificar la CPU antes de enviar el problema al muestreador? | [Cuaderno V3](one_hot/One_Hot_Minimize_Colors_Hibrido.ipynb) | [Excel V3](docs/One-hot/RESULTS/One_Hot_Minimize_Colors_Resultados_Mixto_Final.xlsx) |
| **Logarítmica · XNOR** | ¿Cuánto cuesta convertir las comparaciones de bits a QUBO? | [Cuaderno logarítmico](log_encoding/LogEncodingGraphColoring.ipynb) | Tablas y figuras del cuaderno |
| **Logarítmica · Potencias de dos** | ¿Qué cambia cuando todos los códigos binarios son colores válidos? | [Estudio en base dos](log_encoding/LogEncoding_Base2_Study.ipynb) | Experimento configurado, sin salidas guardadas |

Los [ensayos exploratorios](docs/One-hot/RESULTS/EXPERIMENTALES/) se conservan por separado. Las tablas siguientes utilizan los Excel principales y las salidas guardadas del cuaderno logarítmico.

## Resultados

### Cuatro grafos de 200 vértices

En V3, cada método realizó tres repeticiones de 100 lecturas por grafo. Las aristas corresponden al grafo original. Las variables binarias y los qubits físicos corresponden al problema que quedó tras la reducción clásica.

| Grafo | Aristas | Vértices tras reducir | Variables QUBO | Qubits físicos | Válidas SA | Válidas QPU |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Ciclo | 200 | 200 | 400 | 409 | 1/300 | **124/300** |
| Rueda | 398 | 199 | 597 | 720 | 300/300 | 295/300 |
| Bipartito completo $K_{100,100}$ | 10.000 | 2 | 4 | 4 | 300/300 | 300/300 |
| Erdős–Rényi con $p=0{,}02$ | 376 | 197 | 591 | 3.387 | 9/300 | 0/300 |

- **Ciclo.** Los dos métodos encontraron el óptimo de dos colores. La diferencia estuvo en la frecuencia con la que lo alcanzaron.
- **Rueda.** La CPU reservó un color exclusivo para el centro. La QPU recibió el ciclo impar exterior de 199 vértices con tres colores. La reconstrucción produjo una coloración óptima de cuatro colores.
- **Bipartito completo.** Los vértices de cada partición tienen los mismos vecinos. El grafo reducido consta de dos vértices unidos por una arista.
- **Aleatorio.** La cadena más larga alcanzó 24 qubits físicos, frente a 3 en la rueda. Dos QUBO de tamaño lógico parecido requirieron recursos físicos muy distintos.

### Comparación entre SA y QPU

Una **lectura** es una muestra del modelo. Una **repetición** agrupa 100 lecturas de una misma configuración y tiene éxito si al menos una es válida.

Para comparar los métodos, emparejamos las filas por grafo, colores disponibles y repetición. Cada fila de la tabla utiliza los mismos casos para ambos métodos.

| Versión | Casos comunes | Repeticiones con éxito en SA | Repeticiones con éxito en QPU | Lecturas válidas SA | Lecturas válidas QPU |
| --- | ---: | ---: | ---: | ---: | ---: |
| V1 | 32 | 93/96 | 62/96 | 93,93 % | 42,32 % |
| V2 | 29 | 84/87 | 42/87 | 89,11 % | 21,60 % |
| V3 | 12 | 34/36 | 33/36 | 67,69 % | 71,61 % |

En V1 y V2, cada caso es un par grafo–paleta. De los 36 pares previstos, la búsqueda de *embedding* terminó sin éxito en 4 casos de V1 y 7 de V2. Los porcentajes de ambas filas describen conjuntos distintos.

En V3 llegaron a la QPU 12 de los 18 grafos. En los seis aleatorios con $p=0{,}10$ o $p=0{,}20$ no se encontró *embedding* en el primer intento de $K$. Estos casos se registran aparte de las ejecuciones con cero lecturas válidas.

> [!NOTE]
> En las 12 instancias comunes de V3, las cotas clásicas ya coincidían. La tarea del muestreador fue encontrar una asignación válida con el mínimo conocido. SA lo consiguió en 12 de 12 grafos y la QPU en 11 de 12. La QPU acumuló más lecturas válidas, 2.578 frente a 2.437, sobre 3.600 por método.

### ¿Cuándo se consigue minimizar?

En el **ciclo de 10 vértices con cinco colores disponibles**, V1 y V2 responden a preguntas diferentes.

| Medida | V1 | V2 con holguras |
| --- | ---: | ---: |
| Variables binarias | 50 | 105 |
| Interacciones cuadráticas del modelo | 150 | 300 |
| Qubits físicos utilizados | 75 | 240 |
| Longitud máxima de cadena | 2 | 8 |
| Objetivo | Eliminar infracciones | Minimizar colores activos |

En V1 ambos métodos alcanzaron energía corregida cero en las tres repeticiones. En V2, los mejores coloreados de SA emplearon 3, 3 y 3 colores. La QPU obtuvo 3, 3 y 2. En la tercera repetición alcanzó el número cromático del ciclo.

El ensayo con **100 colores disponibles** muestra por qué conviene medir también la distancia al óptimo. En el ciclo de 50 vértices, SA encontró una solución de 31 colores. Dejó libre el 69 % de la paleta, pero empleó 29 colores más de los necesarios.

### El coste de la codificación logarítmica

Con 24 vértices y seis colores, cada vértice necesita tres bits para representar su color. El número de variables auxiliares depende de las aristas y de la conversión a grado dos.

| Grafo | Aristas | Variables de V1, por fórmula | Bits de color en logarítmica | Variables totales del QUBO logarítmico |
| --- | ---: | ---: | ---: | ---: |
| Ciclo de 24 vértices | 24 | 144 | 72 | 264 |
| Bipartito completo $K_{12,12}$ | 144 | 144 | 72 | 1.104 |

La representación del color ocupa la mitad de bits en ambos casos. Al incluir las auxiliares, el QUBO logarítmico de estas dos instancias supera en tamaño al modelo One-Hot de factibilidad.

## Ejecución

> [!IMPORTANT]
> V1 inicializa directamente la QPU. Los cuadernos principales de V2 y V3 están guardados con `USE_QPU = True`. Revisa la configuración antes de ejecutar todas las celdas. Las llamadas al hardware real consumen tiempo de acceso de D-Wave Leap.

### Instalación local

La rama `develop` contiene los cuadernos y los resultados. En macOS o Linux puedes crear un entorno aislado con Python 3.

```bash
git clone --branch develop https://github.com/YoelUb/quantum-graph-coloring-group-2.git
cd quantum-graph-coloring-group-2
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab openpyxl sympy
python -m jupyter lab
```

[requirements.txt](requirements.txt) incluye NumPy, NetworkX, pandas, Matplotlib, dimod y D-Wave Ocean SDK. Añadimos JupyterLab para abrir los cuadernos, openpyxl para Excel y SymPy para las expresiones simbólicas del cuaderno logarítmico.

En VS Code, selecciona el intérprete de `.venv` como kernel. En Google Colab puedes utilizar las celdas de instalación de One-Hot. Las descargas mediante `google.colab.files` son específicas de Colab.

### Primera prueba en CPU

Abre el [cuaderno V2](one_hot/One_Hot_Minimize_Colors_QUBO.ipynb). Antes de ejecutar la celda de configuración, ajusta estos parámetros.

```python
USE_QPU = False
NUM_READS = 100
REPS = 3
SEED = 42
```

En la celda de experimentación, sustituye las listas originales por una batería pequeña.

```python
sizes = [10]
K_values = [5]
probabilities = [0.10]
```

Ejecuta las celdas en orden hasta la comparativa. Obtendrás cuatro grafos y tres repeticiones por grafo. En el ciclo, comprueba si alguna muestra factible utiliza dos colores.

<details>
<summary><strong>Configuración de cada cuaderno y acceso a la QPU</strong></summary>

- **V1.** Para usar solo CPU, omite la celda de `DWaveSampler` y la creación de `qpu_sampler` dentro del bucle. Deja `samplers = [sa_sampler]`. En local, omite la descarga de Colab y guarda el DataFrame con `df.drop(columns=["Mejor muestra"]).to_excel("resultados_v1.xlsx", index=False)`.
- **V2.** Con `USE_QPU = True` se ejecutan SA y QPU sobre el mismo QUBO. Para reproducir la batería principal usa `sizes = [10, 20, 50]`, `K_values = [5, 10]` y `probabilities = [0.02, 0.10, 0.20]`.
- **V2 con paleta amplia.** El Excel publicado contiene únicamente SA con `K_values = [100]`. El cuaderno incluye también 200 en la lista de colores. Mantén `USE_QPU = False` para este ensayo.
- **V3.** Ejecuta primero con `USE_QPU = False`. En la misma sesión, cambia a `True` y vuelve a ejecutar la configuración, los experimentos, la comparativa y la exportación. Si se reinicia la sesión, la configuración publicada espera un Excel previo de SA con 153 filas en `~/Downloads/One_Hot_Minimize_Colors_Resultados_Mixto.xlsx`. La exportación final usa la carpeta `~/Downloads`.
- **Logarítmica.** Las dos últimas celdas del cuaderno principal contienen las baterías con seis colores. El estudio de potencias de dos se ejecuta en su propio cuaderno.

Para acceder al hardware, introduce el token de Leap cuando lo solicite `getpass`. Mantén las credenciales fuera del código, las salidas y los commits.

</details>

## Modelos matemáticos

Sea $G=(V,E)$ un grafo simple no dirigido con $n=\lvert V\rvert$ vértices y $M=\lvert E\rvert$ aristas. Los vértices se numeran desde cero. Para una paleta de $K$ colores, una coloración válida es una función

$$
f:V\longrightarrow\{0,\ldots,K-1\},
\qquad f(u)\ne f(v)\quad\forall\,\{u,v\}\in E.
$$

El **número cromático** $\chi(G)$ es el menor $K$ para el que existe esa función. En V1 y V2, $K$ permanece fijo dentro de cada QUBO. V1 busca factibilidad y V2 añade un coste por cada color activado. En V3, la CPU puede cambiar $K$ entre intentos.

### V1 · Factibilidad One-Hot

La variable binaria $x_{u,c}$ vale uno cuando el vértice $u$ recibe el color $c$. Cada vértice dispone de un bloque de $K$ bits. El índice lineal es $i=uK+c$ y la operación inversa es `divmod(i, K)`.

La primera restricción exige exactamente un color por vértice. La segunda penaliza que dos extremos de una arista compartan color.

$$
R_1(x)=\sum_{u\in V}\left(\sum_{c=0}^{K-1}x_{u,c}-1\right)^2
$$

$$
R_2(x)=\sum_{\{u,v\}\in E}\sum_{c=0}^{K-1}x_{u,c}x_{v,c}
$$

Con pesos unitarios y una matriz triangular superior $Q$, la energía de V1 es

$$
H_1(x)=R_1(x)+R_2(x)=x^TQx+n.
$$

Ambas penalizaciones son no negativas. Por tanto, **$H_1=0$ equivale a una coloración válida**. Dos coloraciones válidas que empleen cantidades distintas de colores tienen la misma energía.

<details>
<summary><strong>Coeficientes de la matriz QUBO y conversión a Ising</strong></summary>

Al expandir el cuadrado se utiliza la identidad binaria $x_i^2=x_i$. Cada par de variables aparece una sola vez en la parte triangular superior.

| Contribución | Valor |
| --- | ---: |
| Diagonal de cada asignación | $-1$ |
| Dos colores distintos del mismo vértice | $+2$ |
| Mismo color en vértices adyacentes | $+1$ |
| Resto de interacciones | $0$ |
| Constante que se recupera al evaluar la energía | $n$ |

Para un QUBO general $H(z)=z^TQz+d$, el cambio $z_i=(1+\sigma_i)/2$ con $\sigma_i\in\{-1,+1\}$ da la representación de Ising

$$
H(\sigma)=d'+\sum_i h_i\sigma_i+\sum_{i<j}J_{ij}\sigma_i\sigma_j,
$$

$$
J_{ij}=\frac{Q_{ij}}{4},\qquad
h_i=\frac{Q_{ii}}{2}+\frac{1}{4}
\left(\sum_{j<i}Q_{ji}+\sum_{j>i}Q_{ij}\right).
$$

La constante $d'$ desplaza las energías sin cambiar qué configuraciones las minimizan. Los cuadernos One-Hot entregan la matriz directamente a `sample_qubo`.

</details>

### V2 · Minimización directa del número de colores

Añadimos una variable de activación $y_c$ por color. Un vértice solo puede utilizar un color activo, por lo que $x_{u,c}\le y_c$. La formulación experimental introduce una holgura binaria $s_{u,c}$ para escribir la igualdad

$$
x_{u,c}+s_{u,c}=y_c.
$$

El objetivo y las tres restricciones se integran en un único QUBO.

$$
H_2(x,s,y)=
\sum_{c=0}^{K-1}y_c
+A R_1(x)+B R_2(x)
+C\sum_{u,c}(x_{u,c}+s_{u,c}-y_c)^2.
$$

Con $A=B=C=K+1$, una sola infracción cuesta más que activar toda la paleta. Si $K\ge\chi(G)$, el mínimo global de esta energía, incluida la constante $An$, es $\chi(G)$. Un muestreador heurístico puede devolver una solución de mayor energía.

**Activar y utilizar un color son operaciones distintas.** Una muestra puede tener $y_c=1$ sin asignar ese color a ningún vértice. El objetivo penaliza las activaciones y el Excel registra cuántos colores aparecen en la mejor asignación factible. Cuando se conoce $\chi(G)$, se usa como referencia de evaluación.

<details>
<summary><strong>Variables, interacciones y memoria</strong></summary>

| Formulación | Variables binarias | Interacciones cuadráticas |
| --- | ---: | ---: |
| V1 | $nK$ | $n\binom{K}{2}+MK$ |
| V2 con holguras | $2nK+K$ | $n\binom{K}{2}+MK+3nK$ |
| V2 sin holguras | $nK+K$ | $n\binom{K}{2}+MK+nK$ |

El constructor admite `with_slack=False`. Esa variante sustituye la igualdad con holgura por $C\sum_{u,c}x_{u,c}(1-y_c)$. Los resultados principales de V2 corresponden a la variante con holguras.

Con 50 vértices y 100 colores, V2 con holguras tiene 10.100 variables. La matriz densa de NumPy almacena 102.010.000 entradas, unos 778 MiB en `float64`, antes de contar las copias y el resto de estructuras del muestreador.

</details>

### V3 · Reducción clásica y resolución del QUBO

En V3, `K_MAX = 100` limita la paleta del usuario. La CPU decide cuántos colores entran en cada intento. El mismo procedimiento admite SA en CPU o recocido cuántico en la QPU.

1. **Reducir el grafo.** Cada vértice universal retirado requiere un color exclusivo. Los vértices con idéntica vecindad abierta se agrupan porque pueden compartir color.
2. **Calcular cotas.** En el grafo reducido $G'$, si no hay aristas basta un color. Si es bipartito y tiene aristas, hacen falta dos. En los demás casos, la existencia de un ciclo impar exige al menos tres colores. La CPU toma como cota inferior $L$ el máximo entre tres y el tamaño de una clique encontrada de forma voraz. Un coloreado mediante DSATUR proporciona la cota superior $U$.
3. **Construir el QUBO reducido.** Por simetría de las etiquetas se fijan las primeras $L$ activaciones a uno. Sus holguras se recuperan como $s_{u,c}=1-x_{u,c}$. Las activaciones restantes son libres.
4. **Buscar una solución.** Cada repetición empieza en $K=L$. Si el muestreador no encuentra una solución válida, la CPU incrementa $K$ hasta el límite permitido por $U$ y la paleta restante.
5. **Reconstruir y validar.** Se recuperan las variables eliminadas, se expanden los grupos y se reincorporan los vértices reservados. La CPU verifica las restricciones sobre el grafo original.

Si $n'$ es el número de vértices de $G'$ y $r$ el número de colores reservados, se cumple

$$
L+r\le\chi(G)\le U+r,
\qquad N_{\mathrm{V3}}=n'K+(n'+1)(K-L).
$$

Cuando $K=L$ solo quedan las variables de asignación. Encontrar una coloración válida de $L+r$ colores certifica el óptimo. Si la primera solución aparece por encima de esa cota, queda abierta la posibilidad de mejorarla.

### Codificación logarítmica

Cada vértice utiliza $m=\lceil\log_2 K\rceil$ bits para representar un color.

$$
c_u=\sum_{b=0}^{m-1}2^b x_{u,b}.
$$

Si $K=2^m$, todos los códigos son válidos. En caso contrario, se penalizan los valores $c_u\ge K$. Por ejemplo, con seis colores los códigos `110` y `111` quedan fuera de rango. Con ocho colores se admiten los ocho códigos de tres bits.

La variante estructurada compara los bits vecinos mediante XNOR. El indicador $e_{uv,b}$ debe valer uno cuando los dos bits coinciden. Se introduce una auxiliar binaria $z_{uv,b}$ y se penaliza

$$
\left(x_{u,b}+x_{v,b}+e_{uv,b}-2z_{uv,b}-1\right)^2.
$$

Dos vecinos comparten color cuando coinciden todos sus bits. El producto $\prod_b e_{uv,b}$ detecta ese conflicto. El cuaderno aplica `dimod.make_quadratic` a los términos de grado superior a dos y después comprueba el rango y las aristas sobre el coloreado decodificado.

El estudio en base dos recorre $K=2,\ldots,8$ sobre el mismo grafo de Erdős–Rényi de 15 vértices, con $p=0{,}25$ y semilla 42. Registra términos de rango, variables, interacciones, factibilidad y tiempos de construcción y resolución.

## Reproducibilidad

### Protocolo experimental

| Parámetro | One-Hot V1 y V2 | One-Hot V3 |
| --- | --- | --- |
| Vértices | 10, 20 y 50 | 100, 150 y 200 |
| Familias | Ciclo, rueda, bipartito completo y Erdős–Rényi | Las mismas familias |
| Probabilidades de arista | 0,02 · 0,10 · 0,20 | 0,02 · 0,10 · 0,20 |
| Semilla del grafo | 42 | 42 |
| Paleta | 5 y 10. Ensayo adicional de V2 con 100 | Límite de 100 y selección por cotas |
| Muestreo | 3 repeticiones de 100 lecturas | 3 repeticiones de 100 lecturas por valor de K mientras sigan pendientes |
| SA | 1.000 barridos. Semillas 42, 43 y 44 | Misma configuración |
| QPU | `Advantage2_system1`, topología Zephyr | Mismo procesador |

Los experimentos logarítmicos finales con $K=6$ utilizan 500 lecturas y 10.000 barridos de SA, seguidos de descenso local. El estudio en base dos configura 300 lecturas y 3.000 barridos. Estas diferencias impiden atribuir una diferencia de tiempo o calidad únicamente a la codificación.

### Cómo interpretar los Excel

- **Factibilidad.** Una muestra válida asigna exactamente un color a cada vértice y evita conflictos en las aristas. En V2 y V3 también se comprueba la consistencia de las variables auxiliares.
- **Reducción de colores.** Si se utilizan $k$ colores de una paleta de $K$, la reducción es $100(K-k)/K$. Cuando se conoce el óptimo, la distancia es $k-\chi(G)$. En V3 se usa la paleta del intento reconstruido.
- **Embedding.** Una variable lógica puede ocupar una cadena de qubits físicos conectados. Se reutiliza el *embedding* entre repeticiones del mismo QUBO. «Sin embedding» indica que la búsqueda no encontró una asignación con la configuración empleada.
- **Tiempo.** En V3 se registraron 1,79 segundos acumulados de acceso a QPU. El tiempo de ejecución alrededor del muestreo incluye esperas y, cuando procede, la búsqueda del *embedding*. La construcción de la matriz queda fuera de ese intervalo.
- **Optimalidad.** Una búsqueda exhaustiva completa con `ExactSolver` permite certificar el mínimo de instancias pequeñas. Que SA o la QPU no encuentren una solución válida con un valor de $K$ deja abierta su existencia.

<details>
<summary><strong>Recalcular la comparación SA–QPU sin lanzar los experimentos</strong></summary>

Ejecuta este bloque desde la raíz del repositorio. Lee la primera hoja de cada Excel, selecciona las ejecuciones con acceso real a QPU y las empareja con sus repeticiones de SA.

```python
from pathlib import Path
import pandas as pd

folder = Path("docs/One-hot/RESULTS")
files = {
    "V1": "One_Hot_K_Constante_Resultados_Finales.xlsx",
    "V2": "One_Hot_Minimize_Colors_Resultados_Final_QUBO.xlsx",
    "V3": "One_Hot_Minimize_Colors_Resultados_Mixto_Final.xlsx",
}
keys = ["Grafo", "Colores disponibles", "Repetición"]
rows = []

for version, filename in files.items():
    df = pd.read_excel(folder / filename, sheet_name=0)
    sa = df[df["Sampler"].eq("SimulatedAnnealingSampler")]
    qpu = df[df["Acceso QPU (ms)"].notna()]
    pairs = sa.merge(qpu, on=keys, suffixes=("_SA", "_QPU"),
                     validate="one_to_one")
    assert len(pairs) == len(qpu)

    for method in ("SA", "QPU"):
        reads = pairs[f"Lecturas_{method}"]
        valid_pct = pairs[f"Lecturas factibles (%)_{method}"]
        valid_reads = (reads * valid_pct / 100).round().sum()
        rows.append({
            "Versión": version,
            "Método": method,
            "Repeticiones": len(pairs),
            "Con solución": int((valid_pct > 0).sum()),
            "Lecturas válidas (%)": round(100 * valid_reads / reads.sum(), 2),
        })

print(pd.DataFrame(rows).to_string(index=False))
```

</details>

## Conclusiones

1. **Factibilidad y minimización requieren criterios distintos.** V1 acepta cualquier coloración válida. V2 introduce un coste por color activo y permite medir cuántos colores consigue eliminar el muestreador.
2. **La estructura del grafo condiciona el coste físico.** En V3, la reducción de vértices equivalentes hizo posible representar un bipartito completo de 200 vértices con cuatro qubits físicos.
3. **El coste de una codificación incluye sus auxiliares.** En los ejemplos logarítmicos, representar el color con menos bits dio lugar a más variables después de convertir el modelo a QUBO.
4. **El rendimiento depende de la instancia.** La QPU obtuvo más lecturas válidas en los ciclos de V3. SA encontró solución en el aleatorio de 200 vértices donde la QPU no obtuvo ninguna. Con tres repeticiones y una semilla de generación por configuración, estos resultados no demuestran una ventaja cuántica general.