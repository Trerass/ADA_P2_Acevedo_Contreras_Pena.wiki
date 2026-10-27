# Informe Técnico — Práctica 2 (Karatsuba: Divide y Vencerás)

Estructura según la Sección 6 del enunciado: deducción de la identidad, recurrencia resuelta por los dos métodos, análisis experimental, conclusiones y dificultades.

---

## 1. Portada

- **Título:** Práctica 2 — Multiplicación rápida de enteros: algoritmo de Karatsuba
- **Curso:** Análisis y Diseño de Algoritmos, EAFIT
- **Tema:** Divide y Vencerás — Recurrencias y Teorema Maestro
- **Integrantes:** Acevedo Otálvaro, Juan José · Contreras, Jerónimo · Peña Rojas, Juan Esteban
- **Lenguaje:** C++17


## 2. Introducción

Multiplicar dos enteros es una operación elemental mientras quepan en un registro del procesador. Cuando tienen cientos o miles de dígitos, como en criptografía o en cálculo de precisión arbitraria, hay que multiplicarlos "a mano", dígito a dígito. El método del colegio multiplica cada dígito de un número por cada dígito del otro: para dos números de *n* dígitos hace del orden de *n²* multiplicaciones, es decir, Θ(n²).

En 1960, Anatolii Karatsuba mostró que con Divide y Vencerás y una identidad algebraica se puede bajar el número de subproblemas de cuatro a tres, lo que lleva el costo a Θ(n^log₂3) ≈ Θ(n^1.585). En esta práctica implementamos los dos algoritmos sobre números representados como dígitos en base 10, deducimos y resolvemos la recurrencia de Karatsuba por dos métodos, y medimos experimentalmente desde qué tamaño la ventaja asintótica se nota en la práctica.

## 3. Representación y decisiones de diseño

### 3.1 Representación de los números

```cpp
using Numero = std::vector<int>;
```

- **Little-endian:** el índice 0 es el dígito **menos** significativo. `1234` se guarda como `{4,3,2,1}`.
- Cada elemento está en el rango `0..9`.
- El cero normalizado es `{0}`; ninguna función devuelve un vector vacío.
- Los "ceros a la izquierda" del número son ceros al **final** del vector.

**Por qué little-endian.** En la suma y la resta el acarreo y el préstamo van del dígito menos significativo al más significativo. Con little-endian eso coincide con recorrer el vector de `i` a `i + 1`. Además, multiplicar por 10^k (`desplazar`) se reduce a insertar k ceros al inicio del vector, y partir un número en mitad baja y alta es tomar un prefijo y un sufijo del vector.

**Restricción del enunciado.** No se usa `long long`, `__int128` ni otro tipo nativo para guardar o calcular el número completo. `int` solo se usa para operar dígitos individuales: un dígito más un acarreo da como máximo 9 + 9 + 1 = 19.

### 3.2 Relleno a potencia de 2

Antes de multiplicar, ambos números se rellenan con ceros a la izquierda (`rellenarPotencia2`) hasta la misma longitud *n*, la menor potencia de 2 mayor o igual que la longitud del más largo. Así la partición en mitades siempre es exacta: *m = n/2*.

El relleno no fija la longitud de los resultados intermedios. La suma de dos mitades de *m* dígitos puede tener *m + 1* dígitos (por ejemplo, 99 + 99 = 198). Por eso todas las funciones auxiliares aceptan operandos de longitudes distintas y sin normalizar, y `sumar` y `restar` devuelven el resultado normalizado.

### 3.3 Convención de normalización

Toda función que devuelve un `Numero` lo devuelve normalizado, **excepto** `partir` y `rellenarPotencia2`. Esas dos conservan la longitud exacta a propósito: `partir(A, m)` devuelve una mitad baja de exactamente *m* dígitos (con sus ceros) para que la recursión sea predecible.

### 3.4 Orden de la resta

El término central *P₃ − P₁ − P₂* es matemáticamente no negativo, pero `restar` trabaja sobre dígitos sin signo y exige *A ≥ B* (lo verifica con `assert`). Por eso se calcula **primero P₃ − P₁ y luego se le resta P₂**:

```math
P_3 - P_1 = P_2 + x_1 y_0 + x_0 y_1 \;\ge\; P_2
```

Como *P₃ ≥ P₁* y *P₃ − P₁ ≥ P₂*, ninguna de las dos restas da un resultado negativo y no hace falta implementar aritmética con signo. En código: `restar(restar(P3, P1), P2)`.

## 4. Deducción de la identidad de Karatsuba

Sean *x* e *y* dos números de *n* dígitos en base *B* (aquí *B* = 10) y *m = n/2*. Cada uno se parte en mitad alta y mitad baja:

```math
x = x_1 \cdot B^m + x_0, \qquad y = y_1 \cdot B^m + y_0
```

**Producto directo: cuatro productos.** Al multiplicar y agrupar por potencias de *B*:

```math
x \cdot y = (x_1 B^m + x_0)(y_1 B^m + y_0) = x_1 y_1 \cdot B^{2m} + (x_1 y_0 + x_0 y_1) \cdot B^m + x_0 y_0
```

Calculado así hacen falta cuatro productos de mitades: *x₁y₁*, *x₁y₀*, *x₀y₁* y *x₀y₀*. Multiplicar por *B^m* o *B^2m* no cuenta como producto, porque es solo un desplazamiento.

**La observación de Karatsuba: tres productos.** El término central no necesita *x₁y₀* y *x₀y₁* por separado, solo su **suma**. Se definen tres productos:

```math
P_1 = x_1 y_1, \qquad P_2 = x_0 y_0, \qquad P_3 = (x_1 + x_0)(y_1 + y_0)
```

Al desarrollar *P₃* aparecen los cuatro productos cruzados:

```math
P_3 = x_1 y_1 + x_1 y_0 + x_0 y_1 + x_0 y_0 = P_1 + (x_1 y_0 + x_0 y_1) + P_2
```

Despejando, el término central sale con una resta, sin multiplicar:

```math
x_1 y_0 + x_0 y_1 = P_3 - P_1 - P_2
```

Y el producto completo queda:

```math
x \cdot y = P_1 \cdot B^{2m} + (P_3 - P_1 - P_2) \cdot B^m + P_2
```

**Por qué tres y no cuatro.** Se cambia una multiplicación de mitades por dos sumas (*x₁ + x₀*, *y₁ + y₀*) y dos restas. Sumar y restar números de *m* dígitos cuesta Θ(m), multiplicarlos cuesta más que lineal. Como el truco se aplica en cada nivel de la recursión, el ahorro de un subproblema se multiplica nivel tras nivel, y eso es lo que cambia el exponente (sección 7).

**Ejemplo pequeño** (n = 4, m = 2): *x* = 1234, *y* = 5678.

| Valor | Cálculo | Resultado |
|---|---|---|
| x₁, x₀ | 1234 = 12 · 10² + 34 | 12, 34 |
| y₁, y₀ | 5678 = 56 · 10² + 78 | 56, 78 |
| P₁ | 12 · 56 | 672 |
| P₂ | 34 · 78 | 2652 |
| P₃ | (12 + 34)(56 + 78) = 46 · 134 | 6164 |
| P₃ − P₁ − P₂ | 6164 − 672 − 2652 | 2840 |
| x · y | 672 · 10⁴ + 2840 · 10² + 2652 | 7 006 652 |

Comprobación: 1234 · 5678 = 7 006 652.

## 5. Recurrencia

Sea *T(n)* el costo de multiplicar dos números de *n* dígitos con Karatsuba. Cada llamada:

1. parte los dos números en mitades: Θ(n);
2. hace **tres** llamadas recursivas sobre números de (aproximadamente) *n/2* dígitos;
3. calcula *x₁ + x₀*, *y₁ + y₀*, las dos restas y recompone con dos desplazamientos y dos sumas: todo Θ(n).

```math
T(n) = 3\,T(n/2) + \Theta(n), \qquad T(1) = \Theta(1)
```

Que *x₁ + x₀* pueda tener *m + 1* dígitos hace que el tercer subproblema sea de tamaño *n/2 + 1* y no *n/2*. Eso no cambia el orden: un dígito de más agrega trabajo lineal en cada nivel, absorbido por el Θ(n).

Para comparar, el método de cuatro productos da *T(n) = 4T(n/2) + Θ(n)*, que se resuelve igual que abajo y da Θ(n^log₂4) = Θ(n²). Dividir en mitades sin el truco no mejora nada.

## 6. Resolución por el Teorema Maestro

El Teorema Maestro resuelve recurrencias de la forma *T(n) = a·T(n/b) + f(n)* comparando *f(n)* con *n^(log_b a)*.

| Parámetro | Valor | Significado |
|---|---|---|
| a | 3 | número de subproblemas (P₁, P₂, P₃) |
| b | 2 | cada subproblema tiene la mitad de dígitos |
| f(n) | Θ(n) | sumas, restas, partición y recomposición |
| n^(log_b a) | n^(log₂3) ≈ n^1.585 | costo total de las hojas |

**Comparación.** *f(n) = n* crece polinomialmente más lento que *n^1.585*. Formalmente, existe ε > 0 tal que

```math
f(n) = O\!\left(n^{\log_2 3 - \varepsilon}\right), \quad \text{por ejemplo con } \varepsilon = 0.5:\; n = O(n^{1.085})
```

**Caso 1.** Ese es el caso 1 del teorema: el trabajo de dividir y combinar es despreciable frente al de las hojas, y

```math
T(n) = \Theta\!\left(n^{\log_2 3}\right) \approx \Theta(n^{1.585})
```

Lo que aporta este método: confirma rápido el resultado e indica **cuál término domina**, las hojas.

## 7. Resolución por el árbol de recurrencia

El árbol muestra **por qué** dominan las hojas y de dónde sale exactamente el exponente. Cada nodo es una llamada; su costo propio es el trabajo lineal *c·(tamaño)*.

| Nivel i | Subproblemas | Tamaño de cada uno | Costo por nodo | Costo del nivel |
|---|---|---|---|---|
| 0 | 1 | n | c·n | c·n |
| 1 | 3 | n/2 | c·n/2 | (3/2)·c·n |
| 2 | 9 | n/4 | c·n/4 | (3/2)²·c·n |
| i | 3^i | n/2^i | c·n/2^i | (3/2)^i·c·n |
| log₂n (hojas) | 3^(log₂n) = n^(log₂3) | 1 | Θ(1) | Θ(n^(log₂3)) |

- **Subproblemas por nivel:** cada llamada genera 3, así que el nivel *i* tiene 3^i nodos.
- **Costo por nivel:** 3^i nodos por *c·n/2^i* cada uno da *c·n·(3/2)^i*. Como 3/2 > 1, **el costo crece de nivel en nivel**: el trabajo se concentra abajo.
- **Altura:** el tamaño se divide entre 2 hasta llegar a 1, así que hay log₂n niveles debajo de la raíz.
- **Hojas:** 3^(log₂n). Por la propiedad *a^(log_b n) = n^(log_b a)*, eso es n^(log₂3).

**Suma total** (serie geométrica de razón 3/2):

```math
T(n) = c\,n \sum_{i=0}^{\log_2 n} \left(\tfrac{3}{2}\right)^i
     = c\,n \cdot \frac{\left(\tfrac{3}{2}\right)^{\log_2 n + 1} - 1}{\tfrac{3}{2} - 1}
     = 3c\,n^{\log_2 3} - 2c\,n = \Theta\!\left(n^{\log_2 3}\right)
```

usando *(3/2)^(log₂n) = n^(log₂3) / n*. Una serie geométrica creciente queda dominada por su último término, el nivel de las hojas, como había dicho el Teorema Maestro.

### 7.1 Por qué el exponente es log₂3

El exponente es el número de hojas del árbol: *3^(log₂n) = n^(log₂3)*. Aparece el 3 porque cada llamada hace tres productos y el 2 porque cada producto es de la mitad del tamaño. Con cuatro productos serían *4^(log₂n) = n²* hojas. Quitar un solo subproblema por nivel baja el exponente de 2 a log₂3 ≈ 1.585.

## 8. Pseudocódigo

### 8.1 Multiplicación clásica

```text
función multiplicacionClasica(A, B):          // A, B en little-endian
    R ← arreglo de |A| + |B| ceros
    para i ← 0 hasta |A| - 1:
        acarreo ← 0
        para j ← 0 hasta |B| - 1:
            t ← R[i + j] + A[i] · B[j] + acarreo   // t ≤ 9 + 81 + 9 = 99
            R[i + j] ← t mod 10
            acarreo ← t div 10
        R[i + |B|] ← R[i + |B|] + acarreo
    retornar normalizar(R)
```

Dos ciclos anidados de *n* iteraciones con trabajo constante: Θ(n²).

### 8.2 Karatsuba

```text
función karatsuba(x, y):
    normalizar(x); normalizar(y)
    si |x| ≤ UMBRAL o |y| ≤ UMBRAL:
        retornar multiplicacionClasica(x, y)      // caso base
    rellenarPotencia2(x, y)                       // misma longitud n, potencia de 2
    m ← n / 2
    (x1, x0) ← partir(x, m)
    (y1, y0) ← partir(y, m)

    P1 ← karatsuba(x1, y1)
    P2 ← karatsuba(x0, y0)
    P3 ← karatsuba(sumar(x1, x0), sumar(y1, y0))

    central ← restar(restar(P3, P1), P2)          // en este orden: nunca negativo

    retornar sumar(sumar(desplazar(P1, 2m), desplazar(central, m)), P2)
```

*(pendiente: ajustar a la versión final de `src/multiplicacion.cpp` y justificar el valor de UMBRAL.)*

## 9. Implementación

### 9.1 Interfaz

| Función | Devuelve | Detalle | Costo |
|---|---|---|---|
| `desdeString(s)` | `Numero` | `"001234"` → `{4,3,2,1}`; lanza `std::invalid_argument` si la cadena es vacía o tiene un carácter no dígito | Θ(n) |
| `aString(A)` | `std::string` | Sin ceros a la izquierda; el cero es `"0"` | Θ(n) |
| `normalizar(A)` | — | Quita ceros del final del vector; `{}` pasa a `{0}` | O(n) |
| `comparar(A, B)` | −1, 0, 1 | Ignora ceros a la izquierda | O(n) |
| `sumar(A, B)` | A + B | Longitudes distintas; puede tener un dígito más | Θ(n) |
| `restar(A, B)` | A − B | Precondición A ≥ B (`assert`) | Θ(n) |
| `desplazar(A, k)` | A · 10^k | Inserta k ceros al inicio del vector | Θ(n + k) |
| `partir(A, m)` | `{alta, baja}` | `baja` = m dígitos menos significativos; no normaliza | Θ(n) |
| `rellenarPotencia2(A, B)` | — | Ambos a la misma potencia de 2 | Θ(n) |
| `multiplicacionClasica(A, B)` | A · B | Método del colegio | Θ(n²) |
| `karatsuba(A, B)` | A · B | Recursivo, tres productos | Θ(n^log₂3) |

### 9.2 Base aritmética (`src/aritmetica.h`, `src/aritmetica.cpp`)

- `sumar` recorre hasta la longitud del operando mayor y completa con ceros el más corto. El acarreo es siempre 0 o 1 y, si queda uno al final, agrega el dígito extra (999 + 1 = 1000).
- `restar` recorre hasta el tamaño **mayor** de los dos vectores, porque B puede ser más largo que A solo por ceros a la izquierda (`{5} − {3,0,0}`). Si el dígito queda negativo, suma 10 y pide prestado a la posición siguiente. Un segundo `assert` verifica que el último préstamo quede saldado.
- `comparar` y `aString` usan una función interna `longitudEfectiva`, que cuenta los dígitos sin los ceros a la izquierda. Así no tienen que copiar ni normalizar el operando.
- `desplazar` de un cero devuelve `{0}` y no `{0,0,0}`, para no fabricar ceros a la izquierda.
- `partir` con `A.size() ≤ m` devuelve `alta = {0}` y `baja` rellenada hasta *m* dígitos.

### 9.3 Algoritmos de multiplicación (`src/multiplicacion.h`, `src/multiplicacion.cpp`)

*(pendiente: decisiones de la implementación de `multiplicacionClasica` y `karatsuba` — caso base y umbral elegido, cuándo se rellena, cómo se manejan las copias.)*

### 9.4 Compilación

C++17, `g++ -std=c++17 -O2 -Wall -Wextra`. El `Makefile` funciona con `make` en Linux/macOS y con `mingw32-make` en Windows. No se compila con `-DNDEBUG`, para que los `assert` sigan activos. Instrucciones completas en el [README](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena#readme).

## 10. Validación de correctitud

### 10.1 Base aritmética (`tests/test_aritmetica.cpp`)

Pruebas sin frameworks externos. Imprimen `OK (N verificaciones)` o cada caso que falló, y terminan con código distinto de 0 si algo falla.

| Grupo | Qué verifica |
|---|---|
| Conversiones | `"0"`, `"000"`, `"0012300"` → `"12300"`, número de 500 dígitos ida y vuelta, entradas inválidas (`"12a3"`, `""`, `"-5"`) |
| `normalizar` / `comparar` | `{0,0,0}` → `{0}`, `{}` → `{0}`, igualdad con ceros a la izquierda, longitudes distintas |
| `sumar` | 999 + 1 = 1000, longitudes distintas, operandos sin normalizar, 300 dígitos contra una suma por columnas independiente, 999…9 (300) + 1 |
| `restar` | 1000 − 1, 1000 − 1000 = `{0}`, préstamos encadenados (100000 − 99999), B más largo por ceros |
| `desplazar` / `partir` | 123 · 10³, 0 · 10⁵ = `{0}`, mitad baja con ceros (`0005`), propiedad A = alta · 10^m + baja con 200 dígitos |
| `rellenarPotencia2` | 1 y 1 → 1, 3 y 5 → 8, 8 y 8 → 8, 9 y 2 → 16, el valor no cambia |
| Oráculo aleatorio | 20 000 casos de hasta 18 dígitos contra `unsigned long long`, usado **solo en el test** como referencia |
| Propiedades grandes | 500 casos de hasta 600 dígitos: A + B = B + A y (A + B) − B = A |

Resultado: `OK (61 verificaciones)` (g++ 10.3.0, TDM-GCC-64, Windows 11, commit `b5cf61b`).

### 10.2 Karatsuba contra la clásica (`tests/test_correctitud.cpp`)

Casos mínimos que exige el enunciado:

| Caso | Ejemplo | Resultado |
|---|---|---|
| Números de 1 dígito | 7 × 8 | *(pendiente)* |
| Muchos ceros a la izquierda | 0000123 × 00045 | *(pendiente)* |
| Ceros intercalados | 100200300 × 4000005 | *(pendiente)* |
| Longitudes impares antes del relleno | 12345 × 678 | *(pendiente)* |
| Producto grande | dos números de varios cientos de dígitos | *(pendiente)* |
| Multiplicar por 0 y por 1 | — | *(pendiente)* |
| Aleatorios masivos | *(pendiente: cantidad y rango)* | *(pendiente)* |

## 11. Experimentación

### 11.1 Montaje

*(pendiente: completar con los datos reales del equipo)*

- **Máquina:** procesador, RAM, sistema operativo.
- **Compilador y banderas:** g++ versión, `-std=c++17 -O2`.
- **Reloj:** `std::chrono::steady_clock` (monótono, no se ve afectado por cambios de la hora del sistema).
- **Tamaños:** 2, 4, 8, …, 4096 dígitos.
- **Repeticiones:** cada medición se repite hasta que el tiempo total supere con holgura la resolución del reloj, y se reporta el promedio por multiplicación.
- **Evitar que el compilador elimine el cálculo:** el resultado de cada multiplicación se consume (se acumula y se imprime).
- **Entradas:** números aleatorios de exactamente *n* dígitos, con semilla fija para que sea reproducible.

### 11.2 Tabla de tiempos

Fuente: `resultados/tiempos.csv`, generado por `bench/benchmark.cpp`.

| n (dígitos) | Clásica (µs) | Karatsuba (µs) | Karatsuba / Clásica |
|---|---|---|---|
| 2 | | | |
| 4 | | | |
| 8 | | | |
| 16 | | | |
| 32 | | | |
| 64 | | | |
| 128 | | | |
| 256 | | | |
| 512 | | | |
| 1024 | | | |
| 2048 | | | |
| 4096 | | | |

### 11.3 Gráfica

*(pendiente: gráfica de tiempo contra tamaño, idealmente en escala log-log, generada por `scripts/graficar.py`. En log-log las pendientes deben acercarse a 2 para la clásica y a 1.585 para Karatsuba.)*

## 12. Análisis de resultados

### 12.1 Punto de cruce

*(pendiente: tamaño a partir del cual Karatsuba es más rápido que la clásica, o explicación de por qué no aparece en el rango medido.)*

### 12.2 Por qué la clásica puede ganar con números pequeños

La complejidad asintótica describe cómo crece el costo cuando *n* tiende a infinito e ignora las constantes. Para *n* pequeño, esas constantes deciden:

- **Constantes ocultas.** La clásica hace *n²* operaciones muy baratas en dos ciclos simples sobre un solo arreglo. Karatsuba hace menos multiplicaciones, pero cada nivel paga además dos sumas para *P₃*, dos restas, dos desplazamientos y dos sumas de recomposición.
- **Copias y asignaciones de memoria.** Cada llamada recursiva crea vectores nuevos (`partir`, `sumar`, `restar`, `desplazar` devuelven copias). Reservar memoria en el heap cuesta mucho más que una multiplicación de dígitos.
- **Costo de la recursión.** Llamadas a función, pila y vectores pequeños en cada nivel.
- **Localidad de caché.** La clásica recorre la memoria de forma secuencial; Karatsuba salta entre muchos vectores pequeños.

Por eso las implementaciones reales usan un **umbral**: por debajo de cierto tamaño, el caso base delega en la clásica. *(pendiente: relacionar con el umbral elegido y con lo medido.)*