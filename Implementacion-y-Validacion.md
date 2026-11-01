# Implementación y Validación

Cómo está construido el código, por qué, y cómo se comprobó que funciona. La teoría está en el **[Informe Técnico](Informe-Tecnico)**.

---

## 1. Estructura del repositorio

```text
src/aritmetica.h / .cpp        (A)  sumar, restar, desplazar, partir, normalizar, conversiones
src/multiplicacion.h / .cpp    (B)  multiplicacionClasica, karatsuba
tests/test_aritmetica.cpp      (A)  61 verificaciones
tests/test_correctitud.cpp     (B)  6 608 verificaciones
bench/benchmark.cpp            (C)  medición de tiempos con steady_clock (make bench)
resultados/umbral.tsv          (B)  medición del umbral del caso base
resultados/tiempos.csv         (C)  tiempos de la clásica y de Karatsuba (umbral 1 y 32)
resultados/exponentes.txt      (C)  pendientes log-log y razones al duplicar n
resultados/grafica_*.png       (C)  gráficas de tiempo y de razón
scripts/graficar.py            (C)  genera las gráficas y exponentes.txt
informe/informe.pdf                 informe que se entrega (fuente: informe.md)
Makefile, README.md            (A)
```

## 2. Decisiones de diseño

### 2.1 Representación de los números

```cpp
using Numero = std::vector<int>;
```

- **Little-endian:** el índice 0 es el dígito **menos** significativo. `1234` se guarda como `{4,3,2,1}`.
- Cada elemento está en el rango `0..9`.
- El cero normalizado es `{0}`; ninguna función devuelve un vector vacío.
- Los "ceros a la izquierda" del número son ceros al **final** del vector.

**Por qué little-endian:**
- En la suma y la resta, el acarreo y el préstamo van del dígito menos significativo al más significativo. Con little-endian eso coincide con recorrer el vector de `i` a `i + 1`.
- Multiplicar por 10^k (`desplazar`) se reduce a insertar k ceros al inicio del vector.
- Partir un número en mitad baja y mitad alta es tomar un prefijo y un sufijo del vector.

**Restricción del enunciado:** no se usa `long long`, `__int128` ni otro tipo nativo para el número completo. `int` solo opera dígitos sueltos: como máximo 9 + 81 + 9 = 99 en la clásica.

### 2.2 Relleno a potencia de 2: una sola vez

`karatsuba()` rellena ambos operandos con ceros a la izquierda (`rellenarPotencia2`) **una sola vez, al inicio**, hasta la menor potencia de 2 que alcance para el más largo.

Dentro de la recursión **solo se igualan las longitudes**. La suma *x₁ + x₀* puede tener *m + 1* dígitos (99 + 99 = 198). Si se rellenara otra vez a potencia de 2, saltaría a 2m = n dígitos: *P₃* quedaría del mismo tamaño que el problema padre y se perdería Θ(n^log₂3). Con longitudes iguales pero no potencia de 2, `partir(x, n/2)` deja la mitad alta con un dígito más cuando *n* es impar, y el resultado sigue siendo correcto.

### 2.3 Convención de normalización

Toda función que devuelve un `Numero` lo devuelve normalizado, **excepto** `partir` y `rellenarPotencia2`. Esas dos conservan la longitud exacta a propósito, para que la recursión sea predecible. Todas las funciones **aceptan** operandos sin normalizar y de longitudes distintas.

### 2.4 Orden de la resta

`restar` trabaja sin signo y exige *A ≥ B*, condición que verifica con `assert`. El término central se calcula como `restar(restar(P3, P1), P2)`. Ninguna de las dos restas queda negativa, porque *P₃ − P₁ = P₂ + x₁y₀ + x₀y₁ ≥ P₂*.

### 2.5 Caso base con umbral

Cuando los operandos tienen `UMBRAL_KARATSUBA = 32` dígitos o menos, se usa `multiplicacionClasica`. El valor se midió; la justificación está en el [Informe, §8.5](Informe-Tecnico#85-por-qué-la-clásica-gana-con-números-pequeños-y-el-umbral).

`karatsuba(A, B, umbral)` acepta el umbral como tercer parámetro, con valor por defecto 32. Las pruebas usan `umbral = 1` (Karatsuba puro, hasta 1 dígito) para que la recursión se ejercite también en números pequeños.

## 3. Interfaz

| Función | Devuelve | Detalle | Costo |
|---|---|---|---|
| `desdeString(s)` | `Numero` | `"001234"` → `{4,3,2,1}`; lanza `std::invalid_argument` si la cadena es vacía o tiene un carácter que no es dígito | Θ(n) |
| `aString(A)` | `std::string` | Sin ceros a la izquierda; el cero es `"0"` | Θ(n) |
| `normalizar(A)` | Nada (modifica A) | Quita los ceros del final del vector; `{}` pasa a `{0}` | O(n) |
| `comparar(A, B)` | −1, 0, 1 | Ignora los ceros a la izquierda | O(n) |
| `sumar(A, B)` | A + B | Longitudes distintas; el resultado puede tener un dígito más | Θ(n) |
| `restar(A, B)` | A − B | Precondición A ≥ B (`assert`) | Θ(n) |
| `desplazar(A, k)` | A · 10^k | Inserta k ceros al inicio del vector | Θ(n + k) |
| `partir(A, m)` | `{alta, baja}` | `baja` = los m dígitos menos significativos; no normaliza | Θ(n) |
| `rellenarPotencia2(A, B)` | Nada (modifica A y B) | Ambos a la misma potencia de 2 | Θ(n) |
| `multiplicacionClasica(A, B)` | A · B | Método del colegio | Θ(n²) |
| `karatsuba(A, B, umbral = 32)` | A · B | Recursivo, tres productos | Θ(n^log₂3) |

## 4. Pseudocódigo

### 4.1 Multiplicación clásica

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

Son dos ciclos anidados con trabajo constante en cada paso: Θ(|A| · |B|).

### 4.2 Karatsuba (igual a `src/multiplicacion.cpp`)

```text
función karatsuba(A, B, umbral = 32):
    x, y ← copias de A, B
    rellenarPotencia2(x, y)                       // solo una vez
    retornar karatsubaRec(x, y, umbral)

función karatsubaRec(x, y, umbral):
    n ← max(|x|, |y|);  igualar x, y a longitud n con ceros
    si n ≤ umbral:
        retornar multiplicacionClasica(x, y)      // caso base
    m ← ⌊n / 2⌋
    (x1, x0) ← partir(x, m)
    (y1, y0) ← partir(y, m)

    P1 ← karatsubaRec(x1, y1, umbral)
    P2 ← karatsubaRec(x0, y0, umbral)
    P3 ← karatsubaRec(sumar(x1, x0), sumar(y1, y0), umbral)

    central ← restar(restar(P3, P1), P2)          // en este orden: nunca negativo

    retornar sumar(sumar(desplazar(P1, 2m), desplazar(central, m)), P2)
```

## 5. Detalles de la base aritmética (rol A)

- **`sumar`** recorre hasta la longitud del operando mayor y completa con ceros el más corto. El acarreo es siempre 0 o 1; si queda uno al final, agrega el dígito extra (999 + 1 = 1000).
- **`restar`** recorre hasta el tamaño **mayor** de los dos vectores, porque B puede ser más largo que A solo por ceros a la izquierda (`{5} − {3,0,0}`). Un segundo `assert` verifica que el último préstamo quede saldado.
- **`comparar`** y **`aString`** usan `longitudEfectiva`, que cuenta los dígitos sin los ceros a la izquierda, así que no copian el operando.
- **`desplazar`** de un cero devuelve `{0}` y no `{0,0,0}`.
- **`partir`** con `A.size() ≤ m` devuelve `alta = {0}` y `baja` rellenada hasta *m* dígitos.

## 6. Compilación

C++17 con `-std=c++17 -O2 -Wall -Wextra`.
- El `Makefile` funciona con `make` en Linux y macOS, y con `mingw32-make` en Windows.
- No se compila con `-DNDEBUG`, para que los `assert` sigan activos.
- Las instrucciones completas están en el [README](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena#readme).

```bash
make clean && make && make test
```

## 7. Validación de correctitud

Las dos suites funcionan sin frameworks externos:
- imprimen `OK (N verificaciones)` o cada caso que falló;
- terminan con código distinto de 0 si algo falla;
- usan semilla fija, así que siempre prueban los mismos casos.

### 7.1 Base aritmética: `tests/test_aritmetica.cpp` (rol A)

| Grupo | Qué verifica |
|---|---|
| Conversiones | `"0"`, `"000"`, `"0012300"` → `"12300"`; número de 500 dígitos ida y vuelta; entradas inválidas (`"12a3"`, `""`, `"-5"`) |
| `normalizar` / `comparar` | `{0,0,0}` → `{0}`; `{}` → `{0}`; igualdad con ceros a la izquierda; longitudes distintas |
| `sumar` | 999 + 1 = 1000; longitudes distintas; operandos sin normalizar; 300 dígitos contra una suma por columnas independiente |
| `restar` | 1000 − 1; 1000 − 1000 = `{0}`; préstamos encadenados (100000 − 99999); B más largo por ceros |
| `desplazar` / `partir` | 123 · 10³; 0 · 10⁵ = `{0}`; mitad baja con ceros; A = alta · 10^m + baja con 200 dígitos |
| `rellenarPotencia2` | 1 y 1 → 1; 3 y 5 → 8; 9 y 2 → 16; el valor no cambia |
| Oráculo aleatorio | 20 000 casos de hasta 18 dígitos contra `unsigned long long`, usado **solo en el test** |
| Propiedades grandes | 500 casos de hasta 600 dígitos: A + B = B + A y (A + B) − B = A |

### 7.2 Karatsuba contra la clásica: `tests/test_correctitud.cpp` (rol B)

Cada caso se multiplica tres veces: con la clásica, con Karatsuba (umbral 32) y con Karatsuba puro (umbral 1). Los tres resultados deben coincidir.

La clásica, a su vez, se compara con un resultado calculado aparte cuando existe uno:
- `unsigned long long` para números de hasta 9 dígitos;
- la fórmula exacta (10ⁿ − 1)² = 99…980…01 para los números grandes.

| Caso del enunciado | Casos probados | Resultado |
|---|---|---|
| Números de 1 dígito | Los 100 pares de 0×0 a 9×9 | Correcto |
| Muchos ceros a la izquierda | `0000000123 × 0045`, `000 × 0000007`, 31 ceros + `1` × `0009`, 41 ceros + `99` × `000099` | Correcto |
| Ceros intercalados | `100200300 × 4000005 = 400801701001500`, `1000000001²`, `10101010 × 1010101`, `90000009 × 70000007` | Correcto |
| Longitudes impares antes del relleno | Las 81 combinaciones de longitudes de 1 a 9 dígitos en cada factor; 333 × 7 dígitos; 1 × 513 dígitos | Correcto |
| Producto grande | 99…9² con 64, 255, 500 y 1024 nueves; 700 × 650 dígitos; **4096 × 4096 dígitos** | Correcto |
| Multiplicar por 0 y por 1 | Número de 257 dígitos × 0, 0 × número, × 1, 1 × número, 0 × 0 | Correcto |
| Aleatorias masivas | 3 000 pares con longitudes aleatorias de 1 a 300 dígitos | Correcto |

Los números de puros nueves obligan a llevar acarreo en todas las sumas. Así se prueba el caso en que *x₁ + x₀* tiene *m + 1* dígitos.

### 7.3 Resultados

| Suite | Resultado | Entorno |
|---|---|---|
| `test_aritmetica` | `OK (61 verificaciones)` | g++ 10.3.0 (TDM-GCC-64), Windows 11 · Apple clang 21, macOS |
| `test_correctitud` | `OK (6608 verificaciones)` | Apple clang 21, macOS (Apple M4), desde un clon limpio de `main` |
| `benchmark` | Los tres métodos dan el mismo producto en cada tamaño | g++ 13.3.0, Linux (Ubuntu 24.04) · Apple clang 21, macOS |

Todo compila sin advertencias con `-Wall -Wextra`.
