# Práctica de Laboratorio No. 03: Programación y Control de Manipulador SCARA EPSON T3-401S

- **Asignatura:** Robótica Industrial (2026-II)
- **Ubicación:** Laboratorio de Sistemas Inteligentes Robotizados (LabSIR — Universidad Nacional de Colombia)
- **Equipo de Trabajo:** Grupo 4C
- **Integrantes:**
  - Sharon M. Lobo V.
  - Cristian E. Agualimpia T.
  - Fabian S. Abreo

---

## 1. Planteamiento de la Celda Robótica y Estrategia de Control

En esta experiencia se diseñó, simuló e implementó una celda de manipulación de precisión empleando un robot industrial **SCARA EPSON T3-401S** dotado con un efector final neumático de succión por vacío. El objetivo operativo consiste en ejecutar una rutina de *Pick & Place* sobre una cubeta estándar de 30 cavidades ($5 \times 6$, con paso entre centros de $50\text{ mm}$), trasladando de forma alternada **dos huevos (Huevo A y Huevo B)** mediante **saltos de caballo de ajedrez** ($\Delta\text{fila} = \pm 2, \Delta\text{col} = \pm 1$ o viceversa) hasta recorrer la totalidad de las celdas sin repeticiones ni colisiones.

### Operación en LabSIR sin Consola Portátil (*Teach Pendant*)
Debido a la configuración de la estación en el laboratorio, el manipulador opera sin consola portátil física (*Teach Pendant*), manteniendo instalado el conector puente **`TP Bypass Plug`** en el puerto posterior de la base para habilitar el circuito de seguridad en modo automático y desde PC. Dado que el controlador viene integrado en la propia base del robot, toda la supervisión y control se centraliza mediante:
- **Control directo desde PC:** Comunicación entre el software **EPSON RC+ 7.0** y el controlador embebido mediante interfaz **USB** o red **Ethernet (TCP/IP)**.
- **Circuito de seguridad físico:** Pulsador externo de **Paro de Emergencia (E-Stop)** ubicado en el puesto de operación y cableado al puerto de seguridad del manipulador.

<table>
  <tr>
    <th align="center" width="50%">Estación de Control PC (EPSON RC+ 7.0)</th>
    <th align="center" width="50%">Pulsador de Paro de Emergencia (E-Stop)</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="archivos/estacion_pc_epson_rc.jpeg" alt="Estación de control PC" width="100%">
    </td>
    <td align="center" width="50%">
      <img src="archivos/boton_stop.jpeg" alt="Botón de Paro de Emergencia" width="100%">
    </td>
  </tr>
</table>

---

## 2. Benchmarking de Manipuladores Industriales (LabSIR)

El siguiente cuadro contrasta la arquitectura SCARA de 4 ejes del **EPSON T3-401S** frente a los manipuladores antropomorfos de 6 ejes trabajados en prácticas previas del laboratorio (**Motoman MH6** y **ABB IRB140**):

| Parámetro Técnico | Epson T3-401S | Motoman MH6 (Estación Lab) | ABB IRB140 |
| :--- | :--- | :--- | :--- |
| **Fabricante** | Seiko Epson | Yaskawa Motoman | ABB |
| **Cinemática y GDL** | SCARA de 4 GDL (`R-R-P-R`) | Articulado vertical de 6 GDL (`6R`) + 2 ejes externos en estación (8 GDL totales) | Articulado vertical de 6 GDL (`6R`) |
| **Controlador** | Integrado en la base del robot | DX100 | IRC5 |
| **Carga máxima (Payload)** | 3 kg (1 kg nominal) | 6 kg | 6 kg |
| **Alcance máximo** | 400 mm (225 mm + 175 mm) | 1422 mm | 810 mm |
| **Repetibilidad** | ±0,02 mm ($J_1$–$J_3$) / ±0,02° ($J_4$) | ±0,08 mm | ±0,03 mm |
| **Velocidad máxima** | $J_1+J_2$: 3700 mm/s (PTP)<br>$J_3$ (Z): 1000 mm/s<br>$J_4$ (U): 2600 °/s | S: 220 °/s; L: 200 °/s; U: 220 °/s;<br>R: 410 °/s; B: 410 °/s; T: 610 °/s | Eje 1: 200 °/s; Eje 2: 200 °/s; Eje 3: 260 °/s;<br>Eje 4: 360 °/s; Eje 5: 360 °/s; Eje 6: 450 °/s |
| **Envolvente y orientación** | Cilíndrica; rotación controlada únicamente alrededor del eje vertical ($U$) | Tridimensional amplia; orientación completa en 3 ejes ($R, P, Y$) | Tridimensional compacta; orientación completa en 3 ejes ($R, P, Y$) |
| **Masa e instalación** | 16 kg (montaje sobre mesa) | 130 kg (piso, pared o techo) | 98 kg (piso, pared o techo) |
| **Fortaleza principal** | Alta velocidad en plano horizontal, precisión micrométrica y bajo costo de integración | Gran alcance y versatilidad para celdas multi-eje | Balance óptimo entre precisión, carga y compacidad en 6 ejes |

---

## 3. Puesta en Marcha, Referencias y Control Manual en EPSON RC+ 7.0

### 3.1. Definición de Origen Mecánico y Postura `Home`
En el EPSON T3-401S existen dos referencias fundamentales:
1. **Cero mecánico de encoders (`Pulso 0`):** Brazo 1 alineado con el eje $+X$ de la base, Brazo 2 completamente extendido colineal al Brazo 1, husillo $J_3$ en su límite superior (0 mm) y cara plana de $J_4$ apuntando al frente.
2. **Posición de reposo programable (`Home`):** Postura segura definida por el usuario desde `Tools → Robot Manager → Home Config` mediante el botón **Read Current Position**, la cual guarda las coordenadas articulares en pulsos de encoder para ser invocada al inicio y cierre del ciclo:

| Articulación | Eje / Tipo de Movimiento | Posición `Home` (Pulsos de Encoder) |
| :--- | :--- | :---: |
| **$J_1$** | Rotación del Brazo 1 respecto a la base | `204800` |
| **$J_2$** | Rotación del Brazo 2 respecto al Brazo 1 | `0` |
| **$J_3$** | Desplazamiento lineal vertical (eje Z) | `0` |
| **$J_4$** | Rotación de la brida de la ventosa (eje U) | `0` |

### 3.2. Operación Manual (*Jog & Teach*) y Sistemas de Coordenadas
Para posicionar el efector final y registrar puntos sin *Teach Pendant*, se accede a **Tools → Robot Manager (`F6`)**, se energizan los servomotores en la pestaña **Control Panel** (`Motor On`) y se opera desde la pestaña **Jog & Teach**:

- **Modos de desplazamiento (`Jog Mode`):**
  - **`Joint` (Articular):** Accionamiento independiente de cada motor mediante los pulsadores `J1+`/`J1−`, `J2+`/`J2−`, `J3+`/`J3−` (en mm) y `J4+`/`J4−` (en grados).
  - **`World` (Cartesiano Base):** Traslación ortogonal del TCP respecto al sistema `Local 0` mediante `X+`/`X−`, `Y+`/`Y−`, `Z+`/`Z−` y giro alrededor de $Z$ con `U+`/`U−`. Debido a la geometría SCARA de 4 GDL, no existen rotaciones independientes en $X$ ($W$) ni en $Y$ ($V$).
  - **Otros marcos disponibles:** **`Tool`** (ejes solidarios a la herramienta), **`Local`** (planos personalizados definidos por el usuario) y **`ECP`** (punto de control externo).
- **Resolución de paso (`Jog Distance`):**
  - **`Short`:** Incrementos finos de 0,1 mm o 0,1° (ideal para ajustar la altura de contacto sobre el huevo).
  - **`Medium`:** Incrementos intermedios de 1 mm o 1°.
  - **`Long`:** Desplazamientos amplios de 10 mm o 10°.
  - **`Continuous`:** Movimiento sostenido mientras se mantiene pulsado el botón en pantalla.

### 3.3. Gestión de Velocidad Manual vs. Modos de Potencia
EPSON RC+ 7.0 separa la rapidez de desplazamiento manual de la potencia eléctrica entregada a los servodrivers:
- **Selector de Velocidad Manual (`Speed` en *Jog & Teach*):** Permite alternar entre **`Low` (Baja)** —seleccionada por defecto para aproximaciones seguras y enseñanza de puntos con `Teach`— y **`High` (Alta)** para traslados largos en zonas despejadas.
- **Modos de Potencia (`Control Panel`):**
  - **`POWER LOW`:** Limita la velocidad lineal máxima a **300 mm/s** y reduce el torque por seguridad. Todo movimiento manual en *Jog & Teach* opera internamente bajo esta restricción.
  - **`POWER HIGH`:** Habilita el **100%** de las prestaciones dinámicas del robot (3700 mm/s en PTP) durante la ejecución automática del programa, donde la rapidez se regula por código mediante `Speed` y `Accel`.

---

## 4. Arquitectura de Software y Comunicación

### 4.1. Enlace PC – Controlador y Ejecución de Trayectorias
La estación de desarrollo se enlaza con el controlador integrado del T3-401S desde **`Setup → PC to Controller Communications`** utilizando dos vías posibles:
- **Puerto USB (`No.1 USB`):** Conexión directa punto a punto mediante cable USB tipo B.
- **Puerto LAN (`Ethernet TCP/IP`):** Conexión de red configurando la dirección IP del controlador (IP de fábrica: `192.168.0.1`, máscara `255.255.255.0`).

Una vez verificado el estado `Connected`, al compilar con **Build**, EPSON RC+ 7.0 valida la sintaxis **SPEL+** y descarga tanto el código objeto como la tabla de puntos al controlador. Durante la ejecución, el controlador resuelve la cinemática inversa de cada celda de la matriz `Pallet`, interpola los perfiles de velocidad/aceleración, convierte los ángulos articulares a pulsos de encoder y sincroniza la activación de las salidas digitales.

### 4.2. Comparativa de Entornos de Programación

| Criterio | EPSON RC+ 7.0 | ABB RobotStudio | RoboDK |
| :--- | :--- | :--- | :--- |
| **Ecosistema y compatibilidad** | Exclusivo para manipuladores Epson. | Exclusivo para manipuladores ABB (IRC5 / OmniCore). | Multimarca (+500 modelos: ABB, Motoman, Epson, KUKA, Fanuc). |
| **Lenguaje y API** | **SPEL+** (estructurado, sintaxis tipo BASIC). | **RAPID** (modular, con datos `tooldata`, `wobjdata`, `robtarget`). | API abierta en **Python, C# y C++** + post-procesadores nativos. |
| **Simulación y validación** | Simulador 3D integrado y monitor de E/S virtuales. | Gemelo digital exacto con controlador virtual IRC5. | Simulación 3D rápida de trayectorias, alcance y singularidades. |
| **Operación sin TP físico** | **Control total desde PC** (*Robot Manager* nativo). | Requiere FlexPendant físico o FlexPendant virtual en estación. | Control en línea desde PC mediante drivers de comunicación. |
| **Generación de matrices** | Instrucción nativa `Pallet` a partir de 3 vértices. | Ciclos `FOR` y desplazamientos (`Offs` / `RelTool`). | Algoritmos y arreglos generados vía script en Python. |

### 4.3. Equivalencia de Instrucciones de Movimiento

| Tipo de Trayectoria | EPSON RC+ 7.0 (`SPEL+`) | ABB RobotStudio (`RAPID`) | RoboDK (`Python API`) | Aplicación en la Práctica |
| :--- | :---: | :---: | :---: | :--- |
| **Punto a punto (PTP articular)** | `Go` | `MoveJ` | `MoveJ` | Retorno rápido a `Home`. |
| **Lineal continua (CP)** | `Move` | `MoveL` | `MoveL` | Aproximaciones rectas de precisión. |
| **Circular continua (CP)** | `Arc` / `Arc3` | `MoveC` | `MoveC` | Trayectorias curvas o arcos 3D. |
| **Ciclo *Pick & Place* en arco U invertida** | `Jump` | Secuencia `MoveL` + `MoveJ` + `MoveL` | Secuencia `MoveL` + `MoveJ` + `MoveL` | **Salto de caballo:** eleva $Z$ hasta `LimZ`, cruza en $XY$ y desciende verticalmente sin golpear el otro huevo. |

---

## 5. Efector Final Neumático y Control de Entradas/Salidas (E/S)

### 5.1. Arquitectura del Gripper por Vacío y Tablero Neumático
Para manipular los huevos sin fracturar la cáscara y compensar tolerancias verticales de la cubeta de cartón, se empleó una **ventosa de fuelle en silicona** acoplada al extremo del husillo $J_4$ (operando dentro de la presión neumática nominal del T3-401S, $\le 0{,}59\text{ MPa}$). El suministro de vacío se gobierna desde el gabinete inferior de la celda mediante un conjunto de **electroválvulas neumáticas** alimentadas por una fuente de control de 24 V CC.

<table>
  <tr>
    <th align="center" width="50%">Manipulador SCARA, Ventosa de Fuelle y TP Bypass Plug</th>
    <th align="center" width="50%">Gabinete Inferior: Fuente 24 V y Electroválvulas Neumáticas</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="archivos/celda_epson_cubeta.jpeg" alt="Celda EPSON T3-401S y cubeta" height="380">
    </td>
    <td align="center" width="50%">
      <img src="archivos/sistema_neumatico_control.jpeg" alt="Sistema neumático y electroválvulas" height="500">
    </td>
  </tr>
</table>

### 5.2. Supervisión en *I/O Monitor* y Control en SPEL+
El accionamiento de la electroválvula de vacío se asignó al **bit `9`** de salidas digitales (`On 9` / `Off 9`). Desde la herramienta **I/O Monitor** de EPSON RC+ 7.0 se verifica en tiempo real tanto el estado lógico del bit `9` (indicador verde `1` = succión activa / blanco `0` = succión liberada) como las banderas de estado del controlador (`Ready`, `Running`, `Paused`, `Error`, `Warning` y `EStopOff`).

En la rutina desarrollada, la salida `9` se inicializa apagada (`Off 9`) al arrancar, se energiza (`On 9`) tras descender sobre la celda de origen con una pausa de estabilización (`Wait 0.3`), y se desenergiza (`Off 9`) al alcanzar la celda destino para liberar el huevo.

---

## 6. Calibración de la Cubeta, Lógica del Algoritmo y Código SPEL+

### 6.1. Mapeo Matricial con `Pallet`
En lugar de enseñar manualmente las 30 cavidades de la cubeta ($5\text{ filas} \times 6\text{ columnas}$, paso entre centros $= 50\text{ mm}$), se registraron únicamente tres esquinas mediante *Jog & Teach* (`Point1`, `Point2`, `Point3`) y el controlador interpoló automáticamente la matriz completa mediante `Pallet 1, Point1, Point2, Point3, 5, 6`:

| Fila / Columna | Columna 1 | Columna 2 | Columna 3 | Columna 4 | Columna 5 | Columna 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Fila 1** | **1 — Huevo A (Inicio)**<br>*(`Point1`)* | 2 | 3 | 4 | 5 | **6**<br>*(`Point2`)* |
| **Fila 2** | 7 | 8 | 9 | 10 | 11 | 12 |
| **Fila 3** | 13 | 14 | 15 | 16 | 17 | 18 |
| **Fila 4** | 19 | 20 | 21 | 22 | 23 | 24 |
| **Fila 5** | **25**<br>*(`Point3`)* | 26 | 27 | 28 | 29 | **30 — Huevo B (Inicio)** |

### 6.2. Diagrama de Flujo de la Rutina

```mermaid
flowchart TD
    A([Inicio: main]) --> B[Motor On, Power High,<br>Accel 50/50, Speed 50, LimZ 0]
    B --> C
