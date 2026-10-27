# Práctica 2 — Multiplicación rápida de enteros: Karatsuba

**Análisis y Diseño de Algoritmos · EAFIT** · Divide y Vencerás — Recurrencias y Teorema Maestro

**Entrega:** domingo 1 de noviembre, 11:59 p.m. · **Repositorio:** [ADA_P2_Acevedo_Contreras_Pena](https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena)

Implementamos en C++17 la multiplicación clásica Θ(n²) y la de Karatsuba Θ(n<sup>log₂3</sup> ≈ n<sup>1.585</sup>) sobre enteros grandes guardados como dígitos en base 10. Deducimos y resolvemos la recurrencia por dos métodos y medimos desde qué tamaño Karatsuba es más rápida.

---

## Páginas

| Página | Contenido |
|---|---|
| **[Informe Técnico](Informe-Tecnico)** | El informe que se evalúa: identidad de Karatsuba, Teorema Maestro, árbol de recurrencia, por qué log₂3, análisis experimental, conclusiones, dificultades y declaración de IA. |
| **[Implementación y Validación](Implementacion-y-Validacion)** | Representación, decisiones de diseño, interfaz, pseudocódigo, compilación y pruebas de correctitud. |
| **[Contribuciones individuales](CONTRIBUCIONES-INDIVIDUALES)** | Qué hizo cada integrante, con sus commits y archivos. |
| **[Uso de Inteligencia Artificial](Uso-de-Inteligencia-Artificial)** | Declaración detallada de cada integrante. |
| **[Preparación de la defensa](Preparacion-Defensa)** | Preguntas probables y respuestas cortas para practicar. |

---

## Equipo y roles

| Integrante | Rol | Responsable de |
|---|---|---|
| Jerónimo Contreras | **A** — Base aritmética y repositorio | `aritmetica.h/.cpp`, pruebas unitarias, Makefile, README |
| Juan José Acevedo Otálvaro | **B** — Algoritmos y validación | `multiplicacion.h/.cpp`, pruebas de correctitud, Teorema Maestro y árbol |
| Juan Esteban Peña Rojas | **C** — Experimentación y análisis | `bench/benchmark.cpp`, `resultados/tiempos.csv`, gráfica, análisis experimental |

---

## Estado de los entregables

| Entregable (enunciado §6) | Estado | Responsable |
|---|---|---|
| Código C++ organizado y compilable | Listo | A, B |
| README con compilación, ejecución y representación | Parcial: falta describir `multiplicacion` y el umbral | A / B |
| Validación de Karatsuba contra la clásica | Listo: 6 669 verificaciones OK | B |
| Benchmark con `steady_clock` (2 a 4096 dígitos) | Pendiente | C |
| Tabla de tiempos y gráfica | Pendiente | C |
| Informe: identidad de Karatsuba | Listo | A |
| Informe: Teorema Maestro, árbol y log₂3 | Listo | A, B |
| Informe: análisis experimental | Parcial: umbral medido; falta el benchmark formal | B, C |
| Informe: conclusiones y dificultades | Pendiente | Todos |
| Declaración de uso de IA | Parcial: falta la de Peña | Todos |

**Rúbrica:** teoría 40 % · correctitud 30 % · experimentación 20 % · repositorio, commits e IA 10 %. Cada integrante tiene defensa individual.

---

## Compilar y probar

```bash
make        # Linux / macOS   (Windows: mingw32-make)
make test   # pruebas de la aritmética y de correctitud
```
