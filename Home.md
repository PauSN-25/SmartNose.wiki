# Guía detallada instalación SmartNose

> 📌 **Nota sobre las versiones del código:**  
> Las instrucciones de instalación y configuración descritas en esta guía son válidas para **todas las versiones** de código incluidas en este repositorio. Sin embargo, la sección correspondiente a la **ejecución del prototipo** se centra específicamente en explicar la versión alojada en la carpeta `SmartNose.codes.3`, la cual implementa **comunicación inalámbrica Wi-Fi (sockets TCP)**, **perfiles térmicos** y **parada automática por estabilización de deriva**.

# 1. Configuración del entorno Arduino IDE

## 1.1. Instalar Arduino IDE
Descarga e instala la versión **Arduino IDE 2.3.4** desde la web oficial:  
🔗 [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)

Abre el programa una vez instalado.

---

## 1.2. Instalar soporte para placas ESP32

1. Abre **Archivo → Preferencias**  
2. En el campo **“Gestor de URLs Adicionales de Tarjetas”**, añade la siguiente línea (si hay otras, sepáralas con coma):

```text
[https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json)
```

3. Pulsa **OK** para guardar.
4. Ve a **Herramientas → Placa → Gestor de tarjetas...**  
5. En el buscador escribe **ESP32** y selecciona:

```text
Arduino ESP32 Boards by Arduino — versión 2.0.18
```

6. Una vez instalada, selecciona tu placa en:

```text
Herramientas → Placa → Arduino ESP32 Boards → Arduino Nano ESP32
```

---

## 1.3. Instalar las librerías necesarias

1. Abre el Gestor de Librerías:  
**Herramientas → Administrar bibliotecas...**
2. Busca e instala las siguientes librerías (con sus versiones recomendadas):

| **Librería**                | **Autor** | **Versión** |
|-----------------------------|------------|--------------|
| Adafruit Unified Sensor     | Adafruit   | 1.1.15       |
| Adafruit BME680 Library     | Adafruit   | 2.0.5        |

---

## 1.4. Verificar conexión del ESP32-S3

1. Conecta tu placa **ESP32-S3** al ordenador por USB (necesario únicamente para cargar el firmware).  
2. En **Herramientas → Puerto**, selecciona el puerto correspondiente  
(por ejemplo, `COM9` en Windows o `/dev/ttyUSB0` en Linux).  
3. En **Herramientas → Placa**, asegúrate de tener seleccionada:

```text
Arduino Nano ESP32
```

---

## 1.5. Comprobar instalación

Carga el siguiente **sketch de prueba** para confirmar que todo está correcto:

```cpp
void setup() {
  Serial.begin(115200);
  delay(2000); // Espera a que se abra el monitor serie
  Serial.println("ESP32 conectado correctamente");
}

void loop() {
  Serial.println("Estoy listo para trabajar");
  delay(1000);
}
```

1. Pulsa **Subir** y abre el **Monitor Serie**.
2. Si ves el mensaje `"Estoy listo para trabajar"`, la configuración está completa.
3. Si no aparece, comprueba:

- Las conexiones USB
- El botón **RESET** del ESP32
- Que la velocidad del monitor serie esté en **115200 baudios**

---

## 1.6. Cargar el código principal versión SmartNose.codes.3

1. Abre el archivo `SN1_Wifi.ino`.
2. Selecciona la placa **Arduino Nano ESP32**.
3. Haz clic en **Subir** para cargar el programa.

---
# 2. Configuración del Entorno Python

## 2.1. Instalación de Python

Descarga e instala la versión **Python 3.11** o superior desde la web oficial:  
🔗 [https://www.python.org/downloads/](https://www.python.org/downloads/)

Durante la instalación, marca la opción **"Add Python to PATH"** (Agregar Python al PATH).  
Una vez completado, abre **Python** o el **Símbolo del sistema (CMD)** para comprobar la instalación:

```bash
python --version
```

Debería mostrar una versión igual o superior a **3.11**.

---

## 2.2. Instalación de dependencias

En **Windows**, abre el **Símbolo del sistema (CMD)** o **PowerShell** y ejecuta el siguiente comando:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

*(Nota: Al realizarse la comunicación mediante sockets TCP estándar de Python (`socket`), ya no es necesario instalar `pyserial` para esta versión).*

Para verificar que se instalaron correctamente, ejecuta:

```bash
pip list
```

Deberías ver una lista similar a esta, con las librerías instaladas:

```text
matplotlib
numpy
openpyxl
scipy
pandas
seaborn
scikit-learn
```

---

## 2.3. Conexión Wi-Fi / TCP con el ESP32

A diferencia de versiones anteriores por cable USB, la comunicación entre el **ESP32-S3** y el script `SN1-WIFI-DERIVA.py` se realiza de forma inalámbrica mediante **Wi-Fi y sockets TCP**:

1. Al encenderse, el ESP32 crea su propio punto de acceso Wi-Fi (*Access Point*):
   * **SSID:** `Arduino_NANOESP32_SN1`
   * **Contraseña:** `Arduino_NANOESP32_SN1`
2. Conecta tu ordenador a esa red Wi-Fi antes de iniciar el script.
3. Abre el archivo `SN1-WIFI-DERIVA.py` y comprueba que la dirección IP y el puerto TCP coinciden con los definidos en el microcontrolador:

```python
# Configuración del dispositivo (Wi-Fi / TCP)
IP_ESP32 = "192.168.4.1"   # IP del punto de acceso del ESP32
PUERTO_TCP = 5000          # Puerto del servidor TCP
```

---

## 2.4. Edición del código Python

Para editar el código se recomienda usar **Visual Studio Code (VS Code)**, un entorno potente y gratuito.  
Descárgalo desde:  
🔗 [https://code.visualstudio.com/](https://code.visualstudio.com/)

Una vez instalado:

1. Abre Visual Studio Code.
2. Selecciona **Archivo → Abrir carpeta...** y elige la carpeta del proyecto SmartNose.
3. Abre el archivo `SN1-WIFI-DERIVA.py` para revisar o modificar los parámetros del ensayo o de estabilización.
4. Usa la terminal integrada (**Ctrl + `**) para ejecutar directamente el script.

---
# 3. Montaje del Hardware

## 3.1. Lista de materiales — Prototipo SmartNose

| **Categoría**           | **Componente**        | **Descripción** |
|--------------------------|-----------------------|-----------------|
| **Placa principal**      | ESP32-S3              | Microcontrolador principal con punto de acceso Wi-Fi |
| **Sensores**             | 3 × BME688            | Sensores ambientales (temperatura, humedad, presión y gases volátiles) |
| **Control de potencia**  | MOSFET LR7843         | Módulo para controlar la alimentación del ventilador mediante PWM |
| **Actuador**             | Ventilador DC 12 V    | Facilita la ventilación de la cámara |
| **Alimentación**         | Fuente DC 12 V        | Fuente externa de energía |
| **Conectividad**         | Cable USB-C           | Alimentación y programación del ESP32 |
| **Cableado**             | Jumpers macho–hembra  | Conexiones en la protoboard |
| **Plataforma de montaje**| Protoboard MB-small   | Montaje del circuito y conexiones temporales |

---

## 3.2. Diagrama de conexión

El diagrama muestra las conexiones de los tres sensores **BME688**, el **MOSFET LR7843**, y el **ventilador** controlado por la **ESP32**.

<img width="1000" height="700" alt="WhatsApp Image 2026-12-10 at 09 42 56" src="https://github.com/user-attachments/assets/f10af709-6fcf-481a-ad00-41fdbf76f9f9" />

---

## 3.3. Tabla de conexiones

### Conexión de pines — ESP32 ↔ Componentes

| Componente | Pin | Conectado a ESP32 | Descripción |
|---|---|---|---|
| **BME688 (×3)** | VCC | 3V3 | Alimentación del sensor |
| | GND | GND | Tierra común |
| | SCK | D13 | Reloj SPI compartido |
| | MOSI | D11 | Datos enviados desde el ESP32 |
| | MISO | D12 | Datos recibidos en el ESP32 |
| **BME688-A** | CS | D7 | Chip Select del sensor A |
| **BME688-B** | CS | D6 | Chip Select del sensor B |
| **BME688-C** | CS | D5 | Chip Select del sensor C |
| **MOSFET LR7843** | SIG | D2 | Control PWM del ventilador (25 kHz) |
| | VCC | VBUS | Alimentación 5 V del USB-C |
| | GND | GND | Tierra común |
| **Ventilador** | + | V+ (LR7843) | Positivo del ventilador |
| | − | V− (LR7843) | Negativo del ventilador |
| **Fuente 12 V DC** | + | VIN (LR7843) | Alimentación principal |
| | − | GND (LR7843) | Retorno / referencia común |

---

# 4. Ejecución del Prototipo

En esta versión (`SmartNose.codes.3`), el **ESP32-S3** crea su propia red Wi-Fi (modo *Access Point*) y se comunica con el ordenador mediante **sockets TCP**, eliminando la necesidad de mantener el cable USB conectado al PC durante los ensayos.

Para poner en funcionamiento el sistema **SmartNose - 1**:

1. **Sube el sketch** `SN1_Wifi.ino` al **ESP32** desde Arduino IDE y asegúrate de que la placa esté alimentada.
2. **Conecta tu ordenador a la red Wi-Fi** generada por el dispositivo:
   * **SSID:** `Arduino_NANOESP32_SN1`
   * **Contraseña:** `Arduino_NANOESP32_SN1`
3. **Ejecuta el archivo** `SN1-WIFI-DERIVA.py` con Python o desde la terminal integrada de VS Code.

---

## 4.1. Flujo de comunicación y ensayo

Al ejecutar el script, el programa se conectará automáticamente al servidor TCP del ESP32 en el puerto `5000` y mostrará en consola:

```text
📡 Conectando con ESP32 en 192.168.4.1:5000...
✅ Conexion TCP establecida.
🔄 Esperando conexion Wi-Fi con el ESP32 ...
✅ ESP32 listo.
```

A continuación, solicitará los metadatos generales del ensayo:

```text
========================================
   NUEVO ENSAYO SmartNose - 1
========================================
1. Nombre de la Carpeta: [ Directorio donde se agruparán los resultados dentro de la ruta del script. ]
2. Nombre del Ensayo: [ Identificador principal del experimento. ]
3. Usuario / Investigador: [ Nombre de la persona que realiza el ensayo. ]
```

El script cuenta con **dos fases predefinidas** (**Ventilación** y **Medición**). Solo necesitarás introducir la duración de cada fase y el nombre de la muestra:

```text
--- Configuración FASE 0: VENTILACIÓN ---
   Duración Ventilación (minutos): [ Tiempo máximo de purga con aire limpio. Ventilador al 100% y cámara abierta. ]

--- Configuración FASE 1: MEDICIÓN ---
   Nombre de la Muestra: [ Identificador de la muestra a evaluar (ej. AOVE_10ml). ]
   Duración Medición (minutos): [ Tiempo de exposición a la muestra. Ventilador al 0% y cámara cerrada. ]
```

Una vez configurados los parámetros, el script enviará la configuración por Wi-Fi/TCP y esperará confirmación manual (**ENTER**) para arrancar la primera fase:

```text
🚀 INICIANDO FASE: VENTILACION
✅ El ESP32 ha recibido la configuracion inicial.
🔴 FASE VENTILACIÓN: Asegúrate de que la CÁMARA y el OBTURADOR ESTÉN ABIERTOS.
👉 Presiona ENTER para arrancar fase VENTILACION... 
⏳ Midiendo en tiempo real... (Iniciado a las 10:15:30)
```

Al pulsar **ENTER**, se abrirá una ventana emergente con un **gráfico circular dinámico** que mostrará el progreso de la fase actual (en color turquesa para ventilación y verde para medición). Además, en cualquier momento puedes pulsar la tecla **`S`** en la consola para enviar una parada de emergencia (`STOP`) al ESP32.

---

## 4.2. Parada automática por estabilización de deriva (Fase de Ventilación)

Durante la **Fase 0 (Ventilación)**, el script monitoriza continuamente la resistencia de gas del **Paso 0 (200 °C)** de los tres sensores (**A, B y C**) empleando una ventana móvil de **120 segundos**:

* Cada segundo imprime en consola la tasa de deriva porcentual (`%/min`) de cada sensor y el tiempo acumulado en estado estable:
  ```text
  📊 Derivas (%/min) -> A:  -0.45 | B:   0.32 | C:  -0.18 | Estabilidad:  15/30.0s
  ```
* Si los tres sensores mantienen simultáneamente una deriva absoluta **inferior al 2.0 %/min** durante **30 segundos consecutivos**, el sistema da por estabilizada la línea base, emite tres pitidos y envía automáticamente la orden `STOP` por TCP para finalizar la ventilación antes del tiempo máximo programado.

---

## 4.3. Transición a medición y finalización

Al concluir la ventilación (ya sea por tiempo o por estabilización), el programa emite un aviso sonoro e indica las instrucciones para preparar la muestra:

```text
✅ Fase VENTILACION terminada por tiempo.

🚀 INICIANDO FASE: MEDICION
✅ El ESP32 ha recibido la configuracion inicial.

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
🛑 ¡ATENCIÓN! CIERRE EL OBTURADOR, INTRODUZCA MUESTRA 'AOVE_10ml' Y CIERRE LA CÁMARA.
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
👉 Presiona ENTER para arrancar fase MEDICION... 
⏳ Midiendo en tiempo real... (Iniciado a las 10:20:35)
```

Al finalizar el tiempo programado para la fase de medición, el ensayo concluye automáticamente, emite tres pitidos y guarda los datos:

```text
✅ Fase MEDICION terminada por tiempo.

✅ ENSAYO COMPLETO.
💾 Datos guardados en: [Ruta completa del archivo .csv generado]

========================================
   NUEVO ENSAYO SmartNose - 1
========================================
1. Nombre de la Carpeta: 
```

El programa entra en bucle permitiendo encadenar nuevos ensayos o salir en cualquier momento pulsando `Ctrl + C`. Si se pierde la conexión Wi-Fi/TCP durante la ejecución, el ESP32 detiene el ventilador por seguridad y el script intenta reconectarse automáticamente cada 5 segundos.

---

## 4.4. Archivos generados

Tras cada ensayo se crea un **único archivo** con formato `AAAA.MM.DD_HH.MM.SS_ENSAYO_MUESTRA.csv` dentro de la subcarpeta indicada al inicio, ubicada en el mismo directorio que el script `SN1-WIFI-DERIVA.py`.

| Tipo de archivo | Descripción |
|---|---|
| **CSV (Datos y Metadatos)** | Archivo unificado con encabezado de metadatos del ensayo (`# --- METADATA ENSAYO SN-1 ---`) y lecturas completas de los tres sensores: `Fase`, `Tiempo_Global_s`, `PWM`, `Paso`, `Temp_Objetivo`, `Temp_A/B/C`, `Hum_A/B/C`, `Pres_A/B/C` y `Gas_A/B/C`. |

*(Nota: Dentro del archivo CSV se incluye la marca de tiempo `# --- INICIO REAL FASE [NOMBRE]: HH:MM:SS ---` cada vez que se pulsa ENTER para iniciar físicamente una fase).*