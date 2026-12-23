# Sistemas Digitales

**Fecha:** No indicada (investigación autónoma)  
**Tema:** APE 8 — Sistemas operativos de tiempo real (RTOS) y planificación de tareas.

---

## 1. Sistemas operativos de tiempo real (RTOS)

Un RTOS (*Real-Time Operating System*) organiza la ejecución de tareas para que el sistema pueda responder a eventos dentro de tiempos definidos. No significa necesariamente que el sistema sea más rápido, sino que su comportamiento temporal debe ser predecible.

En un microcontrolador, puede coordinar la lectura de sensores, el control de actuadores, las comunicaciones y la visualización de información.

```mermaid
flowchart TD
    A["Aplicación embebida"] --> B["Tareas: sensores, control y pantalla"]
    B --> C["RTOS: planificador y sincronización"]
    C --> D["Microcontrolador ESP32"]
    D --> E["GPIO, ADC y buses de comunicación"]
```

### 1.1. Ejecución sin RTOS y con RTOS

| Sin RTOS (bare-metal) | Con RTOS |
|---|---|
| Un ciclo principal coordina las actividades. | Cada actividad se puede organizar como una tarea. |
| Las interrupciones atienden eventos externos. | Las interrupciones y tareas colaboran mediante mecanismos del núcleo. |
| El programador administra directamente los tiempos. | El planificador selecciona las tareas que pueden ejecutarse. |
| Adecuado para aplicaciones sencillas. | Útil cuando existen varias actividades con requisitos temporales distintos. |

Un programa bare-metal también puede cumplir requisitos de tiempo real. El uso de un RTOS facilita la organización, pero no garantiza por sí solo el cumplimiento de los plazos.

## 2. Tipos de sistemas de tiempo real

| Tipo | Característica | Ejemplo conceptual |
|---|---|---|
| Hard real-time | Incumplir un plazo es inaceptable para la función especificada. | Control de protección industrial. |
| Firm real-time | Un resultado que llega tarde pierde su utilidad; algunos incumplimientos pueden tolerarse. | Una muestra descartada en un sistema de adquisición. |
| Soft real-time | El retraso disminuye la calidad del servicio, pero el resultado puede seguir siendo útil. | Actualización de una pantalla informativa. |

## 3. Tareas y parámetros temporales

Una tarea es una actividad ejecutable administrada por el RTOS. Puede activarse periódicamente o como respuesta a un evento.

| Parámetro | Símbolo | Significado |
|---|---|---|
| Tiempo de liberación | $r$ | Instante en que el trabajo está disponible. |
| Tiempo de ejecución | $C$ | Tiempo de CPU requerido; para análisis se usa un límite de peor caso (WCET). |
| Período | $T$ | Intervalo entre activaciones periódicas. |
| Plazo relativo | $D$ | Tiempo máximo permitido desde la liberación. |
| Plazo absoluto | $d$ | Instante límite: $r+D$. |
| Tiempo de respuesta | $R$ | Tiempo desde la liberación hasta la finalización. |
| Jitter | — | Variación temporal respecto al instante esperado. |

Para cumplir el plazo de una tarea se requiere $R\leq D$.

### 3.1. Estados de una tarea

```mermaid
stateDiagram-v2
    [*] --> Lista: Creación
    Lista --> Ejecucion: Selección
    Ejecucion --> Lista: Desalojo o cesión
    Ejecucion --> Bloqueada: Espera evento o tiempo
    Bloqueada --> Lista: Evento o fin de espera
    Lista --> Suspendida: Suspender
    Ejecucion --> Suspendida: Suspender
    Bloqueada --> Suspendida: Suspender
    Suspendida --> Lista: Reanudar
    Ejecucion --> [*]: Eliminación
```

- **Lista (Ready):** puede ejecutarse, pero espera CPU.
- **En ejecución (Running):** utiliza un núcleo del procesador.
- **Bloqueada (Blocked):** espera un evento, dato o tiempo.
- **Suspendida (Suspended):** requiere una reanudación explícita.

## 4. Planificación de tareas (Scheduling)

El planificador decide qué tarea lista debe utilizar el procesador. Para ello puede considerar prioridades, plazos y disponibilidad de CPU.

```mermaid
flowchart TD
    A["Tareas listas"] --> B["Planificador"]
    B --> C{"Seleccionar según política"}
    C --> D["Ejecutar tarea"]
    D --> E{"¿Evento, bloqueo o desalojo?"}
    E -->|Sí| B
    E -->|No| D
```

### 4.1. Planificación cooperativa y apropiativa

| Cooperativa | Apropiativa (preemptive) |
|---|---|
| Una tarea cede voluntariamente la CPU o se bloquea. | El planificador puede interrumpir una tarea para ejecutar otra. |
| Una tarea mal diseñada puede retrasar las demás. | Permite reaccionar ante una tarea de mayor prioridad que pasa a estar lista. |

El cambio de contexto guarda el estado de una tarea (registros y posición de ejecución) y recupera el de la siguiente. Tiene un costo temporal y de memoria.

### 4.2. Algoritmos de planificación

| Algoritmo | Criterio | Observación |
|---|---|---|
| FCFS | Orden de llegada. | Sencillo, pero puede demorar tareas urgentes. |
| Round Robin | Turnos de duración determinada. | Reparte CPU entre tareas del mismo nivel cuando se configura así. |
| Prioridad fija | Selecciona la tarea lista de mayor prioridad. | Las tareas inferiores pueden quedar sin CPU si las superiores nunca se bloquean. |
| Rate Monotonic (RM) | Menor período, mayor prioridad fija. | Estudiado para tareas periódicas. |
| Earliest Deadline First (EDF) | Plazo absoluto más cercano. | Utiliza prioridades dinámicas según el plazo. |

FreeRTOS utiliza habitualmente prioridad fija con desalojo y reparto temporal entre tareas de igual prioridad. RM puede implementarse asignando prioridades según el período; EDF no es su política predeterminada.

## 5. Ejemplo de planificación en un solo núcleo

Consideremos dos tareas periódicas independientes, liberadas inicialmente en 0 ms, sin bloqueos ni costos de cambio de contexto.

| Tarea | C | T | D | Prioridad RM |
|---|---:|---:|---:|---|
| A: leer sensor | 1 ms | 4 ms | 4 ms | Alta |
| B: procesar datos | 2 ms | 6 ms | 6 ms | Baja |

```text
Tiempo (ms)  0  1  2  3  4  5  6  7  8  9 10 11 12
CPU          |A |B |B |--|A |--|B |B |A |--|--|--|
```

A se ejecuta en los instantes 0, 4 y 8; B en los intervalos 1–3 y 6–8. Los guiones representan CPU libre. Todas las activaciones mostradas cumplen sus plazos.

### 5.1. Utilización del procesador

$$
U=\sum_{i=1}^{n}\frac{C_i}{T_i}
$$

$$
U=\frac{1}{4}+\frac{2}{6}=0.5833=58.33\%
$$

La utilización representa la fracción de tiempo de CPU solicitada. Para este modelo ideal con plazos iguales a los períodos, el límite suficiente de RM es:

$$
U\leq n(2^{1/n}-1)
$$

Con dos tareas, el límite es aproximadamente 82,84 %. Como 58,33 % es menor, el conjunto cumple la prueba suficiente de RM bajo las hipótesis indicadas. Superar ese límite no demuestra necesariamente que el conjunto sea inviable. Para EDF en ese modelo ideal, la condición es $U\leq 1$.

## 6. Aplicación en ESP32

Ejemplo de organización de actividades en un sistema que mide temperatura y la presenta en una LCD.

| Tarea | Activación ilustrativa | Prioridad propuesta |
|---|---|---|
| Adquisición ADC | Cada 20 ms | Alta |
| Procesamiento | Al recibir una muestra | Media |
| Actualización LCD | Cada 500 ms | Baja |

```mermaid
flowchart LR
    A["Sensor"] --> B["Tarea adquisición"]
    B --> C["Cola de muestras"]
    C --> D["Tarea procesamiento"]
    D --> E["Tarea LCD"]
```

Los tiempos son ejemplos de diseño, no mediciones. Deben ajustarse según los requisitos y verificarse mediante pruebas.

## 7. Glosario

| Término | Significado |
|---|---|
| RTOS | Sistema operativo de tiempo real. |
| Kernel | Núcleo que administra las tareas y recursos. |
| Scheduler | Planificador de tareas. |
| Deadline | Plazo límite. |
| WCET | Tiempo de ejecución en el peor caso. |
| Preemption | Desalojo de una tarea. |
| Tick | Evento periódico de temporización del núcleo. |
| RM / EDF | Rate Monotonic / Earliest Deadline First. |

## 8. Formulario

| Concepto | Fórmula |
|---|---|
| Plazo absoluto | $d=r+D$ |
| Tiempo de respuesta | $R=t_{fin}-r$ |
| Cumplimiento del plazo | $R\leq D$ |
| Utilización de CPU | $U=\sum C_i/T_i$ |
| Límite suficiente RM (modelo ideal) | $n(2^{1/n}-1)$ |

## 9. Resumen general

Un RTOS permite dividir una aplicación embebida en tareas y administrar su ejecución de acuerdo con prioridades y requisitos temporales. Para evaluar el tiempo real se deben conocer los períodos, tiempos de ejecución y plazos, además de considerar interrupciones y recursos compartidos.

## 10. Referencias de consulta

- [Espressif — FreeRTOS Overview](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos.html).
- [FreeRTOS — Task priorities](https://ecos.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/03-Task-priorities).
- [Princeton University — CPU Scheduling](https://www.cs.princeton.edu/courses/archive/fall17/cos318/lectures/8.CPUScheduling.pdf).
