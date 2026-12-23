# Sistemas Digitales

**Fecha:** No indicada (investigación autónoma)  
**Tema:** FreeRTOS en microcontroladores — Planificación avanzada y prioridades de tareas.

---

## 1. FreeRTOS

FreeRTOS es un núcleo de tiempo real diseñado para organizar tareas en sistemas embebidos. Espressif lo integra en ESP-IDF, por lo que el planificador ya está activo al ingresar a app_main. En Arduino para ESP32 también se ejecuta sobre FreeRTOS.

```mermaid
flowchart TD
    A["Aplicación"] --> B["Tareas y servicios"]
    B --> C["FreeRTOS"]
    C --> D["Planificador"]
    C --> E["Colas y sincronización"]
    C --> F["Gestión de tiempo"]
    D --> G["CPU y memoria de la ESP32"]
    E --> G
    F --> G
```

## 2. Creación de tareas

La función xTaskCreate permite registrar una función como tarea y asignarle los recursos necesarios.

```cpp
xTaskCreate(funcion, "Sensor", 4096, NULL, 2, NULL);
```

| Parámetro | Función |
|---|---|
| funcion | Código que ejecutará la tarea. |
| "Sensor" | Nombre para identificarla. |
| 4096 | Tamaño de pila en bytes en ESP-IDF FreeRTOS. |
| NULL (cuarto) | Parámetro recibido por la función. |
| 2 | Prioridad inicial. |
| NULL (sexto) | Referencia opcional al identificador de la tarea. |

En FreeRTOS convencional, el tamaño de pila se expresa en unidades StackType_t; en el port de ESP-IDF se expresa en bytes. Debe comprobarse el resultado de creación (pdPASS indica éxito).

## 3. Planificación por prioridades

Las prioridades de FreeRTOS van de 0 a configMAX_PRIORITIES - 1. Un número mayor representa mayor prioridad. La tarea Idle tiene prioridad 0.

En una configuración apropiativa, el planificador elige la tarea lista con mayor prioridad que pueda ejecutarse en el núcleo correspondiente.

```mermaid
flowchart TD
    A["Tareas listas"] --> B{"¿Hay tarea urgente lista?"}
    B -->|Sí| C["Ejecutar mayor prioridad elegible"]
    B -->|No| D["Ejecutar otra tarea lista o Idle"]
    C --> E["Tarea se bloquea, cede o es desalojada"]
    D --> E
    E --> A
```

### 3.1. Preemption (desalojo)

Si una tarea de baja prioridad está ejecutándose y se desbloquea una de mayor prioridad compatible con ese núcleo, el planificador puede interrumpir la primera para atender la segunda.

```text
Tiempo           0      2      4      6 ms
CPU              | Baja | Alta | Baja |
Evento                  ↑
                   Alta queda lista
```

### 3.2. Reparto temporal (Time slicing)

Cuando hay tareas listas de igual prioridad y el reparto temporal está habilitado, el núcleo alterna su ejecución. En la versión SMP de ESP-IDF el Round Robin es de mejor esfuerzo debido a las restricciones de afinidad y a las tareas que se están ejecutando en otro núcleo.

### 3.3. Selección de prioridades

| Tarea de ejemplo | Prioridad | Razón |
|---|---:|---|
| Lectura de sensor periódico | 3 | Tiene un intervalo de adquisición corto. |
| Procesamiento de datos | 2 | Depende de las muestras disponibles. |
| Actualización de LCD | 1 | Tolera retrasos mayores. |

Estos valores son ilustrativos. La prioridad real depende del plazo, criticidad, tiempos de ejecución y tareas internas del sistema. Una prioridad alta no hace que una tarea termine instantáneamente.

## 4. Temporización: ticks y retardos

El tick es una referencia periódica de tiempo para el núcleo. Su frecuencia depende de la configuración configTICK_RATE_HZ.

$$
T_{tick}=\frac{1000}{f_{tick}}\quad\text{ms}
$$

Si el tick está configurado a 1000 Hz, un tick equivale a 1 ms; si está a 100 Hz, equivale a 10 ms.

| Función | Uso |
|---|---|
| pdMS_TO_TICKS(ms) | Convierte milisegundos a ticks según la configuración. |
| vTaskDelay(ticks) | Bloquea durante un intervalo relativo a su llamada. |
| xTaskDelayUntil(&anterior, periodo) | Programa activaciones periódicas con referencia al instante anterior previsto. |
| xTaskGetTickCount() | Consulta el contador de ticks. |

En versiones anteriores también se encuentra la API vTaskDelayUntil. La segunda modalidad reduce la acumulación de retrasos respecto al período deseado, pero no garantiza cumplimiento de plazos si la tarea tarda demasiado o sufre interferencias.

```text
Ejemplo: período 10 ms, trabajo 2 ms, sin interferencias.

Delay relativo:
Inicio          0           12          24 ms
                | trabajo | espera 10 |

DelayUntil:
Inicio          0         10        20 ms
                | trabajo | espera 8 |
```

## 5. ESP32 y planificación multinúcleo

En la ESP32 clásica configurada con dos núcleos, las tareas pueden ejecutarse con afinidad a un núcleo o sin afinidad fija.

```mermaid
flowchart TD
    A["Tareas listas"] --> B["Planificador SMP"]
    B --> C["Núcleo 0"]
    B --> D["Núcleo 1"]
    C --> E["Memoria y periféricos compartidos"]
    D --> E
```

La función xTaskCreatePinnedToCore permite indicar explícitamente la afinidad de la tarea. Los valores 0 y 1 identifican los núcleos disponibles en una configuración de doble núcleo; tskNO_AFFINITY permite que la tarea sea elegible en cualquiera de ellos. No significa que una misma instancia corra simultáneamente en ambos.

En placas de un solo núcleo no se debe fijar una tarea a un núcleo inexistente. La afinidad debe emplearse cuando existe una razón de diseño, no únicamente para intentar acelerar el programa.

## 6. Prioridades y recursos compartidos

### 6.1. Inversión de prioridad

Una tarea de prioridad alta necesita un mutex que ya está ocupado por otra de prioridad baja. Si una tarea de prioridad media interrumpe a la de baja, puede prolongar la espera de la tarea alta.

```mermaid
flowchart TD
    A["Baja adquiere mutex"] --> B["Alta solicita mutex y se bloquea"]
    B --> C["Mutex aplica herencia de prioridad"]
    C --> D["Baja ejecuta con prioridad heredada"]
    D --> E["Baja libera mutex"]
    E --> F["Alta obtiene recurso y continúa"]
```

La herencia de prioridad ayuda a reducir esta inversión, pero no elimina todos los problemas de bloqueo. Conviene minimizar la duración de las secciones críticas y evitar esperas innecesarias mientras se posee un mutex.

### 6.2. Interrupciones (ISR)

Una ISR atiende un evento de hardware. Debe ser breve y entregar el procesamiento de mayor duración a una tarea.

```mermaid
flowchart LR
    A["Evento de hardware"] --> B["ISR breve"]
    B --> C["Notificación o cola FromISR"]
    C --> D["Tarea desbloqueada"]
    D --> E["Procesar evento"]
```

En una ISR deben utilizarse las funciones compatibles con interrupciones, como xQueueSendFromISR o vTaskNotifyGiveFromISR. No se utiliza un mutex normal ni una API que pueda bloquear. Cuando se despierta una tarea de mayor prioridad, el port dispone de mecanismos para solicitar un cambio de contexto al salir de la ISR.

## 7. Ejemplo básico: tareas periódicas en ESP32

El siguiente programa para ESP-IDF muestra dos tareas con prioridades y períodos diferentes. No requiere un sensor físico: imprime mensajes para observar el comportamiento.

```cpp
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

static void tareaSensor(void *param) {
    TickType_t anterior = xTaskGetTickCount();
    for (;;) {
        printf("Adquisicion de muestra\n");
        xTaskDelayUntil(&anterior, pdMS_TO_TICKS(100));
    }
}

static void tareaPantalla(void *param) {
    for (;;) {
        printf("Actualizacion de pantalla\n");
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

void app_main(void) {
    BaseType_t r1 = xTaskCreate(tareaSensor, "Sensor", 4096,
                              NULL, 3, NULL);
    BaseType_t r2 = xTaskCreate(tareaPantalla, "LCD", 4096,
                              NULL, 1, NULL);
    if (r1 != pdPASS || r2 != pdPASS) {
        printf("Error al crear una tarea\n");
    }
}
```

### 7.1. Interpretación del código

1. Se crean dos tareas independientes.
2. Sensor tiene prioridad 3 y solicita un período de 100 ms.
3. Pantalla tiene prioridad 1 y solicita una espera relativa de 500 ms.
4. Las tareas se bloquean durante sus esperas, dejando CPU disponible.
5. Cuando Sensor vuelve a estar lista, puede tener preferencia sobre Pantalla en un núcleo compatible.

Los mensajes y tiempos son ejemplos teóricos y el fragmento no fue ejecutado en hardware. Las llamadas a printf introducen latencia y no son una medición precisa del planificador.

## 8. Buenas prácticas

- Establecer prioridades según plazos y criticidad, no por asignar la máxima prioridad a todo.
- Bloquear tareas que esperan eventos en lugar de mantener ciclos de espera activa.
- Proteger los recursos compartidos con mecanismos adecuados.
- Comprobar los resultados de creación de tareas y asignación de memoria.
- Dimensionar la pila y revisar su margen mediante uxTaskGetStackHighWaterMark según la unidad de la versión utilizada.
- Evitar operaciones largas en interrupciones y secciones críticas.
- Medir latencia, jitter y cumplimiento de plazos durante las pruebas.

## 9. Glosario

| Término | Significado |
|---|---|
| FreeRTOS | Núcleo de sistema operativo de tiempo real. |
| Idle | Tarea de fondo cuando no existe trabajo elegible de mayor prioridad. |
| Time slicing | Reparto temporal de CPU. |
| SMP | Multiprocesamiento simétrico. |
| Afinidad | Restricción sobre los núcleos donde puede ejecutarse una tarea. |
| ISR | Rutina de servicio de interrupción. |
| Priority inheritance | Herencia temporal de prioridad mediante mutex. |
| Watchdog | Mecanismo que detecta falta de progreso según su configuración. |

## 10. Formulario

| Concepto | Fórmula |
|---|---|
| Duración de un tick en ms | $T_{tick}=1000/f_{tick}$ |
| Utilización de una tarea periódica | $U_i=C_i/T_i$ |
| Frecuencia de activación en Hz, período en segundos | $f=1/T$ |
| Cumplimiento del plazo | $R\leq D$ |

## 11. Resumen general

FreeRTOS permite administrar tareas en microcontroladores mediante prioridades, estados de ejecución y temporización. La ESP32 puede aprovechar varios núcleos según su configuración, pero los recursos compartidos requieren coordinación. Una planificación correcta combina prioridades razonables, bloqueos, periodicidad, manejo breve de interrupciones y verificación experimental de los tiempos.

## 12. Referencias de consulta

- [Espressif — FreeRTOS (IDF), planificación SMP y API](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32/api-reference/system/freertos_idf.html).
- [Espressif — FreeRTOS Overview](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos.html).
- [FreeRTOS — Task priorities](https://ecos.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/03-Task-priorities).
- [FreeRTOS — Reference Manual](https://en.freertos.org/media/2025/FreeRTOS_Reference_Manual_V8.2.1.pdf).
