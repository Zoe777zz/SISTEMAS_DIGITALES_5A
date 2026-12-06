# Sistemas Digitales

**Unidad:** 02  
**Clase:** 03  
**Fecha:** pendiente de confirmar  
**Tema:** Fundamentos de comunicación serial: UART, I2C, SPI y concurrencia.

---

## 1. Comunicación serial

La comunicación serial transmite bits uno tras otro por cada línea de datos, a diferencia de la comunicación paralela, que utiliza varias líneas para transmitir varios bits simultáneamente.

### 1.1. Protocolo, trama y elementos de comunicación

Un **protocolo** es el conjunto de reglas que permite que dos dispositivos intercambien información y la interpreten correctamente. Una **trama** es una unidad organizada de transmisión que puede contener información de control y datos útiles; su estructura depende del protocolo.

```mermaid
flowchart LR
    A[Control inicial] --> B[Datos útiles] --> C[Control final]
```

| Elemento | Función |
|---|---|
| Transmisor (TX) | Envía los datos. |
| Receptor (RX) | Recibe los datos. |
| Buffer | Almacena temporalmente los datos que esperan ser enviados o procesados. |
| Protocolo | Define las reglas para interpretar la comunicación. |

### 1.2. Sincronización

| Tipo | Funcionamiento | Ejemplo |
|---|---|---|
| Asíncrona | No comparte una línea de reloj. Los equipos acuerdan la velocidad y sincronizan cada trama. | UART |
| Síncrona | Una señal de reloj marca cuándo se transmiten y capturan los bits. | I2C, SPI |

### 1.3. Sentido de transmisión

| Tipo | Descripción | Ejemplo |
|---|---|---|
| Simplex | Comunicación en un solo sentido. | Sensor que únicamente transmite |
| Half-duplex | Comunicación en ambos sentidos, pero por turnos. | I2C |
| Full-duplex | Comunicación simultánea en ambos sentidos. | UART y SPI con líneas independientes |

```mermaid
flowchart TD
    A[Comunicación serial] --> B[Asíncrona]
    A --> C[Síncrona]
    B --> D[UART]
    C --> E[I2C]
    C --> F[SPI]
```

### 1.4. Baudios y tiempo de bit

Los baudios expresan símbolos por segundo. En UART binaria, cada símbolo representa un bit, por lo que la tasa de baudios coincide numéricamente con los bits por segundo de la línea, incluidos los bits de control.

$$T_{bit}=\frac{1}{R_b}$$

Donde $R_b$ es la tasa de bits y $T_{bit}$ el tiempo de un bit en segundos.

**Ejemplo:** a 9600 baudios, un bit dura aproximadamente 104,17 µs.

### 1.5. Orden de envío

| Término | Significado | Orden habitual |
|---|---|---|
| LSB First | Bit menos significativo primero | UART |
| MSB First | Bit más significativo primero | I2C y SPI habitualmente |

Para el byte `0x96` (`10010110`), el orden MSB es `1 0 0 1 0 1 1 0` y el orden LSB es `0 1 1 0 1 0 0 1`.

### 1.6. Topologías: punto a punto, bus y direcciones

| Concepto | Descripción |
|---|---|
| Punto a punto | Dos dispositivos conectados directamente, como en UART. |
| Bus | Varios dispositivos comparten líneas de comunicación, como en I2C. |
| Dirección | Identificador que permite seleccionar un dispositivo en un bus direccionado, como I2C. |

```mermaid
flowchart LR
    subgraph P[Punto a punto]
        A[Equipo A] --- B[Equipo B]
    end
    subgraph Q[Bus compartido]
        M[Maestro] --- L[Bus]
        L --- E1[Esclavo 1]
        L --- E2[Esclavo 2]
        L --- E3[Esclavo 3]
    end
```

### 1.7. Líneas de comunicación y alimentación

En los apuntes se cuentan cuatro cables para UART e I2C cuando se incluye la alimentación del periférico: dos señales, GND y VCC. VCC no es una señal del protocolo y no se necesita compartirla si cada dispositivo tiene alimentación independiente; sí se requiere una referencia eléctrica común en estas conexiones típicas.

## 2. UART (Universal Asynchronous Receiver-Transmitter)

Es un periférico de comunicación asíncrona que, en su conexión habitual, permite intercambiar información entre dos dispositivos.

### 2.1. Conexión cruzada

```mermaid
flowchart LR
    subgraph A[Dispositivo A]
        A1[TX]
        A2[RX]
        A3[GND]
    end
    subgraph B[Dispositivo B]
        B1[RX]
        B2[TX]
        B3[GND]
    end
    A1 --> B1
    B2 --> A2
    A3 --- B3
```

Los dispositivos deben compartir tierra y utilizar niveles eléctricos compatibles.

### 2.2. Trama UART

| Elemento | Función |
|---|---|
| Idle | Reposo en nivel alto. |
| Start | Nivel bajo durante un tiempo de bit; sincroniza el receptor. |
| Datos | Habitualmente 8 bits, enviados desde el LSB. |
| Paridad | Opcional; permite detectar ciertos errores. |
| Stop | Nivel alto durante el intervalo de parada configurado. |

```mermaid
flowchart LR
    A[Reposo 1] --> B[Inicio 0] --> C[Datos b0 a b7] --> D[Paridad opcional] --> E[Parada 1]
```

El receptor detecta el inicio de la trama y utiliza su reloj interno para muestrear cerca del centro de cada bit. Los dos equipos deben coincidir en velocidad, cantidad de bits, paridad y parada.

**Configuración 8N1:** 8 bits de datos, sin paridad y 1 bit de parada. Con el bit de inicio se transmiten 10 bits por cada byte útil.

$$T_{trama}=\frac{10}{R_b}$$

A 9600 baudios, una trama 8N1 dura aproximadamente 1,042 ms.

### 2.3. Ventajas y limitaciones

| Ventajas | Limitaciones |
|---|---|
| Poco cableado y comunicación simultánea. | Conexión habitual punto a punto. |
| Útil para depuración, GPS y módulos externos. | Requiere configuraciones compatibles y no incluye confirmación de entrega por sí misma. |

Los pines adicionales pueden servir para reiniciar o despertar módulos. RTS y CTS pueden utilizarse para control de flujo por hardware cuando se configura esa función.

## 3. I2C (Inter-Integrated Circuit)

Bus síncrono que permite conectar varios dispositivos utilizando dos líneas compartidas de señal, además de GND.

| Línea | Función |
|---|---|
| SDA | Datos y direcciones, bidireccional. |
| SCL | Reloj de comunicación. |

El controlador (maestro) inicia la comunicación y genera el reloj. Los dispositivos objetivo (esclavos) responden cuando son seleccionados por su dirección. Las líneas funcionan con drenaje abierto y resistencias pull-up.

```mermaid
flowchart TD
    A[ESP32 controlador] --- B[Bus SDA y SCL]
    B --- C[LCD 0x27]
    B --- D[Sensor 0x68]
```

### 3.1. Conversación básica

```mermaid
flowchart LR
    A[START] --> B[Dirección 7 bits] --> C[Bit R/W] --> D[ACK] --> E[Datos] --> F[ACK o NACK] --> G[STOP]
```

- R/W = 0: escritura; R/W = 1: lectura.
- ACK: el receptor lleva SDA a bajo para confirmar un byte.
- NACK: SDA permanece alto; puede indicar ausencia de respuesta o finalizar una lectura.
- Se transmiten los bits desde el MSB.

Las direcciones de 7 bits ofrecen 128 combinaciones, de las cuales 112 son direcciones ordinarias no reservadas. La cantidad práctica depende también de la capacitancia, las direcciones de los dispositivos y el diseño eléctrico.

## 4. SPI (Serial Peripheral Interface)

Bus síncrono de alta velocidad que utiliza líneas independientes para enviar y recibir datos. Un controlador genera el reloj y selecciona el dispositivo mediante CS.

| Línea | Función |
|---|---|
| SCK | Reloj. |
| MOSI | Datos del maestro al esclavo. |
| MISO | Datos del esclavo al maestro. |
| CS/SS | Selección del dispositivo, normalmente activa en bajo. |

```mermaid
flowchart LR
    A[ESP32 maestro] -->|SCK y MOSI| B[Periférico SPI]
    B -->|MISO| A
    A -->|CS| B
```

No incorpora direccionamiento por bytes ni ACK general. Normalmente se necesitan tres señales compartidas y una selección CS por periférico, además de tierra común.

## 5. Comparación de protocolos

| Característica | UART | I2C | SPI |
|---|---|---|---|
| Reloj compartido | No | SCL | SCK |
| Líneas de señal | 2 | 2 | 3 + N selecciones |
| Transmisión | Full-duplex | Half-duplex | Full-duplex |
| Selección | Punto a punto | Dirección | CS |
| Confirmación integrada | No | ACK/NACK | No |
| Velocidades de ejemplo | 9600–115200 bps | 100–400 kHz | 1–40 MHz, según dispositivo |
| Aplicación | Monitor serie, GPS | LCD, sensores | MicroSD, TFT |

Las velocidades son ejemplos, no límites universales. Las distancias dependen del cableado, niveles eléctricos y frecuencia; UART lógica no equivale a RS-232 o RS-485.

## 6. Concurrencia en buses compartidos

Si varias tareas de FreeRTOS acceden a un mismo bus, sus operaciones pueden interferir. Un mutex permite proteger una transacción completa cuando el controlador o la biblioteca no ofrecen ya la protección necesaria.

```mermaid
flowchart TD
    A[Tarea solicita mutex] --> B{Disponible}
    B -->|No| C[Esperar hasta el límite configurado]
    C --> B
    B -->|Sí| D[Ejecutar transacción]
    D --> E[Liberar mutex]
```

`xSemaphoreTake(mutex, tiempo_espera)` solicita el recurso. Se debe verificar que la adquisición tuvo éxito antes de utilizarlo. `xSemaphoreGive(mutex)` lo libera al terminar. Un mutex no es lo mismo que un semáforo de conteo: proporciona exclusión mutua y, en FreeRTOS, herencia de prioridad.

## 7. Glosario

| Término | Significado |
|---|---|
| TX / RX | Transmisión / recepción. |
| LSB / MSB | Bit menos / más significativo. |
| Baud | Símbolos transmitidos por segundo. |
| ACK / NACK | Confirmación / ausencia de confirmación. |
| Buffer | Memoria temporal para datos pendientes. |
| Trama | Unidad organizada de transmisión. |
| Bus | Líneas de comunicación compartidas. |
| Mutex | Mecanismo de exclusión mutua. |
| FreeRTOS | Sistema operativo de tiempo real. |
| GPIO | Entrada y salida de propósito general. |

## 8. Formulario

| Concepto | Fórmula |
|---|---|
| Tiempo de bit binario | $T_{bit}=1/R_b$ |
| Tiempo de trama UART | $T_{trama}=N_{bits}/R_b$ |
| Bits de trama 8N1 | $1+8+1=10$ |
| Líneas SPI para N periféricos | $3+N$ (sin contar GND) |

## 9. Resumen general

UART transmite sin reloj compartido; I2C y SPI utilizan reloj. I2C facilita conectar varios dispositivos con pocas líneas y SPI favorece transferencias rápidas. La selección depende de los requisitos del proyecto. Si varias tareas utilizan el mismo bus, la exclusión mutua ayuda a mantener las transacciones ordenadas.

---

**Fuente:** fotografías de los apuntes y resumen teórico proporcionado para la clase 03.

**Complementos y precisiones:** se añadieron ejemplos de orden de bits y duración de trama, se distinguieron baudios de bits por segundo, se aclararon las direcciones reservadas de I2C y la protección mediante mutex. La anotación aislada de IPv4 (192.168.3.232/24, red 192.168.3.0) no se desarrolla porque no pertenece al tema central. Fecha pendiente de confirmar. Se incorporó la fotografía adicional sobre interfaces de comunicación, protocolo, trama, buffer, topologías y cableado. La distinción entre líneas de señal y alimentación es una aclaración técnica complementaria.
