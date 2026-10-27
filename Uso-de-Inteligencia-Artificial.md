# Uso de Inteligencia Artificial

Declaración según la Sección 7 del enunciado: qué herramientas de IA se usaron y para qué. La IA se usó como apoyo (aclarar conceptos, implementar con revisión, depurar, mejorar la redacción). Cada integrante debe poder explicar cada línea de código y cada paso del informe.

| Integrante | Herramienta | Uso principal |
|---|---|---|
| Acevedo Otálvaro, Juan José | ChatGPT, Claude Code | Claude Code: implementación y pruebas, umbral, borrador teórico, wiki. ChatGPT: revisión del código, de las pruebas y de la teoría |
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

### 1. Información general

| | |
|---|---|
| **Proyecto** | ADA Práctica 2 — Multiplicación de Karatsuba |
| **Repositorio del equipo** | https://github.com/Trerass/ADA_P2_Acevedo_Contreras_Pena |
| **Rol del estudiante** | Rol B — Algoritmos y validación |
| **Herramientas de IA** | ChatGPT (OpenAI) y Claude Code (Anthropic) |
| **Periodo registrado** | 27 de octubre de 2026 |
| **Total de interacciones registradas** | 17 (8 con ChatGPT y 9 con Claude Code) |

### 2. Objetivo del uso de IA

Se utilizó inteligencia artificial como herramienta de apoyo durante la implementación, la revisión y la validación de los algoritmos de multiplicación clásica y Karatsuba. Las herramientas cumplieron funciones distintas:

- **Claude Code** trabajó directamente sobre el repositorio. Explicó el proyecto y los roles, implementó `multiplicacionClasica` y `karatsuba` con sus pruebas, midió el umbral del caso base, redactó el borrador de la sección teórica y organizó la wiki. Todo cambio pasó por la revisión y la decisión del estudiante antes de incorporarse.
- **ChatGPT** se usó como revisor independiente. Revisó el código y las pruebas, interpretó los resultados de las verificaciones, detectó una inconsistencia entre la documentación y la implementación, y evaluó la justificación teórica de la complejidad.

Las pruebas locales, las comprobaciones del repositorio y las verificaciones finales de este registro corresponden a resultados de ejecutar el código en el computador del estudiante.

### 3. Registro cronológico de interacciones

<details>
<summary><b>3.1 Interacciones con ChatGPT (001 a 008)</b></summary>

#### Interacción 001 — Establecimiento del registro de uso de IA

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** establecer un registro de las interacciones con inteligencia artificial relacionadas con la práctica, para documentar su uso y facilitar la declaración final.

**Asistencia proporcionada:** se definió una estructura para registrar las consultas y la asistencia recibida, y se revisaron las consideraciones sobre la declaración del uso de IA en el trabajo académico.

**Resultado:** se acordó mantener un registro cronológico de las solicitudes, los análisis y los resultados reportados.

#### Interacción 002 — Revisión inicial de la distribución de responsabilidades

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** analizar un documento sobre la organización del trabajo del equipo.

**Asistencia proporcionada:** se revisó el material y se identificó que correspondía a la guía oficial de la práctica, no al documento de distribución de responsabilidades que se pretendía analizar.

**Resultado:** se aclaró la diferencia entre los documentos y se pidió el material correcto.

#### Interacción 003 — Análisis de la guía del equipo y delimitación del Rol B

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** analizar la guía del equipo: distribución de responsabilidades, dependencias y planificación.

**Asistencia proporcionada:** se identificaron las responsabilidades del Rol B, sus dependencias con los demás integrantes y las tareas de implementación y validación.

**Resultado:** se delimitaron las responsabilidades del estudiante:
- implementación de la multiplicación clásica;
- implementación de Karatsuba;
- validación de la correctitud;
- revisión de las pruebas;
- justificación de las recurrencias y del análisis de complejidad.

#### Interacción 004 — Plan de trabajo para el Rol B

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** obtener un plan paso a paso para completar el Rol B.

**Asistencia proporcionada:** se organizó el trabajo en etapas: requisitos, implementación, pruebas, análisis teórico y documentación. El estudiante indicó que prefería empezar directamente por la validación.

**Resultado:** se priorizó revisar la implementación existente y sus pruebas, sin rehacer tareas ya hechas.

#### Interacción 005 — Auditoría del repositorio y revisión de la implementación

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** revisar el repositorio del equipo para evaluar la implementación de Karatsuba y las pruebas.

**Asistencia proporcionada:** se revisaron `src/multiplicacion.h`, `src/multiplicacion.cpp`, `src/aritmetica.h`, `src/aritmetica.cpp`, `tests/test_correctitud.cpp`, `tests/test_aritmetica.cpp`, `Makefile`, `informe/seccion_B_recurrencia.md`, `README.md` y `resultados/umbral.tsv`.

Se identificó una inconsistencia: el contrato de `rellenarPotencia2` indicaba que el relleno debía hacerse en cada llamada recursiva, mientras que el código rellena solo en la función pública `karatsuba()` y, dentro de la recursión, iguala las longitudes de los operandos. Se analizó por qué rellenar a potencia de 2 en cada llamada podría impedir que el tamaño del problema disminuyera adecuadamente cuando las sumas intermedias tienen más de la mitad de los dígitos.

**Resultado:** se recomendó mantener la implementación y corregir la documentación para que reflejara el comportamiento real del algoritmo.

#### Interacción 006 — Interpretación de las primeras pruebas locales

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** interpretar la salida de las pruebas ejecutadas localmente.

**Resultados reportados por el estudiante:**

```text
OK (61 verificaciones)
OK (6608 verificaciones)
```

**Asistencia proporcionada:** los resultados se interpretaron como evidencia favorable de la correctitud para los casos cubiertos. Se reiteró la necesidad de corregir la inconsistencia documental y de volver a ejecutar las pruebas después.

**Resultado:** las pruebas pasaron sin errores. Quedó pendiente verificar el estado final tras actualizar la documentación.

#### Interacción 007 — Segunda ejecución de las pruebas

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** revisar los resultados de una nueva compilación y ejecución de las pruebas.

```bash
make clean
make
make test
```

**Resultados reportados:**

```text
OK (61 verificaciones)
OK (6608 verificaciones)
```

**Asistencia proporcionada:** se interpretó como una nueva validación satisfactoria. Se distinguió entre la correctitud funcional observada y otras cuestiones que requieren análisis aparte, como el rendimiento del umbral y la demostración completa de algunos detalles de la recurrencia.

**Resultado:** se definieron tres comprobaciones finales:
1. Verificar la consistencia del contrato de `rellenarPotencia2`.
2. Revisar la justificación de la recurrencia.
3. Confirmar el estado final del repositorio y de las pruebas.

#### Interacción 008 — Verificación final de la implementación, la teoría y Git

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** presentar la evidencia de las tres comprobaciones finales.

**Verificaciones reportadas por el estudiante:**

- **Contrato de `rellenarPotencia2`:** el comentario de `src/aritmetica.h` indica que el relleno se hace una sola vez, al inicio. Coincide con la implementación: la función se invoca desde `karatsuba()` y las llamadas recursivas no la invocan.
- **Recurrencia:** el informe justifica *T(n) = 3T(n/2) + cn* con las operaciones lineales de cada llamada, el Teorema Maestro y el árbol de recurrencia. También considera los operandos intermedios de n/2 + 1 dígitos y el efecto del umbral sobre las constantes.
- **Repositorio:** la rama local `main` coincidía con `origin/main` en el commit `fac1805`, sin cambios pendientes. Las pruebas se ejecutaron también desde un clon limpio, con resultado `OK (61 verificaciones)` y `OK (6608 verificaciones)`.

**Asistencia proporcionada:** se evaluó la evidencia y se concluyó que la implementación y la validación podían darse por cerradas. Se dejaron explícitas dos limitaciones:
- el umbral 32 requiere validación con el benchmark formal del Rol C, porque las mediciones en un Mac M4 no demuestran que sea óptimo en todos los entornos;
- la sección teórica cita el argumento de CLRS para pisos y techos, pero no desarrolla todos sus pasos.

**Resultado:** se consideró completada la parte de implementación y validación del Rol B, sin modificar de nuevo el algoritmo.

</details>

<details>
<summary><b>3.2 Interacciones con Claude Code (C01 a C09)</b></summary>

#### Interacción C01 — Comprensión del proyecto y elección del rol

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** explicar el contexto del proyecto y los roles, ayudar a elegir un rol y empezar a desarrollar.

**Asistencia proporcionada:** se resumieron el enunciado y la guía del grupo, se explicó la identidad de Karatsuba y se revisó el estado del repositorio. Se recomendó el Rol B porque ya no estaba bloqueado y cubre la parte teórica, que pesa 40 %.

**Resultado:** el estudiante eligió el Rol B.

#### Interacción C02 — Implementación de los algoritmos

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** implementar las funciones del Rol B sobre la base aritmética del Rol A.

**Asistencia proporcionada:** se implementaron `multiplicacionClasica` y `karatsuba` en `src/multiplicacion.h` y `src/multiplicacion.cpp`. Se detectó que rellenar a potencia de 2 en cada llamada recursiva haría que *P₃* tuviera el tamaño del problema padre y se perdiera Θ(n^log₂3), y se propuso rellenar solo al inicio.

**Resultado:** el estudiante revisó el argumento y la implementación se incorporó.

#### Interacción C03 — Pruebas de correctitud

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** validar Karatsuba contra la clásica con los casos mínimos del enunciado.

**Asistencia proporcionada:** se escribió `tests/test_correctitud.cpp` con casos de un dígito, ceros a la izquierda, ceros intercalados, longitudes impares, productos grandes, 0 y 1, y 3 000 casos aleatorios, con oráculos independientes para la clásica.

**Resultado:** las pruebas pasaron al ejecutarlas en el computador del estudiante.

#### Interacción C04 — Medición del umbral del caso base

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** medir el umbral del caso base y proponer uno justificado antes de hacer el commit.

**Asistencia proporcionada:** se midió Karatsuba con umbrales de 1 a 512 y tamaños de 16 a 4096 dígitos, con `steady_clock`. Con caso base de 1 dígito no había punto de cruce en el rango medido.

**Resultado:** el estudiante eligió un umbral de 32 dígitos, justificado con los datos de `resultados/umbral.tsv`. Se agregó el umbral como parámetro opcional de `karatsuba`.

#### Interacción C05 — Borrador de la sección teórica

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** redactar el borrador de la sección B del informe.

**Asistencia proporcionada:** se redactó `informe/seccion_B_recurrencia.md` con la recurrencia, el Teorema Maestro, el árbol de recurrencia, por qué log₂3 y el análisis del umbral. Después se explicó todo el proyecto en lenguaje simple para preparar la defensa.

**Resultado:** el estudiante revisó el borrador y se incorporó al repositorio.

#### Interacción C06 — Control de versiones

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** hacer commits a su nombre, subir la rama y abrir el pull request.

**Asistencia proporcionada:** se hicieron los commits, se subió la rama `rol-b-algoritmos` y se abrió el PR #1. Los primeros commits incluyeron una línea que atribuía coautoría a Claude, en contra de lo pedido. Por instrucción del estudiante, se reescribió el historial para quitarla.

**Resultado:** los commits del Rol B quedaron solo a nombre del estudiante.

#### Interacción C07 — Comentarios del código y contrato de `rellenarPotencia2`

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** simplificar los comentarios del código propio y corregir el contrato de `rellenarPotencia2` señalado en la revisión con ChatGPT.

**Asistencia proporcionada:** se acortaron los comentarios de `multiplicacion.h`, `multiplicacion.cpp` y `test_correctitud.cpp`, y se corrigió el comentario de `src/aritmetica.h`. Se aclaró que el problema de rellenar en cada llamada es de eficiencia, no de terminación.

**Resultado:** las pruebas siguieron pasando después de `make clean`, `make` y `make test`.

#### Interacción C08 — Verificación final

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** completar las tres comprobaciones finales definidas en la interacción 007.

**Asistencia proporcionada:** se verificó que el contrato coincidiera con el código, se revisó la recurrencia de la sección B y se ejecutaron las pruebas desde un clon limpio de `origin/main`.

**Resultado:** las tres comprobaciones pasaron sin cambios adicionales. Esta es la evidencia reportada en la interacción 008.

#### Interacción C09 — Organización de la wiki

**Fecha:** 27 de octubre de 2026.

**Solicitud del estudiante:** reorganizar la wiki según lo que exige el enunciado, con espacios para las partes pendientes de cada integrante.

**Asistencia proporcionada:** se reorganizó la wiki en Informe Técnico, Implementación y Validación, Contribuciones, Uso de IA y Preparación de la defensa.

**Resultado:** la wiki quedó publicada, con las partes pendientes marcadas para cada integrante.

</details>

### 4. Resumen de la asistencia recibida

| Área | Herramienta | Asistencia recibida |
|---|---|---|
| Organización del trabajo | ChatGPT, Claude Code | Responsabilidades, dependencias y tareas del Rol B; elección del rol |
| Implementación | Claude Code | `multiplicacionClasica`, `karatsuba` y el parámetro de umbral |
| Validación | Claude Code, ChatGPT | Escritura de las pruebas de correctitud; interpretación de los resultados |
| Revisión de código | ChatGPT | Detección de la inconsistencia en el contrato de `rellenarPotencia2` |
| Experimentación | Claude Code | Medición del umbral del caso base |
| Análisis teórico | Claude Code, ChatGPT | Borrador de la recurrencia, el Teorema Maestro y el árbol; revisión de sus limitaciones |
| Documentación | Claude Code | Comentarios del código, sección B del informe y wiki |

La IA no sustituyó las pruebas automatizadas ni las verificaciones del repositorio: todos los resultados provienen de ejecutar el código.

### 5. Resultados de validación

| Verificación | Resultado |
|---|---|
| Pruebas de operaciones aritméticas | 61 verificaciones aprobadas |
| Pruebas de multiplicación | 6 608 verificaciones aprobadas |
| Total de verificaciones | 6 669 |
| Repetición de las pruebas (`make clean`, `make`, `make test`) | Satisfactoria |
| Ejecución desde un clon limpio | Satisfactoria |
| Estado de Git | `main` sincronizada con `origin/main`, commit `fac1805` |
| Consistencia del contrato de relleno | Confirmada |
| Análisis de complejidad | Justificado, con una limitación documental pendiente |
| Validación formal del umbral 32 | Pendiente del benchmark del Rol C |

### 6. Limitaciones identificadas

1. **Rendimiento empírico:** el umbral 32 debe evaluarse con el benchmark formal del Rol C. Las mediciones en un equipo concreto no garantizan que sea el óptimo en otros entornos.
2. **Demostración teórica:** el argumento de CLRS sobre pisos y techos no está desarrollado paso a paso.
3. **Alcance de las pruebas:** las 6 669 verificaciones respaldan los casos cubiertos, pero no son una demostración formal de correctitud para todas las entradas posibles.

### 7. Declaración final de uso de IA

La inteligencia artificial se utilizó como herramienta de apoyo para organizar el trabajo, implementar y revisar los algoritmos, escribir e interpretar las pruebas, medir el umbral del caso base, revisar la justificación teórica de la complejidad de Karatsuba y documentar el proyecto.

Claude Code generó el código, las pruebas y los borradores del Rol B bajo la dirección del estudiante, que revisó y aprobó cada cambio antes de incorporarlo. ChatGPT actuó como revisor independiente: identificó la inconsistencia entre el contrato documentado de `rellenarPotencia2` y el comportamiento del código, y delimitó las cuestiones que debían quedar pendientes.

El uso de IA no sustituye la responsabilidad del estudiante sobre el código, las pruebas, la comprensión del análisis algorítmico ni la veracidad de los resultados del informe. El estudiante puede explicar cada línea del código y cada paso del análisis.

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
