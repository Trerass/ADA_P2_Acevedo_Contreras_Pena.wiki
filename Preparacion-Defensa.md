# Preparación de la defensa

Cada integrante responde 2 o 3 preguntas sobre **cualquier** parte: la identidad, la recurrencia o una decisión de implementación (enunciado §8). Todos deben poder contestar todo, no solo su parte.

Practiquen en voz alta y sin mirar. Abran cada respuesta solo después de intentarlo.

---

## Identidad de Karatsuba

<details><summary><b>¿Por qué 3 productos y no 4?</b></summary>

Porque el término central *x₁y₀ + x₀y₁* no se necesita por partes, solo su suma. Al calcular *P₃ = (x₁ + x₀)(y₁ + y₀)* salen los cuatro productos juntos, y la suma central se obtiene restando: *P₃ − P₁ − P₂*. Se cambia una multiplicación por sumas y restas, que son lineales.
</details>

<details><summary><b>Muestra el álgebra de P₃.</b></summary>

*P₃ = x₁y₁ + x₁y₀ + x₀y₁ + x₀y₀ = P₁ + (x₁y₀ + x₀y₁) + P₂*. Despejando: *x₁y₀ + x₀y₁ = P₃ − P₁ − P₂*.
</details>

<details><summary><b>¿Por qué se calcula P₃ − P₁ antes de restar P₂?</b></summary>

Porque `restar` no maneja negativos. *P₃ − P₁ = P₂ + x₁y₀ + x₀y₁ ≥ P₂*, así que con ese orden ninguna resta da negativo y no hace falta aritmética con signo.
</details>

## Recurrencia

<details><summary><b>¿De dónde sale T(n) = 3T(n/2) + Θ(n)?</b></summary>

- El **3** son los tres productos recursivos (*P₁*, *P₂*, *P₃*).
- El **n/2** es porque cada producto usa mitades.
- El **Θ(n)** son las sumas, las restas, `partir` y `desplazar`: diez operaciones lineales.
</details>

<details><summary><b>¿Qué caso del Teorema Maestro es y por qué?</b></summary>

*a = 3*, *b = 2*, *f(n) = n*, y *n^(log_b a) = n^(log₂3) ≈ n^1.585*. Como *f(n) = O(n^(1.585 − ε))* con *ε ≈ 0.585 > 0*, es el **caso 1**: dominan las hojas y *T(n) = Θ(n^log₂3)*.
</details>

<details><summary><b>¿Qué aporta el árbol que no aporta el Teorema Maestro?</b></summary>

Muestra **por qué** dominan las hojas. El nivel *i* tiene *3^i* nodos de tamaño *n/2^i* y cuesta *cn·(3/2)^i*. Esa serie geométrica es creciente (razón 3/2 > 1), así que la domina el último nivel, que tiene *3^(log₂n) = n^(log₂3)* hojas. La altura es *log₂n*.
</details>

<details><summary><b>¿De dónde sale log₂3?</b></summary>

Es el número de hojas: *3^(log₂n) = n^(log₂3)*. El 3 son los subproblemas y el 2 es cuánto se reduce el tamaño. Al duplicar *n* el tiempo se triplica; con 4 productos se cuadruplicaría (n²).
</details>

<details><summary><b>¿Por qué 3^(log₂n) = n^(log₂3)?</b></summary>

*3^(log₂n) = (2^(log₂3))^(log₂n) = 2^(log₂3 · log₂n) = (2^(log₂n))^(log₂3) = n^(log₂3)*.
</details>

## Implementación

<details><summary><b>¿Para qué se rellena a potencia de 2?</b></summary>

Para que al partir siempre haya mitades exactas, *m = n/2*.
</details>

<details><summary><b>¿Por qué se rellena solo una vez y no en cada llamada?</b></summary>

*x₁ + x₀* puede tener *m + 1* dígitos. Si se rellenara a potencia de 2, saltaría a *2m = n*: *P₃* tendría el tamaño del padre y se perdería *Θ(n^log₂3)*. Por eso dentro de la recursión solo se igualan longitudes, y las auxiliares aceptan longitudes variables.
</details>

<details><summary><b>¿Por qué la clásica es más rápida con números pequeños?</b></summary>

Por las constantes ocultas. Karatsuba crea vectores nuevos en cada llamada (copias y memoria del heap), hace llamadas recursivas y diez operaciones lineales por nivel. La clásica son dos ciclos simples sobre un arreglo. La complejidad asintótica ignora esas constantes; con *n* pequeño son las que deciden.
</details>

<details><summary><b>¿Por qué el umbral es 32?</b></summary>

Se midió:
- Con *n = 32* gana la clásica (1.7 µs contra 2.4 µs de un nivel de Karatsuba).
- Con *n = 64* empatan (6.3 µs contra 6.2 µs).

Por debajo de 32 no conviene partir. El umbral no cambia el orden, solo la constante: el árbol tiene *(n/n₀)^(log₂3)* hojas de costo *n₀²*.
</details>

<details><summary><b>¿Cuál es el punto de cruce?</b></summary>

Con umbral 32, Karatsuba empata con la clásica en *n = 32* y la supera desde *n = 64* (benchmark del rol C); en *n = 4096* es 3.9 veces más rápida. Con umbral 1 no hay cruce hasta 4096: sigue siendo 7.8 veces más lenta, y el cruce estimado está cerca de 5·10⁵ dígitos.
</details>

<details><summary><b>¿Cómo saben que Karatsuba está bien?</b></summary>

Se comparó contra la clásica en 6 608 verificaciones, que incluyen todos los casos del enunciado y 3 000 casos aleatorios. A su vez, la clásica se comparó contra `unsigned long long` en números pequeños y contra la fórmula exacta de (10ⁿ − 1)² en números grandes.
</details>

<details><summary><b>¿Por qué little-endian?</b></summary>

- El acarreo avanza en el mismo sentido en que se recorre el vector.
- `desplazar` es insertar ceros al inicio.
- `partir` es tomar un prefijo y un sufijo.
</details>
