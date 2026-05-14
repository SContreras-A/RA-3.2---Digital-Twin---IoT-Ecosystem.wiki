# RA 3.2 - Gemelo Digital de un Tanque con CODESYS, ESP32, Modbus TCP y Ubidots

## 1. Descripción general del proyecto

Este proyecto consiste en el diseño, implementación y validación de un **gemelo digital para el monitoreo y control del nivel de un tanque de líquido. La solución integra un activo físico, un activo virtual desarrollado en CODESYS y una plataforma IoT para visualización y control remoto.

El sistema parte de una lógica de control previamente desarrollada para supervisar el nivel del tanque mediante tres sensores digitales ubicados en distintas alturas. A partir de estas señales, el sistema determina si el tanque se encuentra vacío, en nivel bajo, en nivel óptimo, lleno o en condición de error por lectura incoherente de sensores.

La evolución del proyecto consiste en conectar el montaje físico y la HMI de CODESYS mediante un microcontrolador **ESP32**, usando el protocolo industrial **Modbus TCP/IP**. Además, el estado del tanque se publica en una plataforma IoT, en este caso **Ubidots**, desde donde también se puede modificar el comportamiento del sistema.

---

## 2. Objetivos

### 2.1. Objetivo general

Desarrollar un gemelo digital funcional de un tanque de nivel, integrando sensores físicos, visualización HMI, comunicación industrial Modbus TCP y monitoreo/control remoto mediante una plataforma IoT.

### 2.2. Objetivos específicos

- Utilizar el montaje físico del tanque desarrollado en la fase previa.
- Utilizar o modificar la HMI desarrollada en CODESYS para representar el estado del tanque.
- Conectar el activo físico y el activo virtual mediante un ESP32 usando Modbus TCP/IP.
- Publicar el estado del tanque en Ubidots.
- Permitir la modificación del estado del tanque desde Ubidots.
- Validar el funcionamiento del sistema mediante pruebas físicas, virtuales e IoT.
- Documentar el proceso de diseño, implementación y validación mediante una narrativa técnica con soporte gráfico.

---

## 3. Planteamiento del problema

En sistemas industriales es común requerir supervisión de variables físicas como nivel, presión, temperatura o caudal. En este caso, se requiere monitorear el nivel de un tanque de líquido mediante sensores digitales y representar su estado tanto en un entorno físico como en un entorno virtual.

El reto principal consiste en lograr que el sistema físico, la HMI y la plataforma IoT compartan información de forma coherente, permitiendo que el usuario pueda observar el estado del tanque y modificar ciertas señales desde un entorno remoto.

El proyecto busca aproximarse al concepto de **gemelo digital**, ya que existe una representación virtual conectada con un activo físico mediante intercambio automático de datos. Esta comunicación permite que los cambios en el sistema real se reflejen en el modelo digital y que las acciones remotas puedan modificar el comportamiento del sistema físico.

---

## 4. Fundamento técnico

### 4.1. Gemelo digital

Un gemelo digital es una representación virtual de un activo físico que recibe datos del mundo real y permite visualizar, analizar o intervenir el comportamiento del sistema. Para este proyecto, el activo físico corresponde al montaje electrónico del tanque y el activo virtual corresponde a la HMI desarrollada en CODESYS.

El gemelo digital implementado incluye los siguientes elementos:

| Elemento | Descripción en el proyecto |
|---|---|
| Activo físico | Montaje del tanque con sensores, pulsadores, LEDs y ESP32 |
| Activo virtual | HMI de CODESYS con indicadores y controles |
| Datos | Estados de sensores, salidas, nivel del tanque y errores |
| Comunicación | Modbus TCP/IP entre CODESYS y ESP32 |
| Plataforma IoT | Ubidots para publicación y modificación remota |
| Validación | Pruebas físicas, pruebas en HMI y pruebas desde plataforma IoT |

---

### 4.2. Protocolo Modbus TCP/IP

Modbus es un protocolo ampliamente usado en automatización industrial para la comunicación entre controladores, sensores, actuadores, sistemas SCADA y dispositivos IoT.

En este proyecto se utiliza **Modbus TCP/IP**, una variante que permite comunicación sobre red Ethernet o WiFi. La arquitectura implementada es de tipo cliente-servidor:

| Dispositivo | Rol Modbus | Función |
|---|---|---|
| CODESYS | Modbus TCP Client / Master | Lee entradas y escribe salidas |
| ESP32 | Modbus TCP Server / Slave | Expone sensores y actuadores como registros Modbus |
| Ubidots | Plataforma IoT | Visualiza y envía comandos remotos |

---

### 4.3. Plataforma IoT Ubidots

Ubidots se utiliza como plataforma IoT para publicar variables del sistema y permitir interacción remota. En la solución propuesta, el ESP32 envía a Ubidots el estado del tanque y recibe comandos para modificar salidas o simular acciones de control.

Variables sugeridas en Ubidots:

| Variable | Tipo | Descripción |
|---|---|---|
| `b1` | Entrada digital | Sensor inferior |
| `b2` | Entrada digital | Sensor medio |
| `b3` | Entrada digital | Sensor superior |
| `error_sensor` | Digital | Indica condición incoherente |
| `cmd_virtual` | Digital | Comando enviado desde Ubidots |
| `h1_optimo` | Digital | Indicador de nivel óptimo |
| `h2_bajo` | Digital | Indicador de nivel bajo |
| `h3_lleno` | Digital | Indicador de nivel alto |
| `h4_vacio` | Digital | Indicador de tanque vacío |
| `h5_error` | Digital | Indicador de error |

---

## 5. Descripción del sistema base

El sistema base está compuesto por tres sensores digitales:

| Sensor | Ubicación | Función |
|---|---|---|
| B1 | Parte inferior del tanque | Detecta nivel mínimo |
| B2 | Parte media del tanque | Detecta nivel adecuado |
| B3 | Parte superior del tanque | Detecta tanque lleno |

A partir de estos sensores se activan cinco salidas:

| Salida | Estado representado |
|---|---|
| H1 | Nivel óptimo |
| H2 | Nivel bajo |
| H3 | Tanque lleno |
| H4 | Tanque vacío |
| H5 | Error de sensores |

El sistema considera como válidas las combinaciones físicamente coherentes de los sensores. Por ejemplo, si B3 está activo, también deberían estar activos B2 y B1, ya que el líquido debe haber alcanzado primero los sensores inferiores.

---

## 6. Tabla de verdad del sistema

| B1 | B2 | B3 | Estado del tanque | H1 | H2 | H3 | H4 | H5 |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | Vacío | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | Nivel bajo | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | Nivel óptimo | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | Tanque lleno | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | Error | 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | Error | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | Error | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | Error | 0 | 0 | 0 | 0 | 1 |

---

## 7. Arquitectura general del gemelo digital

```mermaid
flowchart LR
    A[Activo físico: tanque, sensores y LEDs] --> B[ESP32]
    B <--> C[Modbus TCP/IP]
    C <--> D[CODESYS HMI]
    B <--> E[MQTT / HTTP]
    E <--> F[Ubidots IoT Dashboard]

    D --> G[Visualización local]
    F --> H[Visualización y control remoto]