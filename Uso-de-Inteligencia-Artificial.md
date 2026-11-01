# Uso de Inteligencia Artificial

Declaración según la Sección 7 del enunciado: qué herramientas de IA se usaron y para qué. La IA se usó como apoyo (aclarar conceptos, implementar con revisión, depurar, mejorar la redacción). Cada integrante debe poder explicar cada línea de código y cada paso del informe.

| Integrante | Herramienta | Uso principal |
|---|---|---|
| Acevedo Otálvaro, Juan José | ChatGPT | Organización del Rol B, revisión del código y de las pruebas, interpretación de los resultados y revisión de la teoría |
| Contreras, Jerónimo | Claude | Organización del trabajo, revisión del repositorio, redacción de la wiki, corrección de errores |
| Peña Rojas, Juan Esteban | Claude | Borrador del benchmark y del script de gráficas, ejecución de las mediciones, borrador y redacción final del informe |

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

### 1. Información general

| | |
|---|---|
| **Proyecto** | ADA Práctica 2 — Multiplicación de Karatsuba |
| **Repositorio del equipo** | https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena |
| **Rol del estudiante** | Rol B — Algoritmos y validación |
| **Herramienta de IA** | ChatGPT |
| **Periodo registrado** | 27 de octubre de 2026 |
| **Total de interacciones registradas** | 8 |

### 2. Objetivo del uso de IA

Se utilizó inteligencia artificial como herramienta de apoyo durante la revisión y validación de la implementación de los algoritmos de multiplicación clásica y Karatsuba.

La asistencia se concentró en comprender las responsabilidades del Rol B, revisar el código y las pruebas existentes, interpretar los resultados de las verificaciones automatizadas, detectar posibles inconsistencias entre la documentación y la implementación, y evaluar la justificación teórica de la complejidad algorítmica.

La IA se empleó como apoyo para el análisis y la revisión técnica. Las pruebas locales, las comprobaciones del repositorio y las verificaciones finales descritas en este registro corresponden a resultados reportados por el estudiante.

### 3. Registro cronológico de interacciones

<details>
<summary><b>Interacciones con ChatGPT (001 a 008)</b></summary>

#### Interacción 001 — Establecimiento del registro de uso de IA

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** establecer un registro de las interacciones con inteligencia artificial relacionadas con la práctica de Karatsuba, con el propósito de documentar su utilización y facilitar la elaboración de la declaración final de uso de IA.

**Asistencia proporcionada:** se estableció una estructura para registrar las consultas y la asistencia recibida, y se revisaron las consideraciones relacionadas con la declaración del uso de inteligencia artificial en el trabajo académico.

**Resultado:** se definió el criterio de mantener un registro cronológico de las solicitudes, los análisis realizados y los resultados reportados.

#### Interacción 002 — Revisión inicial de la distribución de responsabilidades

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** analizar un documento relacionado con la organización del trabajo del equipo.

**Asistencia proporcionada:** se revisó el material inicialmente proporcionado y se identificó que correspondía a la guía oficial de la práctica, no al documento específico de distribución de responsabilidades que se pretendía analizar.

**Resultado:** se aclaró la diferencia entre los documentos y se solicitó el material apropiado para continuar con el análisis.

#### Interacción 003 — Análisis de la guía del equipo y delimitación del Rol B

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** proporcionar el documento correcto del equipo para analizar la distribución de responsabilidades, las dependencias y la planificación del trabajo.

**Asistencia proporcionada:** se examinó la guía del equipo para identificar las responsabilidades asignadas al Rol B, sus dependencias con los demás integrantes y las tareas correspondientes a la implementación y validación de los algoritmos.

**Resultado:** se delimitaron las principales responsabilidades del estudiante:
- implementación de la multiplicación clásica;
- implementación de Karatsuba;
- validación de la correctitud;
- revisión de las pruebas;
- justificación de las recurrencias y del análisis de complejidad.

#### Interacción 004 — Elaboración de un plan de trabajo para el Rol B

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** obtener un plan paso a paso para completar las responsabilidades del Rol B.

**Asistencia proporcionada:** se organizó el trabajo en etapas, desde la revisión de los requisitos y la implementación hasta las pruebas, el análisis teórico y la documentación. Posteriormente, el estudiante indicó que prefería comenzar directamente con la etapa de validación, en lugar de seguir todas las etapas secuencialmente.

**Resultado:** se priorizó la revisión de la implementación existente y de sus pruebas, evitando rehacer tareas que ya estaban realizadas.

#### Interacción 005 — Auditoría del repositorio y revisión de la implementación

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** revisar directamente el repositorio del equipo (https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena) para evaluar la implementación de Karatsuba y las pruebas disponibles.

**Asistencia proporcionada:** se revisaron los archivos relacionados con la multiplicación, las operaciones aritméticas, las pruebas, la configuración de compilación y la sección teórica del informe. El análisis abarcó, entre otros: `src/multiplicacion.cpp`, `src/multiplicacion.h`, `src/aritmetica.h`, `src/aritmetica.cpp`, `tests/test_correctitud.cpp`, `tests/test_aritmetica.cpp`, `Makefile`, `informe/seccion_B_recurrencia.md`, `README.md` y `resultados/umbral.tsv`.

Se identificó una inconsistencia entre el contrato documentado de `rellenarPotencia2` y el comportamiento de la implementación. El contrato indicaba que el relleno debía efectuarse en cada llamada recursiva, mientras que el código realizaba el relleno inicial en la función pública `karatsuba()` y, posteriormente, igualaba las longitudes de los operandos dentro de la función recursiva.

Se analizó por qué introducir un relleno a potencias de dos en cada llamada recursiva podría impedir que el tamaño del problema disminuyera adecuadamente, especialmente cuando las sumas intermedias producen operandos de longitud superior a la mitad del tamaño original.

**Resultado:** se recomendó mantener la estrategia de implementación y corregir la documentación para que reflejara el comportamiento real del algoritmo, en lugar de modificar innecesariamente la recursión.

#### Interacción 006 — Interpretación de las primeras pruebas locales

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** interpretar la salida de las pruebas de aritmética y correctitud ejecutadas localmente.

**Resultados reportados por el estudiante:**

```text
OK (61 verificaciones)
OK (6608 verificaciones)
```

**Asistencia proporcionada:** se interpretaron los resultados como evidencia favorable de la correctitud de las operaciones aritméticas y de la multiplicación para los casos cubiertos por las pruebas. También se reiteró la necesidad de resolver la inconsistencia documental identificada en la interacción anterior, y se recomendó volver a ejecutar la compilación y las pruebas después de la modificación del comentario.

**Resultado:** las pruebas reportadas pasaron sin errores. Se mantuvo la recomendación de verificar nuevamente el estado final tras actualizar la documentación.

#### Interacción 007 — Segunda ejecución de las pruebas

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** compartir los resultados de una nueva ejecución de los comandos de compilación y pruebas.

**Comandos reportados:**

```bash
make clean
make
make test
```

La salida incluyó también la compilación de los ejecutables de prueba y su ejecución individual.

**Resultados reportados:**

```text
OK (61 verificaciones)
OK (6608 verificaciones)
```

**Asistencia proporcionada:** se interpretaron los resultados como una nueva validación satisfactoria de los casos cubiertos por las pruebas. Se distinguió entre la correctitud funcional observada y otras cuestiones que requieren análisis independiente, como el rendimiento del umbral de Karatsuba y la demostración matemática completa de determinados detalles de la recurrencia.

**Resultado:** se consideró satisfactoria la validación local reportada y se identificaron tres comprobaciones finales:
1. Verificar la consistencia del contrato de `rellenarPotencia2`.
2. Revisar la justificación de la recurrencia.
3. Confirmar el estado final del repositorio y las pruebas.

#### Interacción 008 — Verificación final de la implementación, la teoría y Git

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** informar que las tres comprobaciones finales se habían completado sin necesidad de realizar más cambios y presentar la evidencia obtenida.

**Verificaciones reportadas por el estudiante:**

- **Contrato de `rellenarPotencia2`:** el comentario de `src/aritmetica.h` indicaba que el relleno se efectúa una sola vez al inicio. Esto coincidía con la implementación: la función se invoca desde `karatsuba()`, mientras que las llamadas recursivas no la invocan.
- **Recurrencia de Karatsuba:** se reportó la justificación de la recurrencia $T(n) = 3T(n/2) + cn$. Se indicó que el análisis contempla las operaciones lineales de cada llamada, la aplicación del teorema maestro y el árbol de recurrencia. También se reportó que el informe considera los operandos intermedios que pueden tener $n/2 + 1$ dígitos y el efecto del umbral de multiplicación clásica sobre las constantes.
- **Estado del repositorio y reproducibilidad:** el estudiante informó que la rama local `main` coincidía con `origin/main`, en el commit `fac1805`, y que no había cambios pendientes. También informó que clonó el repositorio desde cero y ejecutó las pruebas en ese clon, con resultado `OK (61 verificaciones)` y `OK (6608 verificaciones)`.

**Asistencia proporcionada:** se evaluó la evidencia presentada y se concluyó que la implementación y la validación de correctitud podían darse por cerradas, según los resultados reportados. Se mantuvieron explícitas dos limitaciones:
- el umbral 32 requiere validación mediante el benchmark formal del Rol C; las mediciones realizadas en un Mac M4 no demuestran que sea óptimo en todos los entornos;
- la sección teórica cita el argumento de CLRS para pisos y techos, pero no desarrolla todos los pasos de esa demostración.

**Resultado:** se consideró completada la parte de implementación y validación correspondiente al Rol B, sin necesidad de modificar nuevamente el algoritmo.

</details>

### 4. Resumen de la asistencia recibida

La asistencia de IA se concentró en cuatro áreas.

| Área | Asistencia recibida |
|---|---|
| Organización del trabajo | Identificación de responsabilidades, dependencias y tareas del Rol B. |
| Revisión de código | Análisis de la implementación de multiplicación clásica y Karatsuba, y detección de una inconsistencia documental. |
| Validación | Interpretación de los resultados de las pruebas y recomendación de ejecutar verificaciones después de los cambios. |
| Análisis teórico | Revisión del planteamiento de la recurrencia, el teorema maestro y las limitaciones pendientes de la demostración. |

La IA no sustituyó las pruebas automatizadas ni las verificaciones del repositorio. Las salidas de las pruebas y las comprobaciones finales fueron comunicadas por el estudiante.

### 5. Resultados de validación reportados

| Verificación | Resultado |
|---|---|
| Pruebas de operaciones aritméticas | 61 verificaciones aprobadas |
| Pruebas de multiplicación | 6 608 verificaciones aprobadas |
| Total de verificaciones | 6 669 |
| Repetición de las pruebas | Resultados satisfactorios reportados |
| Ejecución desde un clon limpio | Resultados satisfactorios reportados |
| Estado de Git | `main` sincronizada con `origin/main`, commit `fac1805` |
| Consistencia del contrato de relleno | Confirmada por el estudiante |
| Análisis de complejidad | Justificación reportada, con una limitación documental pendiente |
| Validación formal del umbral 32 | Pendiente del benchmark del Rol C |

**Nota:** los resultados anteriores corresponden a la salida y a las comprobaciones comunicadas por el estudiante. Este registro no afirma que ChatGPT haya ejecutado independientemente las pruebas o inspeccionado el estado del repositorio en el momento de la validación final.

### 6. Limitaciones identificadas

Al cerrar la participación de IA en el Rol B, se mantienen las siguientes limitaciones:

1. **Rendimiento empírico:** la elección del umbral 32 debe evaluarse con el benchmark formal del Rol C. Las mediciones en un equipo concreto no garantizan que sea el umbral óptimo en otros entornos.
2. **Demostración teórica:** aunque se reportó la aplicación del teorema maestro y el análisis mediante el árbol de recurrencia, el argumento de CLRS relativo a pisos y techos no está desarrollado paso a paso en la sección revisada.
3. **Alcance de las pruebas:** las 6 669 verificaciones reportadas respaldan los casos cubiertos, pero no constituyen una demostración formal exhaustiva de correctitud para todas las entradas posibles.

### 7. Declaración final de uso de IA

La inteligencia artificial se utilizó como herramienta de apoyo para organizar el trabajo asignado, revisar la implementación de los algoritmos, analizar la consistencia de la documentación, interpretar los resultados de las pruebas y revisar la justificación teórica de la complejidad de Karatsuba.

La asistencia permitió identificar una inconsistencia entre el contrato documentado de `rellenarPotencia2` y el comportamiento del código, así como delimitar las cuestiones que debían permanecer pendientes, en particular la validación formal del umbral de rendimiento y el desarrollo detallado del argumento sobre pisos y techos.

Las pruebas locales, la repetición de las verificaciones, la comprobación del estado de Git y la ejecución desde un clon limpio fueron reportadas por el estudiante. La evaluación final de la implementación se basó en la evidencia comunicada durante la conversación.

El uso de IA no se presenta como sustituto de la responsabilidad del estudiante sobre el código, las pruebas, la comprensión del análisis algorítmico ni la veracidad de los resultados incluidos en el informe académico.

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

Se usó Claude como apoyo para escribir el borrador de `bench/benchmark.cpp` y de `scripts/graficar.py`, ejecutar las mediciones y redactar el borrador del informe a partir del código del proyecto. También se usó para parafrasear el informe y darle un registro más formal para la lectura del profesor. Los tiempos de `resultados/tiempos.csv` salen de ejecutar el benchmark.
