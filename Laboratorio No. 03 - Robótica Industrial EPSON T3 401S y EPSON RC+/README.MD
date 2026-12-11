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
Para posicionar el efector final y registrar puntos sin *Teach Pendant*, se accede a **Tools → Robot Manager (`F6`)**, se energizan los servomotores en la pestaña **Control Panel** (`Motor On`) y se opera desde la pestaña **Jog & Teach** (*Mover y enseñar*):

- **Modos de desplazamiento (`Jog Mode`):**
  - **`Joint` (Articular):** Accionamiento independiente de cada motor mediante los pulsadores `J1+`/`J1−`, `J2+`/`J2−`, `J3+`/`J3−` (en mm) y `J4+`/`J4−` (en grados).
  - **`World` (Cartesiano Base / Mundo):** Traslación ortogonal del TCP respecto al sistema `Local 0` mediante `X+`/`X−`, `Y+`/`Y−`, `Z+`/`Z−` y giro alrededor de $Z$ con `U+`/`U−`. Debido a la geometría SCARA de 4 GDL, los controles de rotación en $X$ (`±W`) y en $Y$ (`±V`) permanecen deshabilitados.
  - **Otros marcos disponibles:** **`Tool`** (ejes solidarios a la herramienta), **`Local`** (planos personalizados definidos por el usuario) y **`ECP`** (punto de control externo).
- **Resolución de paso (`Jog Distance` / *Distancia de Movimiento*):**
  - **`Short` (Corto):** Incrementos finos de 0,1 mm o 0,1° (ideal para ajustar la altura de contacto sobre el huevo).
  - **`Medium` (Medio):** Incrementos intermedios de 1 mm o 1°.
  - **`Long` (Largo):** Desplazamientos amplios de 10 mm o 10°.
  - **`Continuous` (Continuo):** Movimiento sostenido mientras se mantiene pulsado el botón en pantalla.

### 3.3. Gestión de Velocidad Manual vs. Modos de Potencia
EPSON RC+ 7.0 separa la rapidez de desplazamiento manual de la potencia eléctrica entregada a los servodrivers:
- **Selector de Velocidad Manual (`Speed` en *Mover y enseñar*):** Permite alternar entre **`Low` (Baja)** —seleccionada por defecto para aproximaciones seguras y enseñanza de puntos con `Enseñar` (`Teach`)— y **`High` (Alta)** para traslados largos en zonas despejadas.
- **Modos de Potencia (`Panel de control`):**
  - **`POWER LOW`:** Limita la velocidad lineal máxima a **300 mm/s** y reduce el torque por seguridad. Todo movimiento manual en *Mover y enseñar* opera internamente bajo esta restricción.
  - **`POWER HIGH`:** Habilita el **100%** de las prestaciones dinámicas del robot (3700 mm/s en PTP) durante la ejecución automática del programa, donde la rapidez se regula por código mediante `Speed` y `Accel`.

<table>
  <tr>
    <th align="center" width="50%">Panel de Control: Activación de Motores y Potencia</th>
    <th align="center" width="50%">Mover y Enseñar (<i>Jog &amp; Teach</i>): Control Cartesiano y Puntos</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="archivos/motores.png" alt="Panel de control EPSON RC+ 7.0" width="100%">
    </td>
    <td align="center" width="50%">
      <img src="archivos/mover.png" alt="Pestaña Mover y enseñar en EPSON RC+ 7.0" width="100%">
    </td>
  </tr>
</table>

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

### 4.4. Validación en el Entorno de Simulación 3D
Previo a ejecutar la rutina sobre el manipulador real, se verificaron las trayectorias `Jump`, la altura de seguridad `LimZ` y la distribución de la matriz `Pallet` en el simulador 3D integrado de **EPSON RC+ 7.0**, gestionando desde el árbol de **Objetos de diseño** el modelo del robot (`T3-401S`), las herramientas (`Hands` / `Tool`), los puntos enseñados (`Points`) y el arreglo `Pallet`:

<p align="center">
  <img src="archivos/epson.png" alt="Simulador 3D en EPSON RC+ 7.0" width="760">
</p>

---

## 5. Efector Final Neumático y Control de Entradas/Salidas (E/S)

### 5.1. Arquitectura del Gripper por Vacío y Tablero Neumático
Para manipular los huevos sin fracturar la cáscara y compensar tolerancias verticales de la cubeta de cartón, se empleó una **ventosa de fuelle en silicona** acoplada al extremo del husillo $J_4$ (operando dentro de la presión neumática nominal del T3-401S, $\le 0{,}59\text{ MPa}$). El suministro de vacío se gobierna desde el gabinete inferior de la celda mediante un conjunto de **electroválvulas neumáticas** alimentadas por una fuente de control de 24 V CC.

<table>
  <tr>
    <td align="center" width="35%">
      <img src="archivos/celda_epson_cubeta.jpeg" alt="Celda EPSON T3-401S y cubeta" width="220">
    </td>
    <td width="65%">
      <strong>Manipulador SCARA, Ventosa de Fuelle y TP Bypass Plug</strong><br><br>
      Vista superior de la celda de trabajo con el EPSON T3-401S, el efector final neumático de silicona sobre la cubeta de 30 cavidades y el puente de seguridad <code>TP Bypass Plug</code> conectado en la base.
    </td>
  </tr>
  <tr>
    <td align="center" width="35%">
      <img src="archivos/sistema_neumatico_control.jpeg" alt="Sistema neumático y electroválvulas" width="220">
    </td>
    <td width="65%">
      <strong>Gabinete Inferior: Fuente 24 V y Electroválvulas Neumáticas</strong><br><br>
      Distribución neumática y eléctrica en la parte inferior de la estación, donde se alojan la fuente de alimentación de 24 V CC y el bloque de electroválvulas que gobiernan el vacío mediante la salida digital <code>9</code>.
    </td>
  </tr>
</table>

### 5.2. Supervisión en *Monitor de E/S* y Control en SPEL+
El accionamiento de la electroválvula de vacío se asignó al **bit `9`** de salidas digitales (`On 9` / `Off 9`, identificado como `DO_09`). Desde la herramienta **Monitor de E/S** de EPSON RC+ 7.0 se verifica en tiempo real tanto el estado lógico del bit `9` (indicador verde `1` = succión activa / blanco `0` = succión liberada) como las banderas de estado del controlador (`Ready`, `Running`, `Paused`, `Error`, `Warning` y `EStopOff`).

En la rutina desarrollada, la salida `9` se inicializa apagada (`Off 9`) al arrancar, se energiza (`On 9`) tras descender sobre la celda de origen con una pausa de estabilización (`Wait 0.3`), y se desenergiza (`Off 9`) al alcanzar la celda destino para liberar el huevo.

<p align="center">
  <img src="archivos/D09.png" alt="Monitor de E/S con salida DO_09 activa en EPSON RC+ 7.0" width="480">
</p>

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
    B --> C[Off 9 y desplazamiento a Home]
    C --> D[Call CargarRutas:<br>Cargar arreglos rutaA y rutaB]
    D --> E[Call VerificarRutas:<br>Auditar 30 visitas únicas y cero colisiones]
    E --> F{¿rutaValida == True?}
    F -- No --> G[Imprimir alerta de error en consola]
    G --> M([Retornar a Home y Fin])
    F -- Sí --> H[Generar grilla 5x6:<br>Pallet 1, Point1, Point2, Point3, 5, 6]
    H --> I[Iniciar iterador de salto: i = 1]
    I --> J{¿i <= 29?}
    J -- Sí --> K["Mover Huevo A: rutaA(i) -> rutaA(i+1)<br>Jump origen -> On 9 -> Wait 0.3 -> Jump destino -> Off 9"]
    K --> L["Mover Huevo B: rutaB(i) -> rutaB(i+1)<br>Jump origen -> On 9 -> Wait 0.3 -> Jump destino -> Off 9"]
    L --> N[i = i + 1]
    N --> J
    J -- No --> O[Imprimir: CICLO FINALIZADO 30/30]
    O --> M
```

### 6.3. Código Fuente (`archivos/caballos.txt`)
El programa incorpora una subrutina previa de auditoría (`VerificarRutas`) que comprueba matemáticamente antes de mover el brazo que ambas secuencias cubran las 30 celdas exactamente una vez sin colisiones entre los dos huevos:

```vb
Global Integer i
Global Integer rutaA(30), rutaB(30)
Global Integer visitadasA(30), visitadasB(30)
Global Boolean rutaValida

Function main
    Motor On
    Power High
    Accel 50, 50
    Speed 50
    LimZ 0

    Off 9
    Home

    Call CargarRutas
    Call VerificarRutas

    If rutaValida = True Then
        Call EjecutarCaballos
    Else
        Print "Ejecucion cancelada: revise los arreglos de ruta."
    EndIf

    Home
Fend

Function VerificarRutas
    rutaValida = True

    For i = 1 To 30
        visitadasA(i) = 0
        visitadasB(i) = 0
    Next

    For i = 1 To 30
        visitadasA(rutaA(i)) = visitadasA(rutaA(i)) + 1
        visitadasB(rutaB(i)) = visitadasB(rutaB(i)) + 1

        If rutaA(i) = rutaB(i) Then
            Print "Error de colision en el paso ", i, ": celda ", rutaA(i)
            rutaValida = False
        EndIf
    Next

    For i = 1 To 30
        If visitadasA(i) <> 1 Then
            Print "Error en Huevo A - Celda ", i, " visitada ", visitadasA(i), " veces."
            rutaValida = False
        EndIf
        If visitadasB(i) <> 1 Then
            Print "Error en Huevo B - Celda ", i, " visitada ", visitadasB(i), " veces."
            rutaValida = False
        EndIf
    Next

    If rutaValida = True Then
        Print "VERIFICACION OK: Ambos huevos cubren las 30 posiciones sin repetir ni colisionar."
    EndIf
Fend

Function EjecutarCaballos
    Pallet 1, Point1, Point2, Point3, 5, 6

    For i = 1 To 29
        Print "Salto ", i, " -> Huevo A: ", rutaA(i), " a ", rutaA(i + 1)
        Call MoverHuevo(rutaA(i), rutaA(i + 1))

        Print "Salto ", i, " -> Huevo B: ", rutaB(i), " a ", rutaB(i + 1)
        Call MoverHuevo(rutaB(i), rutaB(i + 1))
    Next

    Print "CICLO FINALIZADO: 30/30 posiciones recorridas por Huevo A y Huevo B."
Fend

Function MoverHuevo(origen As Integer, destino As Integer)
    Jump Pallet(1, origen)
    On 9
    Wait 0.3

    Jump Pallet(1, destino)
    Off 9
    Wait 0.3
Fend

Function CargarRutas
    ' Ciclo hamiltoniano cerrado de 30 posiciones en salto de caballo (Huevo A inicia en 1)
    rutaA(1) = 1   : rutaA(2) = 12  : rutaA(3) = 21  : rutaA(4) = 28  : rutaA(5) = 25
    rutaA(6) = 18  : rutaA(7) = 29  : rutaA(8) = 20  : rutaA(9) = 9   : rutaA(10) = 2
    rutaA(11) = 11 : rutaA(12) = 22 : rutaA(13) = 19 : rutaA(14) = 30 : rutaA(15) = 23
    rutaA(16) = 26 : rutaA(17) = 17 : rutaA(18) = 6  : rutaA(19) = 3  : rutaA(20) = 10
    rutaA(21) = 13 : rutaA(22) = 16 : rutaA(23) = 27 : rutaA(24) = 24 : rutaA(25) = 15
    rutaA(26) = 4  : rutaA(27) = 7  : rutaA(28) = 14 : rutaA(29) = 5  : rutaA(30) = 8

    ' Mismo ciclo cerrado desfasado 13 pasos (Huevo B inicia en 30 sin colisionar)
    rutaB(1) = 30  : rutaB(2) = 23  : rutaB(3) = 26  : rutaB(4) = 17  : rutaB(5) = 6
    rutaB(6) = 3   : rutaB(7) = 10  : rutaB(8) = 13  : rutaB(9) = 16  : rutaB(10) = 27
    rutaB(11) = 24 : rutaB(12) = 15 : rutaB(13) = 4  : rutaB(14) = 7  : rutaB(15) = 14
    rutaB(16) = 5  : rutaB(17) = 8  : rutaB(18) = 1  : rutaB(19) = 12 : rutaB(20) = 21
    rutaB(21) = 28 : rutaB(22) = 25 : rutaB(23) = 18 : rutaB(24) = 29 : rutaB(25) = 20
    rutaB(26) = 9  : rutaB(27) = 2  : rutaB(28) = 11 : rutaB(29) = 22 : rutaB(30) = 19
Fend
```

---

## 7. Anexos y Evidencia Multimedia

- **Archivos del proyecto:** Adjuntos en la carpeta [`archivos/`](archivos/) de este repositorio ([`caballos.txt`](archivos/caballos.txt), evidencias fotográficas de la estación física y capturas del entorno EPSON RC+ 7.0).
- **Video de simulación e implementación física:** `[Insertar aquí enlace del video con la intro oficial de LabSIR]`
