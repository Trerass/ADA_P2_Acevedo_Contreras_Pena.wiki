# Informe Técnico: Práctica 2, algoritmo de Karatsuba

> El informe que se entrega es [`informe/informe.pdf`](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/blob/main/informe/informe.pdf) (5 páginas). Esta página tiene el mismo contenido con más detalle y sigue el orden que pide la Sección 6 del enunciado. Los detalles de código y las pruebas están en **[Implementación y Validación](Implementacion-y-Validacion)**.

---

## 1. Portada

| | |
|---|---|
| **Título** | Práctica 2: multiplicación rápida de enteros con el algoritmo de Karatsuba |
| **Curso** | Análisis y Diseño de Algoritmos, Universidad EAFIT |
| **Tema** | Divide y Vencerás: recurrencias y Teorema Maestro |
| **Integrantes** | Acevedo Otálvaro, Juan José · Contreras, Jerónimo · Peña Rojas, Juan Esteban |
| **Lenguaje** | C++17 |
| **Repositorio** | [Trerass/ADA_P2_Acevedo_Contreras_Pena](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena) |

## 2. Introducción

Multiplicar dos enteros es una operación elemental mientras quepan en un registro del procesador. Cuando tienen cientos o miles de dígitos, como en criptografía o en cálculo de precisión arbitraria, hay que multiplicarlos dígito a dígito. El método del colegio multiplica cada dígito de un número por cada dígito del otro: para dos números de *n* dígitos hace del orden de *n²* multiplicaciones, es decir, Θ(n²).

En 1960, Anatolii Karatsuba mostró que, con Divide y Vencerás y una identidad algebraica, se puede bajar el número de subproblemas de cuatro a tres. Eso lleva el costo a Θ(n^log₂3) ≈ Θ(n^1.585).

En esta práctica:
- implementamos los dos algoritmos sobre números representados como dígitos en base 10;
- deducimos y resolvemos la recurrencia de Karatsuba por dos métodos;
- medimos desde qué tamaño la ventaja asintótica se nota en la práctica.

## 3. Deducción de la identidad de Karatsuba

Sean *x* e *y* dos números de *n* dígitos en base *B* (aquí *B* = 10) y *m = n/2*. Cada uno se parte en mitad alta y mitad baja:

```math
x = x_1 \cdot B^m + x_0, \qquad y = y_1 \cdot B^m + y_0
```

**Producto directo: cuatro productos.** Al multiplicar y agrupar por potencias de *B*:

```math
x \cdot y = (x_1 B^m + x_0)(y_1 B^m + y_0) = x_1 y_1 \cdot B^{2m} + (x_1 y_0 + x_0 y_1) \cdot B^m + x_0 y_0
```

Calculado así, hacen falta cuatro productos de mitades: *x₁y₁*, *x₁y₀*, *x₀y₁* y *x₀y₀*. Multiplicar por *B^m* o *B^2m* no cuenta como producto, porque es solo un desplazamiento.

**La observación de Karatsuba: tres productos.** El término central no necesita *x₁y₀* y *x₀y₁* por separado, solo su **suma**. Se definen tres productos:

```math
P_1 = x_1 y_1, \qquad P_2 = x_0 y_0, \qquad P_3 = (x_1 + x_0)(y_1 + y_0)
```

Al desarrollar *P₃* aparecen los cuatro productos cruzados:

```math
P_3 = x_1 y_1 + x_1 y_0 + x_0 y_1 + x_0 y_0 = P_1 + (x_1 y_0 + x_0 y_1) + P_2
```

Despejando, el término central sale con restas, sin multiplicar:

```math
x_1 y_0 + x_0 y_1 = P_3 - P_1 - P_2
\qquad\Longrightarrow\qquad
x \cdot y = P_1 \cdot B^{2m} + (P_3 - P_1 - P_2) \cdot B^m + P_2
```

**Por qué tres y no cuatro.** Se cambia una multiplicación de mitades por dos sumas (*x₁ + x₀*, *y₁ + y₀*) y dos restas.
- Sumar y restar números de *m* dígitos cuesta Θ(m).
- Multiplicarlos cuesta más que lineal.

Como el truco se repite en cada nivel de la recursión, el ahorro de un subproblema se acumula nivel tras nivel. Eso es lo que cambia el exponente (sección 7).

**Orden de la resta.** En la implementación se calcula `restar(restar(P3, P1), P2)`: primero se resta *P₁* y después *P₂*. Así ninguna resta queda negativa, porque

```math
P_3 - P_1 = P_2 + x_1 y_0 + x_0 y_1 \;\ge\; P_2 .
```

**Ejemplo** (n = 4, m = 2): *x* = 1234, *y* = 5678.

| Valor | Cálculo | Resultado |
|---|---|---|
| x₁, x₀ | 1234 = 12 · 10² + 34 | 12, 34 |
| y₁, y₀ | 5678 = 56 · 10² + 78 | 56, 78 |
| P₁ | 12 · 56 | 672 |
| P₂ | 34 · 78 | 2652 |
| P₃ | (12 + 34)(56 + 78) = 46 · 134 | 6164 |
| P₃ − P₁ − P₂ | 6164 − 672 − 2652 | 2840 |
| x · y | 672 · 10⁴ + 2840 · 10² + 2652 | **7 006 652** |

Comprobación: 1234 · 5678 = 7 006 652.

## 4. Recurrencia

Sea *T(n)* el costo de multiplicar dos números de *n* dígitos con Karatsuba. Cada llamada hace:

1. **Tres llamadas recursivas** (*P₁*, *P₂*, *P₃*) sobre números de *n/2* dígitos.
2. **Trabajo lineal:** dos `partir`, dos `sumar` para *x₁ + x₀* e *y₁ + y₀*, dos `restar`, dos `desplazar` y dos `sumar` para recomponer. Son diez operaciones Θ(n): *cn* en total.

```math
T(n) = 3\,T(n/2) + cn, \qquad T(1) = c_0
```

Que *x₁ + x₀* pueda tener *m + 1* dígitos hace que el tercer subproblema sea de tamaño *n/2 + 1*. Eso no cambia el orden: un dígito de más solo agrega trabajo lineal en cada nivel, y queda absorbido por el Θ(n).

Para comparar, el método de cuatro productos da *T(n) = 4T(n/2) + Θ(n)*. Dividir en mitades sin el truco no mejora nada.

## 5. Resolución por el Teorema Maestro

El Teorema Maestro resuelve *T(n) = a·T(n/b) + f(n)* comparando *f(n)* con *n^(log_b a)*.

| Parámetro | Karatsuba | DyV con 4 productos |
|---|---|---|
| *a* (subproblemas) | 3 | 4 |
| *b* (reducción del tamaño) | 2 | 2 |
| *f(n)* (dividir y combinar) | Θ(n) | Θ(n) |
| *n^(log_b a)* (costo de las hojas) | n^(log₂3) ≈ n^1.585 | n^(log₂4) = n² |

**Comparación.** *f(n) = n* crece polinómicamente más lento que *n^1.585*:

```math
f(n) = n = O\!\left(n^{\log_2 3 - \varepsilon}\right) \quad \text{con } \varepsilon = \log_2 3 - 1 \approx 0.585 > 0
```

**Caso 1.** El trabajo de dividir y combinar es despreciable frente al de las hojas, por lo tanto:

```math
T(n) = \Theta\!\left(n^{\log_2 3}\right) \approx \Theta(n^{1.585})
```

El DyV con cuatro productos también cae en el caso 1, pero da Θ(n²): la ganancia viene únicamente de bajar *a* de 4 a 3.

**Qué aporta este método:** confirma rápido el orden e indica **qué término domina**, las hojas, pero no muestra por qué.

## 6. Resolución por el árbol de recurrencia

El árbol muestra **por qué** dominan las hojas y de dónde sale el exponente. Cada nodo es una llamada, y su costo propio es el trabajo lineal *c·(tamaño)*.

| Nivel *i* | Subproblemas | Tamaño de cada uno | Costo por nodo | Costo del nivel |
|---|---|---|---|---|
| 0 | 1 | n | c·n | c·n |
| 1 | 3 | n/2 | c·n/2 | (3/2)·c·n |
| 2 | 9 | n/4 | c·n/4 | (3/2)²·c·n |
| *i* | 3^i | n/2^i | c·n/2^i | (3/2)^i·c·n |
| log₂n (hojas) | 3^(log₂n) = n^(log₂3) | 1 | Θ(1) | Θ(n^(log₂3)) |

- **Subproblemas por nivel:** cada llamada genera 3, así que el nivel *i* tiene 3^i nodos.
- **Costo por nivel:** 3^i nodos por *c·n/2^i* cada uno dan *c·n·(3/2)^i*. Como 3/2 > 1, **el costo crece de nivel en nivel**: el trabajo se concentra abajo.
- **Altura:** el tamaño se divide entre 2 hasta llegar a 1, así que hay log₂n niveles debajo de la raíz.
- **Hojas:** 3^(log₂n). Por la propiedad *a^(log_b n) = n^(log_b a)*, eso es n^(log₂3).

**Suma total** (serie geométrica de razón 3/2):

```math
T(n) = c\,n \sum_{i=0}^{\log_2 n} \left(\tfrac{3}{2}\right)^i
     = c\,n \cdot \frac{\left(\tfrac{3}{2}\right)^{\log_2 n + 1} - 1}{\tfrac{3}{2} - 1}
     = 3c\,n^{\log_2 3} - 2c\,n = \Theta\!\left(n^{\log_2 3}\right)
```

usando *(3/2)^(log₂n) = n^(log₂3) / n*.

**Qué aporta este método:**
- Muestra que una serie geométrica creciente queda dominada por su último término, el nivel de las hojas. Eso es lo que el caso 1 afirma sin mostrarlo.
- Da la constante: la suma completa es a lo sumo 3 veces el último nivel, porque 1 + 2/3 + 4/9 + … ≤ 3.

## 7. Por qué el exponente es log₂3

El exponente es el número de hojas del árbol: *3^(log₂n) = n^(log₂3)*.
- El **3** aparece porque cada llamada hace tres productos.
- El **2** aparece porque cada producto es de la mitad del tamaño.

Al duplicar *n* se agrega un nivel al árbol, y ese nivel triplica las hojas. Por eso *T(2n)/T(n) → 3 = 2^(log₂3)*. Con cuatro productos la razón sería 4 = 2², es decir n². Quitar un solo subproblema por nivel baja el exponente de 2 a log₂3 ≈ 1.585.

**Comprobación experimental.** Razón de tiempos al duplicar *n* (datos de [`resultados/umbral.tsv`](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/blob/main/resultados/umbral.tsv)):

| n → 2n | Clásica | Karatsuba (umbral 1) | Karatsuba (umbral 32) |
|---|---|---|---|
| 256 → 512 | 4.29 | 3.02 | 3.09 |
| 512 → 1024 | 3.82 | 2.98 | 3.01 |
| 1024 → 2048 | 4.05 | 3.03 | 3.05 |
| 2048 → 4096 | 4.04 | 3.16 | 3.06 |

La clásica se acerca a 4 = 2² y Karatsuba a 3 = 2^(log₂3). Como ejemplo, de 1024 a 2048 la razón es 3.05, que da un exponente medido de log₂3.05 ≈ 1.61, contra 1.585 teórico.

## 8. Análisis experimental

### 8.1 Montaje

| Ítem | Valor |
|---|---|
| Máquina | Intel Xeon @ 2.10 GHz (1 núcleo disponible), Linux (Ubuntu 24.04) |
| Compilador y banderas | g++ 13.3.0, `-std=c++17 -O2 -Wall -Wextra` |
| Reloj | `std::chrono::steady_clock` (monótono, no lo afectan los cambios de hora del sistema) |
| Tamaños | 2, 4, 8, …, 4096 dígitos |
| Repeticiones | Cada celda se repite hasta acumular al menos 200 ms; el tiempo es total / repeticiones. Se hacen 5 ensayos por celda y se reporta la mediana |
| Consumo del resultado | Se suman los dígitos de cada producto en un acumulador `volatile`, para que el compilador no elimine el cálculo |
| Verificación | Para cada *n*, la clásica, Karatsuba con umbral 1 y Karatsuba con umbral 32 deben dar el mismo producto |
| Entradas | Números aleatorios de exactamente *n* dígitos, con semilla fija |
| Código y datos | `bench/benchmark.cpp`, `resultados/tiempos.csv`, `scripts/graficar.py` (`make bench`) |

### 8.2 Tabla de tiempos

Fuente: [`resultados/tiempos.csv`](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/blob/main/resultados/tiempos.csv). Tiempo por multiplicación en microsegundos.

| n (dígitos) | Clásica | Karatsuba, umbral 1 | Karatsuba, umbral 32 | Clásica / Karatsuba (umbral 32) |
|---|---|---|---|---|
| 2 | 0.08 | 1.24 | 0.13 | 0.59 |
| 4 | 0.10 | 4.75 | 0.15 | 0.67 |
| 8 | 0.16 | 13.41 | 0.25 | 0.65 |
| 16 | 0.55 | 46.73 | 0.62 | 0.88 |
| 32 | 2.28 | 162.16 | 2.35 | 0.97 |
| 64 | 10.18 | 450.25 | 8.83 | 1.15 |
| 128 | 41.11 | 1 323.11 | 31.93 | 1.29 |
| 256 | 181.96 | 4 095.47 | 109.94 | 1.66 |
| 512 | 686.09 | 12 701.10 | 384.86 | 1.78 |
| 1024 | 2 748.23 | 36 874.40 | 1 171.33 | 2.35 |
| 2048 | 11 307.50 | 120 086.00 | 3 602.04 | 3.14 |
| 4096 | 44 485.10 | 347 138.00 | 11 303.40 | 3.94 |

### 8.3 Gráficas

![Tiempo por multiplicación contra tamaño, escala log-log](https://raw.githubusercontent.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/main/resultados/grafica_tiempos.png)

*Figura 1. Tiempo por multiplicación contra tamaño, en escala log-log. Las líneas punteadas son las referencias n² y n^log₂3, ancladas en n = 1024.*

![Razón entre el tiempo de la clásica y el de Karatsuba](https://raw.githubusercontent.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/main/resultados/grafica_razon.png)

*Figura 2. Razón t_clásica / t_Karatsuba: por encima de 1 gana Karatsuba.*

**Orden de crecimiento.** Ajustando una recta a log t contra log n para n ≥ 256 ([`resultados/exponentes.txt`](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/blob/main/resultados/exponentes.txt)) se obtienen pendientes de 1.99 para la clásica (teórico 2) y 1.61 para Karatsuba con umbral 1 (teórico 1.585). Al duplicar n de 2048 a 4096, el tiempo se multiplica por 3.93 en la clásica (≈ 4 = 2²) y por 2.89 y 3.14 en Karatsuba con umbral 1 y 32 (≈ 3 = 2^log₂3). La pendiente de la versión con umbral 32 en el ajuste (1.66) queda por encima de 1.585 porque el rango incluye tamaños donde todavía pesa la clásica de las hojas; sus razones al duplicar se acercan a 3 en los tamaños mayores.

### 8.4 Punto de cruce

**Con umbral 32, Karatsuba empata con la clásica hacia n = 32 (razón 0.97) y la supera desde n = 64** (1.15 veces más rápida). La ventaja crece a 2.3 veces en n = 1024 y a 3.9 veces en n = 4096.

**Con umbral 1 (caso base de 1 dígito) no hay punto de cruce en el rango medido.** En n = 4096 Karatsuba sigue siendo 7.8 veces más lenta. Como la razón entre ambas mejora cerca de 2^(2 − 1.585) ≈ 1.33 por cada duplicación, el cruce quedaría del orden de 5·10⁵ dígitos (estimación por extrapolación, no medida).

La medición preliminar del umbral en un Apple M4 (sección 8.5) daba el cruce en n = 128. El valor exacto depende de la máquina; en ambas el cruce aparece dentro del rango medido y la forma de las curvas es la misma.

### 8.5 Por qué la clásica gana con números pequeños, y el umbral

La complejidad asintótica describe cómo crece el costo cuando *n* tiende a infinito, y para eso ignora las constantes. Con *n* pequeño son justamente las constantes las que deciden.

La clásica hace *n²* operaciones muy baratas, en dos ciclos simples sobre un solo arreglo que se recorre en orden. Karatsuba hace menos multiplicaciones, pero en cada nivel paga diez operaciones lineales, y `partir`, `sumar`, `restar` y `desplazar` devuelven vectores nuevos. Reservar memoria en el heap cuesta mucho más que multiplicar dos dígitos. A eso se suman las llamadas recursivas y los saltos entre muchos vectores pequeños, que aprovechan peor la caché.

Por eso el caso base delega en la clásica por debajo de un umbral. El enunciado lo permite en la regla 4 de la Sección 3: "números de 1 dígito, o del tamaño que el grupo justifique". Tiempo por multiplicación en µs para varios umbrales *n₀* (fuente: `resultados/umbral.tsv`, Apple M4, `-O2`):

| n | Clásica | n₀ = 1 | n₀ = 8 | n₀ = 16 | **n₀ = 32** | n₀ = 64 | n₀ = 256 |
|---|---|---|---|---|---|---|---|
| 32 | 1.7 | 114.1 | 5.7 | 2.4 | **1.7** | 1.7 | 1.6 |
| 64 | 6.3 | 336.0 | 18.2 | 8.4 | **6.2** | 6.3 | 6.4 |
| 128 | 28.4 | 957.8 | 63.3 | 29.8 | **21.2** | 20.9 | 28.7 |
| 512 | 521.2 | 8 741.2 | 549.6 | 286.5 | **206.5** | 201.6 | 338.8 |
| 1024 | 1 989.5 | 26 084.6 | 1 598.2 | 828.4 | **622.1** | 612.4 | 1 038.2 |
| 4096 | 32 568.4 | 249 868.4 | 14 814.6 | 7 780.2 | **5 791.1** | 5 587.5 | 9 047.1 |

**Por qué n₀ = 32.** Conviene dividir mientras un nivel de Karatsuba cueste menos que la clásica directa:
- Con n = 32 gana la clásica: 1.7 µs, contra 2.4 µs de un nivel sobre mitades de 16.
- Con n = 64 empatan: 6.3 µs contra 6.2 µs.
- n₀ = 32 y n₀ = 64 quedan a menos del 4 % entre sí, que está dentro del ruido. Se eligió el menor.
- Un umbral muy grande (n₀ = 256) vuelve a ser lento, porque usa la clásica Θ(n²) en tamaños donde ya no conviene.

**El umbral no cambia el orden.** El árbol se corta a altura log₂(n/n₀) y queda con (n/n₀)^(log₂3) hojas de costo Θ(n₀²):

```math
\Theta\!\left(n_0^{2}\left(\frac{n}{n_0}\right)^{\log_2 3}\right) = \Theta\!\left(n_0^{\,2-\log_2 3}\; n^{\log_2 3}\right) = \Theta\!\left(n^{\log_2 3}\right)
```

Como *n₀* es constante, solo cambia la constante. La sección 7 lo confirma: con umbral 1 y con umbral 32 la razón al duplicar *n* es ≈ 3.

Las mediciones de la sección 8.2 confirman la cota asintótica: la clásica crece como n² y Karatsuba como n^log₂3, aunque con constantes mucho mayores.

## 9. Conclusiones

1. Reducir los subproblemas de 4 a 3 cambia el exponente de 2 a log₂3. El Teorema Maestro (caso 1) y el árbol de recurrencia llegan al mismo resultado, y las mediciones lo confirman: al duplicar n, el tiempo se multiplica por ≈ 4 en la clásica y por ≈ 3 en Karatsuba.
2. La ventaja asintótica no se traduce automáticamente en velocidad. Sin umbral, Karatsuba es más lenta que la clásica en todo el rango medido. Con n₀ = 32, la versión híbrida cruza en n ≈ 64 y es unas 3.9 veces más rápida en n = 4096.
3. Las constantes ocultas (copias y asignaciones de `std::vector`) explican la diferencia entre la complejidad asintótica y el rendimiento real.

## 10. Dificultades encontradas

- *x₁ + x₀* puede tener *m + 1* dígitos. Eso obligó a que las auxiliares admitieran longitudes variables y a rellenar a potencia de 2 solo al inicio. El contrato inicial de `rellenarPotencia2` decía que había que rellenar en cada llamada recursiva; se corrigió, porque así *P₃* quedaría del tamaño del padre y se perdería Θ(n^log₂3).
- La resta del término central debía hacerse como (P₃ − P₁) − P₂ para evitar números negativos sin implementar aritmética con signo.
- Karatsuba con caso base de 1 dígito era más lenta que la clásica en todo el rango. Elegir el umbral exigió medirlo, no suponerlo.
- Medir bien: con tamaños pequeños los tiempos son de décimas de microsegundo, así que hubo que repetir hasta superar 200 ms, tomar la mediana de varios ensayos y consumir el resultado para que `-O2` no elimine el cálculo.

**Limitaciones.** Los tiempos del benchmark son de una sola máquina (compartida, un núcleo); el valor absoluto cambia entre equipos, pero la forma de las curvas y el orden de crecimiento no. El cruce de Karatsuba con umbral 1 es una extrapolación.

## 11. Declaración de uso de Inteligencia Artificial

El grupo usó Claude (Anthropic) y ChatGPT (OpenAI) como herramientas de apoyo: para entender el enunciado y organizar el trabajo, implementar, revisar y depurar el código, escribir las pruebas y el benchmark, ejecutar y analizar las mediciones, y redactar y revisar el informe y la wiki.

| Integrante | Herramienta | Para qué |
|---|---|---|
| Acevedo Otálvaro, Juan José | ChatGPT | Revisión del código, las pruebas y la justificación teórica del Rol B; interpretación de los resultados de las pruebas. |
| Contreras, Jerónimo | Claude | Entender el enunciado y organizar el trabajo del grupo; revisar el repositorio; redactar la wiki; verificar y corregir errores. |
| Peña Rojas, Juan Esteban | Claude | Borrador de `bench/benchmark.cpp` y `scripts/graficar.py`, ejecución de las mediciones, borrador del informe y redacción final con un registro más formal. |

Los resultados de las pruebas y las mediciones salen de ejecutar el código en los computadores de los integrantes; la IA no inventó ningún resultado. Cada integrante puede explicar el código y el informe. Detalle completo en **[Uso de Inteligencia Artificial](Uso-de-Inteligencia-Artificial)**.
