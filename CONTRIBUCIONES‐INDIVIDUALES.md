# Contribuciones individuales

**Proyecto:** `ADA_P2_Acevedo_Contreras_Pena`


---

## Juan José Acevedo Otálvaro — *(rol por confirmar)*

*(pendiente: implementación, validación o experimentación, según el rol asumido, con sus commits y archivos.)*

**Respaldo verificable:** *(pendiente)*

---

## Jerónimo Contreras — Base aritmética y repositorio

**5 commits** *(al 27 de octubre de 2026, autor "Trerass")*.

### Estructura del repositorio

Creación de la estructura de carpetas (`src/`, `tests/`, `bench/`, `resultados/`, `scripts/`, `informe/`), `.gitignore` y `Makefile`. El `Makefile` compila con `make` en Linux/macOS y con `mingw32-make` en Windows: detecta `OS=Windows_NT` y cambia la extensión de los ejecutables, el comando para borrar y la forma de invocar el programa. No define `NDEBUG`, para que los `assert` sigan activos.

### Interfaz y contratos

`src/aritmetica.h`: definición de la representación (`std::vector<int>` little-endian, dígitos 0..9, cero = `{0}`) y de la convención de normalización. Cada función documenta sus precondiciones, sus postcondiciones y su costo. Se dejó documentado que `restar` depende del orden `restar(restar(P3, P1), P2)` que exige la Sección 3 del enunciado.

### Implementación de la base aritmética

`src/aritmetica.cpp`: `desdeString`, `aString`, `normalizar`, `comparar`, `sumar` (con acarreo y dígito extra), `restar` (con préstamo y precondición A ≥ B verificada con `assert`), `desplazar`, `partir` y `rellenarPotencia2`. Todas aceptan operandos de longitudes distintas y sin normalizar, como exige la Sección 3, porque x₁ + x₀ puede tener m + 1 dígitos.

### Pruebas unitarias

`tests/test_aritmetica.cpp`, sin frameworks externos. Cubre:
- casos de borde de cada función;
- una suma de 300 dígitos verificada contra una suma por columnas independiente;
- 20 000 casos aleatorios contra `unsigned long long`, usado solo como oráculo dentro del test;
- 500 casos grandes (hasta 600 dígitos) que verifican A + B = B + A y (A + B) − B = A.

### Documentación

`README.md` con la representación, la interfaz, la compilación en Windows y Linux y la estructura del repositorio. Wiki del proyecto: Home, Informe Técnico (deducción de la identidad, Teorema Maestro y árbol de recurrencia), Uso de IA y esta página.

**Respaldo verificable:**

| Commit | Descripción |
|---|---|
| `a051fe9` | Estructura del repo, .gitignore y Makefile (Linux y MinGW) |
| `5d8ec5b` | Interfaz de la base aritmética con contratos y representación little-endian |
| `e70c8a1` | Implementar conversiones, comparar, sumar, restar, desplazar, partir y relleno |
| `aa5d18c` | Pruebas unitarias de la aritmética con oráculo unsigned long long |
| `b5cf61b` | README: representación, compilación en Windows/Linux y estructura |

Archivos: `src/aritmetica.h`, `src/aritmetica.cpp`, `tests/test_aritmetica.cpp`, `Makefile`, `README.md`, `.gitignore`.

---

## Juan Esteban Peña Rojas — *(rol por confirmar)*

*(pendiente: implementación, validación o experimentación, según el rol asumido, con sus commits y archivos.)*