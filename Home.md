# Introducción

Este proyecto consiste en el diseño e implementación de un sistema de medición del nivel de líquido en un tanque de agua utilizando **lógica Ladder**.  
El sistema se basa en tres sensores (B1, B2 y B3), cuya combinación de estados permite clasificar el nivel del tanque en diferentes categorías:  

- **Empty** (vacío)  
- **TooLow** (nivel demasiado bajo)  
- **Correct** (nivel adecuado)  
- **TooFull** (tanque lleno en exceso)  
- **Error** (combinaciones no válidas)  

El flujo de trabajo comenzó con la elaboración de la tabla de verdad, continuó con el diseño del diagrama Ladder a mano, la simulación en CODESYS, y posteriormente la migración a OpenPLC Editor. Finalmente, el proyecto fue llevado a una implementación práctica utilizando un esp32, donde pulsadores de 4 pines simularon los sensores y LEDs representaron cada estado del sistema.  

Con este proyecto se busca mostrar cómo un diseño lógico puede evolucionar desde lo teórico hasta su despliegue en hardware real, sirviendo como una introducción práctica al mundo de la automatización, control industrial e IoT.

# Justificación

La automatización de procesos industriales y de control es fundamental para garantizar eficiencia, seguridad y precisión en distintos contextos. En este proyecto se eligió trabajar con la medición del nivel de líquido en un tanque, ya que se trata de una problemática común en plantas de tratamiento de agua, procesos de manufactura, y sistemas de almacenamiento.

El diseño mediante lógica Ladder permite representar de forma clara y estructurada las condiciones necesarias para clasificar el estado del tanque según tres sensores. Este enfoque no solo facilita la comprensión del sistema, sino que también lo hace escalable a futuras mejoras.

La simulación inicial en CODESYS y la posterior migración a OpenPLC Editor justifican la intención de utilizar herramientas accesibles y ampliamente usadas en entornos de automatización. Finalmente, la implementación física con un esp32 demuestra que es posible llevar conceptos industriales al mundo académico y práctico de bajo costo, usando componentes simples como interruptores y LEDs.

De esta manera, el proyecto no solo sirve como ejercicio académico, sino también como una base didáctica para comprender cómo se integran teoría, simulación y práctica en el área de control industrial e IoT.

# Metodología

El desarrollo del proyecto siguió un flujo de trabajo ordenado que permitió avanzar desde la teoría hasta la práctica. Los pasos fueron los siguientes:

### Paso 1: Tablas de verdad
En primer lugar, se construyó la tabla de verdad del sistema, considerando las posibles combinaciones de los tres sensores (B1, B2 y B3).  
A partir de esta tabla se establecieron las cinco clases de salida: *Empty, TooLow, Correct, TooFull* y *Error*.  
<img width="571" height="293" alt="tabla-verdad" src="https://github.com/user-attachments/assets/faeb4de0-5db8-4a8a-a082-6cdc05bdc488" />


---

### Paso 2: Diagramas lógicos
Con la tabla definida, se elaboraron los diagramas lógicos que permiten visualizar las condiciones necesarias para activar cada salida.  
Este paso funcionó como puente entre el planteamiento teórico y la representación en lógica Ladder.  

<img width="513" height="325" alt="diagramas-logicos" src="https://github.com/user-attachments/assets/9ca36353-3d98-48cd-bb93-aa7c25cd1b16" />

---
### Paso 3: Diagrama Ladder
Posteriormente, se diseñó el diagrama Ladder a mano.  
Este esquema representó de manera clara las condiciones de entrada y salida que luego serían implementadas en software.  

<img width="415" height="314" alt="lógica ladder" src="https://github.com/user-attachments/assets/2eb0ca12-2d20-49cd-aa62-c0b9c7f833a1" />

---

### Paso 4: Simulación en CODESYS
El diagrama fue implementado en **CODESYS** para validar su funcionamiento.  
Durante esta etapa se asignaron las entradas (B1, B2, B3) y salidas (LEDs para cada estado), comprobando que la lógica cumpliera con la tabla de verdad.  

Video demostrativo codesys:
https://github.com/user-attachments/assets/35a479b1-8a37-4d92-b545-a8647627014e
---

### Paso 5: Implementación en OpenPLC + Físico
Finalmente, se migró el diseño a **OpenPLC Editor** para mayor compatibilidad y se desplegó en un **Arduino UNO R4 WiFi**.  
En lugar de sensores reales, se utilizaron **interruptores** que simularon las entradas, mientras que cada estado del sistema se representó con un **LED** de distinto color:  
- Blanco → Empty  
- Amarillo → TooLow  
- Verde → Correct  
- Azul → TooFull  
- Rojo → Error  

Para pasar de OpenPLC al esp32, se usó el siguiente mappeo de pines:
- %IX0.0 -> D17
- %IX0.1 -> D18
- %IX0.2 -> D19
- %QX0.0 -> D2
- %QX0.1 -> D4
- %QX0.2 -> D5
- %QX0.3 -> D12
- %QX0.4 -> D13

<img width="324" height="266" alt="openplcTANK" src="https://github.com/user-attachments/assets/76acde07-228b-44d6-87db-965a138b15b3" />
<img width="734" height="442" alt="pinsOpenPLC" src="https://github.com/user-attachments/assets/4a4f728e-0b7c-4ede-a060-517090914e3f" />

# Estándares de Ingeniería

El proyecto se apoyó en el estándar **IEC 61131-3**, que define los lenguajes de programación para controladores lógicos programables (PLC).  

###  IEC 61131-3
- Es un estándar internacional emitido por la International Electrotechnical Commission (IEC).  
- Establece los cinco lenguajes de programación principales para sistemas de automatización industrial:  
  1. Ladder Diagram (LD)  
  2. Function Block Diagram (FBD)  
  3. Instruction List (IL)  
  4. Structured Text (ST)  
  5. Sequential Function Chart (SFC)  
- Dentro de este proyecto se utilizó **Ladder Diagram (LD)**, ya que es ampliamente empleado en la industria por su similitud con los diagramas de relés eléctricos tradicionales, lo que facilita la interpretación y la transición hacia sistemas físicos reales.  

###  Relevancia en el proyecto
- Permite que el diseño sea compatible con diferentes plataformas de simulación y hardware (CODESYS, OpenPLC, Arduino).  
- Garantiza que la lógica implementada siga un modelo reconocido internacionalmente, lo que facilita la documentación, la estandarización y la futura escalabilidad del sistema hacia sensores reales y entornos industriales.  
