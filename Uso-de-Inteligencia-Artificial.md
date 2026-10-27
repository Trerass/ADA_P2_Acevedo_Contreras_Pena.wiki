# Uso de Inteligencia Artificial

Declaración según la Sección 7 del enunciado: qué herramientas de IA se usaron y para qué. La IA se usó como apoyo (aclarar conceptos, implementar con revisión, depurar, mejorar la redacción). Cada integrante debe poder explicar cada línea de código y cada paso del informe.

| Integrante | Herramienta | Uso principal |
|---|---|---|
| Acevedo Otálvaro, Juan José | Claude (Claude Code) | Implementación y pruebas de los algoritmos, medición del umbral, borrador teórico, wiki |
| Contreras, Jerónimo | Claude | Organización del trabajo, revisión del repositorio, redacción de la wiki, corrección de errores |
| Peña Rojas, Juan Esteban | Pendiente | Pendiente |

Los resultados de las pruebas y las mediciones salen de ejecutar el código en los computadores de los integrantes; la IA no inventó ningún resultado.

<details>
<summary><b>Metodología del registro</b> (cómo se armó y qué distingue una sugerencia de la IA de una decisión aplicada)</summary>

Este registro no es una transcripción literal de las conversaciones con la IA. Es una **bitácora cronológica y resumida** que conserva lo relevante: consultas, decisiones, código propuesto o revisado, pruebas y cambios.

Cada entrada responde a dos preguntas:

1. **¿Qué se estaba haciendo?** La tarea o etapa del proyecto.
2. **¿Qué papel tuvo la IA?** Explicar, proponer, implementar, revisar, detectar problemas u organizar.

Que una entrada diga que la IA propuso algo **no significa que la propuesta se haya incorporado al proyecto**; cuando se incorporó, se dice explícitamente.

```text
Tarea → Consulta a la IA → Explicación / propuesta / revisión
      → Decisión del integrante → Implementación
      → Compilación y pruebas locales → Resultado real → Registro
```

</details>

---

## Acevedo — Algoritmos y validación (rol B)

Se usó Claude Code (Anthropic) en una sesión de trabajo sobre el repositorio.

<details>
<summary><b>Registro, entrada por entrada</b></summary>

### Entrada 1 — Comprensión del proyecto y elección de rol
La IA resumió el enunciado y la guía del grupo, explicó la identidad de Karatsuba y los tres roles, y revisó el estado del repositorio. Recomendó el rol B porque ya no estaba bloqueado y cubre la parte teórica, que pesa 40 %. **Decisión del integrante:** tomar el rol B.

### Entrada 2 — Implementación de los algoritmos
La IA implementó `multiplicacionClasica` y `karatsuba` sobre las funciones del rol A y explicó cada decisión. Detectó que rellenar a potencia de 2 en cada llamada recursiva haría que *P₃* tuviera el tamaño del padre, y propuso rellenar solo al inicio. **Incorporado**, después de revisar el argumento.

### Entrada 3 — Pruebas de correctitud
La IA escribió `tests/test_correctitud.cpp` con los casos mínimos del enunciado, oráculos independientes y pruebas aleatorias. **Resultado real:** `OK`, compilado y ejecutado en el computador del integrante.

### Entrada 4 — Umbral del caso base
Con caso base de 1 dígito, Karatsuba era más lenta que la clásica en todo el rango. La IA preparó una medición de umbrales de 1 a 512 con `steady_clock`. **Decisión del integrante:** umbral de 32 dígitos, justificado con los datos de `resultados/umbral.tsv`.

### Entrada 5 — Borrador teórico
La IA redactó el borrador de la recurrencia, el Teorema Maestro, el árbol y por qué log₂3, con las razones medidas al duplicar *n*. El integrante lo revisó y la IA le explicó cada paso en lenguaje simple para preparar la defensa.

### Entrada 6 — Revisión y documentación
La IA simplificó los comentarios del código, corrigió el contrato de `rellenarPotencia2` en `aritmetica.h`, verificó que todo pasara desde un clon limpio y reorganizó esta wiki.

</details>

---

## Contreras — Base aritmética y repositorio (rol A)

Se usó para entender el enunciado y organizar el trabajo del grupo, para revisar el repositorio y como apoyo en la redacción de la wiki. Los resultados de las pruebas provienen de ejecutar el código en el computador del integrante.

<details>
<summary><b>Registro, entrada por entrada</b></summary>

### Entrada 1 — Comprensión del enunciado y división del trabajo
Se pidió a la IA analizar el enunciado `ADA_Practica2_DyV.pdf` y proponer una división de tareas para tres integrantes. La IA resumió:
- las reglas de diseño de la Sección 3 y la interfaz de la Sección 4;
- los casos mínimos de validación y el protocolo de medición;
- el contenido del informe, la defensa individual y la rúbrica.

Propuso tres roles (A: base aritmética y repositorio; B: algoritmos y validación; C: experimentación y análisis) y un cronograma hasta el 1 de noviembre.

### Entrada 2 — Revisión del repositorio y documentación en la wiki
Se pidió a la IA revisar el repositorio y redactar la wiki con la información que había en él.

### Entrada 3 — Verificación y corrección de errores
Se usó la IA para revisar el código en VS Code, detectar errores y corregirlos.

</details>

---

## Peña — Experimentación y análisis (rol C)

> **Pendiente (Juan Esteban Peña):** indicar la herramienta y para qué se usó, con el mismo formato de registro de las secciones anteriores. Si no se usó IA, decirlo explícitamente.
