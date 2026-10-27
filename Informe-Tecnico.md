# Informe Técnico — Práctica 2: Karatsuba

> Sigue el orden que pide la Sección 6 del enunciado. Los detalles de código y las pruebas están en **[Implementación y Validación](Implementacion-y-Validacion)**, para que el informe quede en 4–5 páginas.
>
> Los bloques marcados como **Pendiente** son las partes que faltan, con el nombre de quien debe completarlas.

---

## 1. Portada

| | |
|---|---|
| **Título** | Práctica 2 — Multiplicación rápida de enteros: algoritmo de Karatsuba |
| **Curso** | Análisis y Diseño de Algoritmos, Universidad EAFIT |
| **Tema** | Divide y Vencerás — Recurrencias y Teorema Maestro |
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

> **Pendiente (Juan Esteban Peña, rol C):** completar con los datos de la máquina donde se corra `bench/benchmark.cpp`.

| Ítem | Valor |
|---|---|
| Máquina (CPU, RAM, sistema operativo) | Pendiente |
| Compilador y versión | Pendiente |
| Banderas | `-std=c++17 -O2` |
| Reloj | `std::chrono::steady_clock` (monótono, no lo afectan los cambios de hora del sistema) |
| Tamaños | 2, 4, 8, …, 4096 dígitos |
| Repeticiones | Se repite hasta que el tiempo total supere con holgura la resolución del reloj; se reporta el promedio por multiplicación (pendiente: indicar el criterio exacto) |
| Consumo del resultado | Pendiente. Por ejemplo, acumular un dígito de cada producto e imprimirlo, para que el compilador no elimine el cálculo |
| Entradas | Números aleatorios de exactamente *n* dígitos, con semilla fija |
| Umbral de Karatsuba | 32 dígitos (`UMBRAL_KARATSUBA`, sección 8.5) |

### 8.2 Tabla de tiempos

> **Pendiente (Juan Esteban Peña, rol C):** llenar desde `resultados/tiempos.csv`, generado por `bench/benchmark.cpp`. Conviene medir Karatsuba con umbral 32 y con umbral 1 (`karatsuba(A, B, 1)`).

| n (dígitos) | Clásica (µs) | Karatsuba, umbral 32 (µs) | Karatsuba, umbral 1 (µs) | Karatsuba / Clásica |
|---|---|---|---|---|
| 2 | | | | |
| 4 | | | | |
| 8 | | | | |
| 16 | | | | |
| 32 | | | | |
| 64 | | | | |
| 128 | | | | |
| 256 | | | | |
| 512 | | | | |
| 1024 | | | | |
| 2048 | | | | |
| 4096 | | | | |

### 8.3 Gráfica

> **Pendiente (Juan Esteban Peña, rol C):** gráfica de tiempo contra tamaño en escala log-log, generada por `scripts/graficar.py`. En log-log las pendientes deben acercarse a 2 para la clásica y a 1.585 para Karatsuba.

### 8.4 Punto de cruce

Medición preliminar del rol B (Apple M4, Apple clang 21, `-O2`): **con umbral 32, Karatsuba supera a la clásica desde n = 128** (21.2 µs contra 28.4 µs). En n = 4096 es 5.6 veces más rápida (5 791 µs contra 32 568 µs).

Con umbral 1, el caso base de 1 dígito, **no hay punto de cruce en el rango medido**. En n = 4096 Karatsuba sigue siendo 7.7 veces más lenta (249 868 µs contra 32 568 µs). La razón entre ambas mejora unas 4/3 veces cada vez que se duplica *n*, así que el cruce estaría varias duplicaciones después de 4096.

> **Pendiente (Juan Esteban Peña, rol C):** confirmar el punto de cruce con el benchmark formal y la máquina de la sección 8.1.

### 8.5 Por qué la clásica gana con números pequeños, y el umbral

La complejidad asintótica describe cómo crece el costo cuando *n* tiende a infinito, y para eso ignora las constantes. Con *n* pequeño, son las constantes las que deciden:

- **Constantes ocultas.** La clásica hace *n²* operaciones muy baratas en dos ciclos simples sobre un solo arreglo. Karatsuba hace menos multiplicaciones, pero cada nivel paga además diez operaciones lineales.
- **Copias y asignaciones de memoria.** `partir`, `sumar`, `restar` y `desplazar` devuelven vectores nuevos. Reservar memoria en el heap cuesta mucho más que multiplicar dos dígitos.
- **Costo de la recursión.** Cada nivel agrega llamadas a función y vectores pequeños.
- **Localidad de caché.** La clásica recorre la memoria en orden; Karatsuba salta entre muchos vectores pequeños.

Por eso el caso base delega en la clásica por debajo de un umbral. El enunciado lo permite (§3.4: "1 dígito, o del tamaño que el grupo justifique"). Tiempo por multiplicación en µs para varios umbrales *n₀* (fuente: `resultados/umbral.tsv`, Apple M4, `-O2`):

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

> **Pendiente (Juan Esteban Peña, rol C):** contrastar la tabla de la sección 8.2 con la cota asintótica, es decir, ver si las pendientes de la gráfica se acercan a 2 y a 1.585.

## 9. Conclusiones

> **Pendiente (todos).** Puntos sugeridos para desarrollar:
> - La identidad de tres productos baja el exponente de 2 a log₂3, y los dos métodos de resolución llegan al mismo resultado por caminos distintos.
> - Los tiempos medidos confirman las razones ≈ 4 (clásica) y ≈ 3 (Karatsuba) al duplicar *n*.
> - La ventaja asintótica solo se ve en la práctica con un umbral bien elegido: sin él, las constantes ocultas la anulan en todo el rango medido.
> - Pendiente: conclusión del benchmark formal (rol C).

## 10. Dificultades encontradas

> **Pendiente (cada integrante agrega las suyas).**

- **(B) Dónde rellenar a potencia de 2.** El contrato inicial de `rellenarPotencia2` decía que había que llamarla en cada llamada recursiva. Pero *x₁ + x₀* puede tener *m + 1* dígitos, y rellenarlo de nuevo lo lleva a 2m = n: *P₃* quedaría del tamaño del padre y se perdería Θ(n^log₂3). Se decidió rellenar una sola vez, al inicio, e igualar longitudes dentro de la recursión. El comentario del contrato se corrigió.
- **(B) Karatsuba sin umbral era más lenta en todo el rango.** Con caso base de 1 dígito no había punto de cruce hasta 4096. Hubo que medir varios umbrales para elegir uno justificado.
- **(A) Jerónimo Contreras:** pendiente.
- **(C) Juan Esteban Peña:** pendiente.

## 11. Declaración de uso de Inteligencia Artificial

| Integrante | Herramienta | Para qué |
|---|---|---|
| Acevedo Otálvaro, Juan José | ChatGPT | Revisión del código, las pruebas y la justificación teórica del Rol B; interpretación de los resultados de las pruebas. |
| Contreras, Jerónimo | Claude; Claude Code | Entender el enunciado y organizar el trabajo del grupo; revisar el repositorio; redactar la wiki; verificar y corregir errores. Claude Code: implementar y probar `multiplicacionClasica` y `karatsuba`, medir el umbral, redactar el borrador teórico y organizar la wiki (pendiente de confirmar). |
| Peña Rojas, Juan Esteban | Pendiente | Pendiente |

Los resultados de las pruebas y las mediciones salen de ejecutar el código en los computadores de los integrantes; la IA no inventó ningún resultado. Cada integrante puede explicar el código y el informe. Detalle completo en **[Uso de Inteligencia Artificial](Uso-de-Inteligencia-Artificial)**.
