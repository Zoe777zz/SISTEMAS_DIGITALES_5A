# Sistemas Digitales

**Unidad:** 02  
**Clase:** 04  
**Fecha:** pendiente de confirmar  
**Tema:** Arquitectura de UART, I2C y SPI en la ESP32, señales de control y modos SPI.

---

## 1. UART en la ESP32

UART permite transmitir y recibir datos sin utilizar una línea de reloj compartida. La conexión habitual es punto a punto y utiliza TX y RX cruzados, además de una tierra común.

### 1.1. Periféricos UART

La ESP32 clásica dispone de tres controladores UART por hardware.

| Periférico | TX | RX | Uso habitual |
|---|---|---|---|
| UART0 | GPIO 1 | GPIO 3 | Programación y monitor serie. |
| UART1 | GPIO 10 | GPIO 9 | Periféricos externos; conviene reasignar los pines cuando están ocupados por la memoria Flash. |
| UART2 | GPIO 17 | GPIO 16 | Comunicación con otros dispositivos. |

Los pines indicados son asignaciones tradicionales de la ESP32 clásica, no garantías para todas las placas o versiones de las bibliotecas. Se pueden reasignar mediante la matriz GPIO; algunos módulos reservan GPIO 16 y 17 para PSRAM.

### 1.2. Conversión USB a UART

USB y UART son interfaces diferentes. En muchas placas ESP32 DevKit, un chip puente como CP2102 o CH340 convierte la comunicación USB de la computadora en señales UART.

```mermaid
flowchart LR
    A[Computadora] <-->|USB| B[CP2102 o CH340]
    B <-->|UART TX y RX| C[ESP32 UART0]
```

### 1.3. Orden de bits y muestreo

En UART convencional, se transmite primero el LSB. El receptor detecta el bit de inicio y muestrea cerca del centro de cada bit con su reloj interno. En I2C, en cambio, se transmite primero el MSB.

## 2. Arquitectura eléctrica de I2C

I2C conecta varios dispositivos mediante dos señales compartidas. El controlador o maestro genera el reloj e inicia las transacciones; los dispositivos objetivo o esclavos responden cuando se selecciona su dirección.

### 2.1. Pines en la ESP32

| Señal | GPIO habitual | Función |
|---|---|---|
| SDA | 21 | Datos y direcciones. |
| SCL | 22 | Reloj. |
| GND | GND | Referencia común. |

La ESP32 clásica tiene dos controladores I2C. Los pines pueden reasignarse a GPIO compatibles con entrada y salida.

### 2.2. Drenaje abierto (Open-Drain)

Las salidas pueden llevar la línea a nivel bajo o dejarla liberada. Las resistencias pull-up mantienen SDA y SCL en alto cuando ningún dispositivo las lleva a bajo.

```mermaid
flowchart TD
    V[3,3 V] --- R1[Resistencia pull-up SDA]
    V --- R2[Resistencia pull-up SCL]
    R1 --- S[SDA]
    R2 --- C[SCL]
    S --- M[ESP32]
    C --- M
    S --- T[Periférico I2C]
    C --- T
```

Esto evita que una salida fuerce el nivel alto mientras otra fuerza el nivel bajo, aunque no elimina los conflictos lógicos de comunicación. Se debe comprobar que las tensiones sean compatibles con la ESP32.

### 2.3. Conversación I2C

| Etapa | Descripción |
|---|---|
| START | SDA pasa de alto a bajo mientras SCL está alto. |
| Dirección | Se envían 7 bits de dirección, comenzando por el MSB. |
| R/W | 0 para escritura; 1 para lectura. |
| ACK | El receptor lleva SDA a bajo durante el noveno pulso de reloj. |
| Datos | Se transmiten bytes de 8 bits, MSB primero. |
| ACK/NACK | El receptor confirma el byte o deja SDA en alto. |
| STOP | SDA pasa de bajo a alto mientras SCL está alto. |

```mermaid
sequenceDiagram
    participant M as ESP32 controlador
    participant T as Periférico I2C
    M->>T: START + dirección + R/W = 0
    T-->>M: ACK
    M->>T: Byte de datos (MSB primero)
    T-->>M: ACK
    M->>T: STOP
```

El diagrama representa una escritura. En una lectura, el periférico transmite los datos y el controlador genera ACK para continuar o NACK para finalizar la lectura.

### 2.4. Reglas de SDA y SCL

| Estado de SCL | Comportamiento de SDA |
|---|---|
| Bajo (0) | Los datos pueden cambiar. |
| Alto (1) | Los datos deben permanecer estables para su lectura. |

START y STOP son las excepciones a la regla de estabilidad de SDA durante SCL alto.

### 2.5. ACK y NACK

- **ACK (Acknowledge):** SDA en bajo durante el noveno pulso; confirma la recepción a nivel de bus.
- **NACK (Not Acknowledge):** SDA en alto durante el noveno pulso. Puede indicar que no existe un dispositivo en la dirección indicada, que no acepta un byte o que el controlador termina de leer.

El ACK no garantiza que la aplicación haya procesado correctamente los datos.

### 2.6. Direcciones y velocidades

Ejemplos de direcciones de 7 bits: `0x27` para ciertos adaptadores LCD y `0x68` para ciertos sensores. Son valores ilustrativos y dependen del dispositivo.

| Modo | Frecuencia de reloj |
|---|---|
| Standard-mode | 100 kHz |
| Fast-mode | 400 kHz |

Una dirección de 7 bits permite 128 combinaciones, con 112 direcciones ordinarias no reservadas. La cantidad de dispositivos reales depende del diseño del bus y de las direcciones disponibles.

## 3. SPI (Serial Peripheral Interface)

SPI es una interfaz síncrona que utiliza un reloj generado por el maestro y líneas independientes de transmisión y recepción. Normalmente se selecciona un periférico a la vez mediante CS.

### 3.1. Señales principales

| Señal | Significado | Dirección |
|---|---|---|
| SCK | Serial Clock | Maestro a esclavo |
| MOSI | Master Out Slave In | Maestro a esclavo |
| MISO | Master In Slave Out | Esclavo a maestro |
| CS/SS | Chip Select / Slave Select | Maestro a esclavo |

CS normalmente se activa con nivel bajo. Los periféricos no seleccionados deben liberar MISO cuando comparten esa línea.

```mermaid
flowchart LR
    M[ESP32 maestro] -->|SCK y MOSI| A[Periférico A]
    M -->|SCK y MOSI| B[Periférico B]
    A -->|MISO compartido| M
    B -->|MISO compartido| M
    M -->|CS A| A
    M -->|CS B| B
```

### 3.2. Full-duplex: para leer hay que enviar

Por cada pulso de SCK, el maestro puede transmitir un bit por MOSI y recibir otro por MISO simultáneamente. Para recibir un byte, debe generar ocho pulsos de reloj, normalmente enviando un byte de relleno (`0x00` o `0xFF`, según el periférico).

```mermaid
sequenceDiagram
    participant M as Maestro
    participant E as Esclavo
    M->>E: CS = 0
    M->>E: MOSI - byte de relleno y 8 pulsos SCK
    E-->>M: MISO - byte recibido simultáneamente
    M->>E: CS = 1
```

Algunos periféricos requieren enviar primero un comando o dirección de registro. Esto depende del dispositivo, no de una regla universal de SPI.

### 3.3. ¿Por qué SPI es rápido?

- Normalmente utiliza salidas push-pull, que fuerzan activamente los niveles alto y bajo.
- No exige una dirección de bus ni un ACK por cada byte.
- No requiere bits de inicio y parada por byte como UART, ni condiciones START/STOP como I2C; CS suele delimitar la transacción.

Su velocidad depende del periférico, la frecuencia del reloj y la calidad del cableado. A cambio, necesita más pines cuando aumenta la cantidad de dispositivos.

## 4. Modos SPI: CPOL y CPHA

La polaridad y la fase del reloj determinan cuándo se capturan los datos. Ambos extremos deben utilizar el mismo modo.

- **CPOL (Clock Polarity):** nivel del reloj cuando está en reposo. 0 significa bajo; 1 significa alto.
- **CPHA (Clock Phase):** define si se captura el dato en el primer flanco (0) o en el segundo flanco (1).

| Modo | CPOL | CPHA | Reposo SCK | Flanco de captura |
|---|---|---|---|---|
| 0 | 0 | 0 | Bajo | Subida (primero) |
| 1 | 0 | 1 | Bajo | Bajada (segundo) |
| 2 | 1 | 0 | Alto | Bajada (primero) |
| 3 | 1 | 1 | Alto | Subida (segundo) |

### 4.1. Representación del reloj

```text
Modo 0 y modo 1 (CPOL = 0)
          ┌────┐    ┌────┐
SCK  ─────┘    └────┘    └─────
          ↑    ↓    ↑    ↓
Modo 0:   lee       lee
Modo 1:        lee       lee

Modo 2 y modo 3 (CPOL = 1)
     ─────┐    ┌────┐    ┌─────
SCK       └────┘    └────┘
          ↓    ↑    ↓    ↑
Modo 2:   lee       lee
Modo 3:        lee       lee
```

El flanco de captura depende de CPOL y CPHA conjuntamente. CPHA = 0 no significa siempre flanco de subida.

## 5. SPI en la ESP32

La ESP32 clásica dispone de cuatro controladores SPI. SPI0 y SPI1 se utilizan para la memoria; SPI2 y SPI3, conocidos tradicionalmente como HSPI y VSPI, pueden utilizarse para periféricos de propósito general.

| Señal | VSPI (SPI3) | HSPI (SPI2) |
|---|---|---|
| SCK | GPIO 18 | GPIO 14 |
| MISO | GPIO 19 | GPIO 12 |
| MOSI | GPIO 23 | GPIO 13 |
| CS | GPIO 5 | GPIO 15 |

Son asignaciones habituales para la ESP32 clásica. Los pines pueden variar o reasignarse; se debe revisar el modelo de placa y evitar conflictos con los pines de arranque.

## 6. ¿Qué protocolo elegir?

| Característica | UART | I2C | SPI |
|---|---|---|---|
| Sincronización | Asíncrona | Síncrona | Síncrona |
| Señales (sin GND) | 2 | 2 | 3 + N selecciones CS |
| Transmisión | Full-duplex | Half-duplex | Full-duplex |
| Selección | Punto a punto habitual | Dirección | CS |
| Salida habitual | Push-pull | Open-drain | Push-pull |
| ACK integrado | No | Sí, con posibilidad de NACK | No |
| Velocidad de ejemplo | 9600–115200 bps | 100–400 kHz | 1–40 MHz o más según hardware |
| Aplicación | GPS, monitor serie | LCD, múltiples sensores | TFT, MicroSD, Flash |

```mermaid
flowchart TD
    A[Elegir interfaz] --> B{Necesidad principal}
    B -->|Dos equipos y simplicidad| C[UART]
    B -->|Varios dispositivos con pocos pines| D[I2C]
    B -->|Alta velocidad y pines disponibles| E[SPI]
```

No existe un protocolo mejor para todos los casos. La elección depende del número de dispositivos, velocidad, pines disponibles, distancia y requisitos de la aplicación.

## 7. Glosario

| Término | Significado |
|---|---|
| CP2102 / CH340 | Puentes USB a UART. |
| Open-drain | Salida que fuerza el nivel bajo o libera la línea. |
| Pull-up | Resistencia que mantiene una línea liberada en alto. |
| Push-pull | Salida que fuerza activamente alto y bajo. |
| START / STOP | Condiciones de inicio y finalización I2C. |
| R/W | Bit de lectura o escritura I2C. |
| ACK / NACK | Confirmación o ausencia de confirmación. |
| CS | Selección del periférico SPI. |
| CPOL | Polaridad del reloj. |
| CPHA | Fase de captura del reloj. |
| Dummy byte | Byte de relleno enviado para generar reloj. |

## 8. Formulario

| Concepto | Fórmula |
|---|---|
| Tiempo de bit UART binaria | $T_{bit}=1/R_b$ |
| Período del reloj síncrono | $T=1/f_{SCL,SCK}$ |
| Tiempo ideal de un byte SPI | $T_{byte}=8/f_{SCK}$ |
| Tiempo ideal de dirección y un byte I2C con ACK | $T=18/f_{SCL}$ |
| Señales SPI para N periféricos | $3+N$ |

**Ejemplos teóricos:** un byte SPI a 1 MHz requiere 8 µs de reloj; una escritura I2C con dirección y un byte a 100 kHz requiere 180 µs de reloj. No se incluyen tiempos adicionales de START, STOP, CS, esperas ni software.

## 9. Resumen general

La ESP32 integra periféricos UART, I2C y SPI con diferentes mecanismos de comunicación. UART usa una conexión cruzada y sincronización sin reloj compartido; I2C emplea direcciones, ACK y líneas de drenaje abierto; SPI utiliza selección por hardware y modos de reloj configurables. Comprender estas diferencias permite realizar conexiones correctas y elegir la interfaz adecuada para cada proyecto.

---

**Fuente:** fotografías de los apuntes y resumen teórico proporcionado para la clase 04.

**Complementos y precisiones:** se corrigió la contradicción del material de referencia sobre el orden de bits (UART convencional: LSB primero; I2C: MSB primero), se aclaró que SPI sí utiliza CS, pero no direcciones de bus, se distinguieron los significados de ACK y NACK y se precisaron los flancos de captura de los cuatro modos. Se añadieron ejemplos de tiempos ideales y precauciones sobre las asignaciones de GPIO. Fecha pendiente de confirmar.
