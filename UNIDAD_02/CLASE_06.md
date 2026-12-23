# Sistemas Digitales

**Fecha:** Semana 9 (investigación autónoma; fecha exacta no indicada)  
**Tema:** APE 9 — Procesos y threads en sistemas embebidos.

---

## 1. Programa, proceso e hilo

Un **programa** contiene las instrucciones que se van a ejecutar. Un **proceso** es una instancia de un programa en ejecución con recursos y un contexto de memoria. Un **hilo** (*thread*) es un flujo de ejecución dentro de un proceso.

En un microcontrolador con FreeRTOS se utiliza habitualmente el término **tarea** para identificar un flujo de ejecución independiente administrado por el planificador. Las tareas de una aplicación suelen compartir el espacio de memoria, por lo que no equivalen a procesos aislados de un sistema operativo como Linux.

```mermaid
flowchart TD
    P["Programa"] --> R["Proceso"]
    R --> H1["Hilo 1"]
    R --> H2["Hilo 2"]
    R --> H3["Hilo 3"]
    H1 --> M["Recursos compartidos del proceso"]
    H2 --> M
    H3 --> M
```

## 2. Diferencias entre procesos e hilos

| Característica | Proceso | Hilo |
|---|---|---|
| Memoria | Normalmente dispone de un espacio de direcciones propio en sistemas con aislamiento. | Comparte código, datos y recursos del proceso. |
| Contexto | Estado de ejecución y recursos asociados. | Registros, pila y contador de programa propios. |
| Comunicación | IPC: mensajes, tuberías o memoria compartida. | Variables compartidas, colas y mecanismos de sincronización. |
| Costo de creación | Habitualmente mayor. | Habitualmente menor. |
| Aislamiento | Mayor si el sistema lo proporciona. | Un hilo defectuoso puede afectar al resto del proceso. |

### 2.1. Organización de memoria

```mermaid
flowchart TD
    subgraph P["Aplicación con varias tareas"]
        M["Código y datos globales compartidos"]
        H["Heap compartido"]
        subgraph T1["Tarea A"]
            S1["Pila propia"]
            C1["Contexto propio"]
        end
        subgraph T2["Tarea B"]
            S2["Pila propia"]
            C2["Contexto propio"]
        end
        T1 --- M
        T2 --- M
        T1 --- H
        T2 --- H
    end
```

- **Stack (pila):** almacena variables locales, llamadas a funciones y parte del contexto.
- **Heap:** memoria empleada en asignaciones dinámicas.
- **TCB (Task Control Block):** estructura interna del RTOS que conserva información de una tarea, como su estado, prioridad y referencia a la pila.
- **Contador de programa:** registra la posición de ejecución de las instrucciones.

## 3. Concurrencia y paralelismo

La concurrencia permite organizar varias actividades que progresan durante un mismo intervalo. El paralelismo implica que dos o más actividades se ejecutan en el mismo instante utilizando distintos recursos de procesamiento.

```text
Un núcleo — concurrencia:
Tiempo  ---> | A | B | A | C | B |

Dos núcleos — paralelismo posible:
Núcleo 0     | A | A | B | B | A |
Núcleo 1     | C | C | C | C | B |
```

En el segundo esquema, dos tareas distintas pueden progresar al mismo tiempo, una en cada núcleo.

La ESP32 clásica puede utilizar dos núcleos cuando se configura para ello. Según la variante del microcontrolador y la configuración, puede existir un solo núcleo. Tener varios núcleos no elimina la necesidad de sincronizar el acceso a memoria compartida.

## 4. Ciclo de vida de una tarea

```mermaid
flowchart LR
    A["Crear tarea"] --> B["Lista"]
    B --> C["Ejecutar"]
    C -->|Espera| D["Bloqueada"]
    D -->|Evento| B
    C -->|Fin de turno o desalojo| B
    C -->|Eliminar| E["Finalizada"]
```

El planificador recupera el contexto de una tarea cuando vuelve a ejecutarse. Por eso puede continuar desde el punto en que quedó, en lugar de empezar siempre desde el principio.

## 5. Comunicación y sincronización

Cuando varias tareas utilizan datos o periféricos compartidos, deben coordinar sus operaciones.

| Mecanismo | Función | Caso de uso |
|---|---|---|
| Cola (Queue) | Transfiere elementos entre tareas de manera ordenada. | Enviar una medición ADC. |
| Mutex | Protege un recurso para que una tarea lo utilice por vez. | Compartir un bus I2C. |
| Semáforo binario | Señala que ocurrió un evento. | Avisar que un periférico terminó. |
| Semáforo contador | Registra eventos pendientes o recursos disponibles. | Administrar varias unidades de un recurso. |
| Notificación de tarea | Señal directa a una tarea concreta. | Despertar una tarea ante un evento. |
| Grupo de eventos | Utiliza bits para representar condiciones. | Esperar que varios subsistemas estén preparados. |

### 5.1. Productor y consumidor

Una tarea productora obtiene una medición y la coloca en una cola; la consumidora la recoge y la procesa. Si aún no hay datos, la consumidora puede bloquearse y permitir que la CPU atienda otras actividades.

```mermaid
sequenceDiagram
    participant P as Tarea sensor
    participant Q as Cola
    participant C as Tarea procesamiento
    C->>Q: Solicitar muestra
    Note over C: Espera bloqueada si la cola está vacía
    P->>Q: Enviar medición
    Q-->>C: Entregar muestra
    C->>C: Procesar medición
```

### 5.2. Condición de carrera (Race condition)

Ocurre cuando el resultado depende del orden en que acceden varias tareas a un recurso compartido.

Ejemplo: dos tareas intentan incrementar un contador inicialmente igual a 5.

| Paso | Tarea A | Tarea B | Contador |
|---|---|---|---:|
| 1 | Lee 5 | — | 5 |
| 2 | — | Lee 5 | 5 |
| 3 | Escribe 6 | — | 6 |
| 4 | — | Escribe 6 | 6 |

El resultado esperado era 7, pero se perdió una actualización. Una opción consiste en proteger la operación completa con un mutex.

```mermaid
flowchart TD
    A["Solicitar mutex"] --> B{"¿Adquirido?"}
    B -->|Sí| C["Leer, modificar y escribir contador"]
    C --> D["Liberar mutex"]
    B -->|No| E["Manejar espera o timeout"]
```

Una variable marcada como volatile no es por sí sola un mecanismo de exclusión mutua.

## 6. Problemas de concurrencia

| Problema | Explicación | Prevención |
|---|---|---|
| Deadlock | Dos tareas esperan mutuamente recursos que ninguna libera. | Adquirir recursos en un orden común y usar esperas limitadas. |
| Starvation | Una tarea queda sin oportunidades suficientes de ejecución o acceso a recursos. | Revisar prioridades y tiempos de bloqueo. |
| Inversión de prioridad | Una tarea urgente espera un recurso retenido por otra de prioridad inferior. | Mutex con herencia de prioridad y secciones protegidas cortas. |
| Desbordamiento de pila | Una tarea consume más memoria de pila de la asignada. | Dimensionar y supervisar el uso de stack. |

```mermaid
flowchart LR
    A["Tarea A posee recurso 1"] -->|Espera| R2["Recurso 2"]
    R2 -->|Retenido por| B["Tarea B"]
    B -->|Espera| R1["Recurso 1"]
    R1 -->|Retenido por| A
```

## 7. Ejemplo en FreeRTOS: cola de mediciones

Fragmento conceptual para ESP32 con ESP-IDF. La lectura ADC se representa mediante una función ilustrativa; debe sustituirse por la implementación correspondiente.

```cpp
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/queue.h"

QueueHandle_t cola;

void productor(void *param) {
    for (;;) {
        int muestra = 1234; // Valor ilustrativo: sustituir por lectura ADC.
        xQueueSend(cola, &muestra, pdMS_TO_TICKS(100));
        vTaskDelay(pdMS_TO_TICKS(200));
    }
}

void consumidor(void *param) {
    int dato;
    for (;;) {
        if (xQueueReceive(cola, &dato, portMAX_DELAY) == pdPASS) {
            // Procesar dato recibido.
        }
    }
}
```

Antes de crear las tareas se debe inicializar la cola con xQueueCreate y comprobar que la creación tuvo éxito. En una implementación real también se debe manejar el caso en que la cola esté llena.

## 8. Glosario

| Término | Significado |
|---|---|
| Proceso | Programa en ejecución con recursos asociados. |
| Thread | Hilo o flujo de ejecución. |
| Task | Tarea administrada por un RTOS. |
| TCB | Bloque de control de tarea. |
| Stack / Heap | Pila de ejecución / memoria de asignación dinámica. |
| IPC | Comunicación entre procesos. |
| Mutex | Exclusión mutua de un recurso. |
| Race condition | Resultado dependiente del orden de acceso concurrente. |

## 9. Resumen general

Los procesos e hilos permiten organizar el trabajo de un sistema. En FreeRTOS, las tareas funcionan como flujos de ejecución con contexto propio y memoria compartida. Las colas y mecanismos de sincronización facilitan la comunicación y previenen errores cuando se utilizan recursos comunes.

## 10. Referencias de consulta

- [Espressif — FreeRTOS (IDF), tareas y planificación](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32/api-reference/system/freertos_idf.html).
- [FreeRTOS — Reference Manual](https://en.freertos.org/media/2025/FreeRTOS_Reference_Manual_V8.2.1.pdf).
- [Linux manual — pthreads, características de los hilos POSIX](https://man7.org/linux/man-pages/man7/pthreads.7.html).
