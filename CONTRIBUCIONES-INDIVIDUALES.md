# Contribuciones individuales

Qué hizo cada integrante, con respaldo verificable en los commits y archivos del repositorio [ADA_P2_Acevedo_Contreras_Pena](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena/commits/main).

| Integrante | Rol | Commits en `main` |
|---|---|---|
| Jerónimo Contreras | A: base aritmética y repositorio | 5 |
| Juan José Acevedo Otálvaro | B: algoritmos y validación | 7 |
| Juan Esteban Peña Rojas | C: experimentación y análisis | 1 |

---

## Jerónimo Contreras: base aritmética y repositorio (rol A)

### Estructura del repositorio
- Creó las carpetas (`src/`, `tests/`, `bench/`, `resultados/`, `scripts/`, `informe/`), el `.gitignore` y el `Makefile`.
- El `Makefile` compila con `make` en Linux/macOS y con `mingw32-make` en Windows: detecta `OS=Windows_NT` y ajusta la extensión de los ejecutables, el comando para borrar y la forma de invocar el programa.
- No define `NDEBUG`, para que los `assert` sigan activos.

### Interfaz y contratos
`src/aritmetica.h` define:
- la representación: `std::vector<int>` little-endian, dígitos 0..9, el cero es `{0}`;
- la convención de normalización;
- para cada función, sus precondiciones, postcondiciones y costo;
- el orden `restar(restar(P3, P1), P2)` que exige la Sección 3 del enunciado.

### Implementación de la base aritmética
`src/aritmetica.cpp` incluye `desdeString`, `aString`, `normalizar`, `comparar`, `sumar` (con acarreo y dígito extra), `restar` (con préstamo y precondición A ≥ B verificada con `assert`), `desplazar`, `partir` y `rellenarPotencia2`. Todas aceptan operandos de longitudes distintas y sin normalizar.

### Pruebas unitarias
`tests/test_aritmetica.cpp` (61 verificaciones) cubre:
- los casos de borde de cada función;
- una suma de 300 dígitos contra una suma por columnas independiente;
- 20 000 casos aleatorios contra `unsigned long long`;
- 500 casos grandes que verifican A + B = B + A y (A + B) − B = A.

### Documentación
- `README.md`.
- Primera versión de la wiki: Home, Informe Técnico (identidad, Teorema Maestro y árbol), Uso de IA y esta página.

**Respaldo verificable:**

| Commit | Descripción |
|---|---|
| `a051fe9` | Estructura del repo, .gitignore y Makefile (Linux y MinGW) |
| `5d8ec5b` | Interfaz de la base aritmética con contratos y representación little-endian |
| `e70c8a1` | Implementar conversiones, comparar, sumar, restar, desplazar, partir y relleno |
| `aa5d18c` | Pruebas unitarias de la aritmética con oráculo unsigned long long |
| `b5cf61b` | README: representación, compilación en Windows/Linux y estructura |

**Archivos:** `src/aritmetica.h`, `src/aritmetica.cpp`, `tests/test_aritmetica.cpp`, `Makefile`, `README.md`, `.gitignore`.

---

## Juan José Acevedo Otálvaro: algoritmos y validación (rol B)

### Algoritmos
`src/multiplicacion.h` y `src/multiplicacion.cpp`:
- **`multiplicacionClasica`:** el método del colegio, Θ(n²), con acarreo por fila.
- **`karatsuba`:** recursivo con la identidad de tres productos.
  - El término central se calcula como `restar(restar(P3, P1), P2)`.
  - Rellena a potencia de 2 una sola vez, al inicio, y dentro de la recursión solo iguala longitudes. Rellenar en cada llamada habría hecho que *P₃* tuviera el tamaño del padre.
  - Caso base con umbral de 32 dígitos, con el umbral como parámetro opcional.

### Medición del umbral del caso base
Midió Karatsuba con umbrales de 1 a 512 y tamaños de 16 a 4096 dígitos (`steady_clock`, repeticiones hasta superar 200 ms por medición). De ahí eligió y justificó **32 dígitos**: con ese umbral Karatsuba supera a la clásica desde 128 dígitos y es 5.6 veces más rápida en 4096. Los datos están en `resultados/umbral.tsv`.

### Validación
`tests/test_correctitud.cpp` (6 608 verificaciones) cubre todos los casos mínimos del enunciado y los recomendados: un dígito, ceros a la izquierda, ceros intercalados, longitudes impares, productos grandes hasta 4096 × 4096 dígitos, 0 y 1, y 3 000 casos aleatorios. Compara la clásica contra un oráculo independiente y Karatsuba (umbral 32 y umbral 1) contra la clásica. También agregó el objetivo correspondiente en el `Makefile`.

### Informe
- Borrador de la sección teórica: recurrencia, Teorema Maestro, árbol de recurrencia, por qué log₂3, comprobación experimental de las razones ≈ 3 y ≈ 4, y análisis del umbral.
- Corrección del contrato de `rellenarPotencia2` en `aritmetica.h`.
- Reorganización de la wiki.

**Respaldo verificable:**

| Commit | Descripción |
|---|---|
| `0ecfd95` | Multiplicación clásica y Karatsuba recursivo con umbral de caso base |
| `b51e42c` | Pruebas de correctitud de Karatsuba contra la clásica y objetivo en Makefile |
| `81647b3` | Medición del umbral del caso base de Karatsuba |
| `88ab2cf` | Borrador de la sección B del informe: Teorema Maestro, árbol de recurrencia y umbral |
| `3489239` | Comentarios más cortos y simples en multiplicación y pruebas de correctitud |
| `fac1805` | Corregir comentario de rellenarPotencia2: Karatsuba rellena solo al inicio |
| `d8a90dd` | Revisión final: README con multiplicación y estructura completa, informe.pdf regenerado y declaración de IA completa |

**Archivos:** `src/multiplicacion.h`, `src/multiplicacion.cpp`, `tests/test_correctitud.cpp`, `resultados/umbral.tsv`, `informe/seccion_B_recurrencia.md`, `Makefile` (objetivo `test_correctitud`).

---

## Juan Esteban Peña Rojas: experimentación y análisis (rol C)

### Benchmark
`bench/benchmark.cpp` mide la clásica, Karatsuba con umbral 1 y Karatsuba con umbral 32 para n = 2, 4, …, 4096 dígitos:
- reloj `std::chrono::steady_clock`;
- cada celda se repite hasta acumular al menos 200 ms, y se reporta la mediana de 5 ensayos;
- el resultado se consume sumando sus dígitos en un acumulador `volatile`;
- para cada n verifica que los tres métodos den el mismo producto.

Agregó el objetivo `make bench` al `Makefile`.

### Resultados y gráficas
`resultados/tiempos.csv` con los tiempos medidos, y `scripts/graficar.py`, que genera `resultados/grafica_tiempos.png` (log-log con referencias n² y n^log₂3), `resultados/grafica_razon.png` y `resultados/exponentes.txt` (pendientes log-log y razones al duplicar n).

### Informe
Armó el informe final (`informe/informe.md` e `informe/informe.pdf`) y redactó el análisis experimental: montaje, tabla, gráficas, punto de cruce, comparación con la cota asintótica, conclusiones y dificultades. Documentó la medición en el README.

**Respaldo verificable:**

| Commit | Descripción |
|---|---|
| `d57ca7d` | Actualización de código, informe y resultados de la práctica |

**Archivos:** `bench/benchmark.cpp`, `scripts/graficar.py`, `resultados/tiempos.csv`, `resultados/exponentes.txt`, `resultados/grafica_tiempos.png`, `resultados/grafica_razon.png`, `informe/informe.md`, `informe/informe.pdf`, `Makefile` (objetivo `bench`), `README.md` (sección de medición).
