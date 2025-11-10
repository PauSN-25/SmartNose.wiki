# Guía detallada instalación SmartNose
# 1. Configuración del entorno Arduino IDE

## 1.1. Instalar Arduino IDE
Descarga e instala la versión **Arduino IDE 2.3.4** desde la web oficial:  
🔗 [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)

Abre el programa una vez instalado.

---

## 1.2. Instalar soporte para placas ESP32

1. Abre **Archivo → Preferencias**  
2. En el campo **“Gestor de URLs Adicionales de Tarjetas”**, añade la siguiente línea (si hay otras, sepáralas con coma):

```

[https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json)

```

3. Pulsa **OK** para guardar.
4. Ve a **Herramientas → Placa → Gestor de tarjetas...**  
5. En el buscador escribe **ESP32** y selecciona:

```

Arduino ESP32 Boards by Arduino — versión 2.0.18

```

6. Una vez instalada, selecciona tu placa en:

```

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

1. Conecta tu placa **ESP32-S3** al ordenador por USB.  
2. En **Herramientas → Puerto**, selecciona el puerto correspondiente  
(por ejemplo, `COM9` en Windows o `/dev/ttyUSB0` en Linux).  
3. En **Herramientas → Placa**, asegúrate de tener seleccionada:

```

Arduino Nano ESP32

````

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
````

1. Pulsa **Subir** y abre el **Monitor Serie**.
2. Si ves el mensaje `"Estoy listo para trabajar"`, la configuración está completa.
3. Si no aparece, comprueba:

   * Las conexiones USB
   * El botón **RESET** del ESP32
   * Que la velocidad del monitor serie esté en **115200 baudios**

---

## 1.6. Cargar el código principal

1. Abre el archivo `SN.ino`.
2. Selecciona la placa **Arduino Nano ESP32** y el puerto **COM/USB** correcto.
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
````

Debería mostrar una versión igual o superior a **3.11**.

---

## 2.2. Instalación de dependencias

En **Windows**, abre el **Símbolo del sistema (CMD)** o **PowerShell** y ejecuta el siguiente comando:

```bash
pip install pyserial matplotlib numpy scipy openpyxl
```

Esto instalará las librerías necesarias para la ejecución del proyecto **SmartNose**.

Para verificar que se instalaron correctamente, ejecuta:

```bash
pip list
```

Deberías ver una lista similar a esta, con las librerías instaladas:

```
matplotlib
numpy
openpyxl
pyserial
scipy
```

---

## 2.3. Conexión con el ESP32

Para poder ejecutar el script de Python (`SmartNose.py`), es necesario identificar el **puerto serial (COM)** donde está conectado el **ESP32**.

1. Conecta el ESP32 al ordenador mediante el cable USB-C.
2. Abre **Arduino IDE** y verifica en **Herramientas → Puerto** el número del puerto (por ejemplo, `COM9` o `/dev/ttyUSB0`).
3. Abre el archivo `SmartNose.py` con un editor de texto y busca la sección de configuración del puerto serial.
4. Sustituye el valor del puerto por el que corresponda en tu sistema.

Ejemplo en el código:

```python
# Configuración del puerto serial
SERIAL_PORT = "COM9"      # Cambiar por el puerto correcto
BAUD_RATE = 115200
```

---

## 2.4. Edición del código Python

Para editar el código se recomienda usar **Visual Studio Code (VS Code)**, un entorno potente y gratuito.
Descárgalo desde:
🔗 [https://code.visualstudio.com/](https://code.visualstudio.com/)

Una vez instalado:

1. Abre Visual Studio Code.
2. Selecciona **Archivo → Abrir carpeta...** y elige la carpeta del proyecto SmartNose.
3. Abre el archivo `SmartNose.py` para revisar o modificar el código.
4. Usa la terminal integrada (**Ctrl + `**) para ejecutar directamente código.

---
# 3. Montaje del Hardware

## 3.1. Lista de materiales — Prototipo SmartNose

| **Categoría**           | **Componente**        | **Descripción** |
|--------------------------|-----------------------|-----------------|
| **Placa principal**      | ESP32-S3              | Microcontrolador principal |
| **Sensores**             | 3 × BME688            | Sensores ambientales (temperatura, humedad, presión y gases volátiles) |
| **Control de potencia**  | MOSFET IRF520         | Módulo para controlar la alimentación del ventilador |
| **Actuador**             | Ventilador DC 12 V    | Facilita la ventilación de la cámara |
| **Alimentación**         | Fuente DC 12 V        | Fuente externa de energía |
| **Conectividad**         | Cable USB-C           | Comunicación y alimentación del ESP32 |
| **Cableado**             | Jumpers macho–hembra  | Conexiones en la protoboard |
| **Plataforma de montaje**| Protoboard MB-small   | Montaje del circuito y conexiones temporales |

---

## 3.2. Diagrama de conexión

El diagrama muestra las conexiones de los tres sensores **BME688**, el **MOSFET IRF520**, y el **ventilador** controlado por la **ESP32**.

<img width="908" height="580" alt="IMG_3401" src="https://github.com/user-attachments/assets/11d0d1f7-9f05-47a5-8ea4-b27dc2886d40" />



## 3.3. Tabla de conexiones

<h3>Conexión de pines — ESP32 ↔ Componentes</h3>

Componente | Pin | Conectado a ESP32 | Descripción
-- | -- | -- | --
BME688 (×3) | VCC | 3V3 | Alimentación del sensor
  | GND | GND | Tierra común
  | SCK | D12 | Reloj SPI compartido
  | MOSI | D11 | Datos enviados desde el ESP32
  | MISO | D10 | Datos recibidos en el ESP32
BME688-A | CS | D8 | Chip Select del sensor A
BME688-B | CS | D7 | Chip Select del sensor B
BME688-C | CS | D6 | Chip Select del sensor C
MOSFET IRF520 | SIG | D2 | Control del ventilador
  | VCC | VBUS | Alimentación 5 V del USB-C
  | GND | GND | Tierra común
Ventilador | + | V+ (MOSFET IRF520) | Positivo del ventilador
  | − | V− (MOSFET IRF520) | Negativo del ventilador
Fuente 12 V DC | + | VIN (MOSFET) | Alimentación principal
  | − | GND (MOSFET) | Retorno / referencia común

---


# 4. Ejecución del Prototipo

Una vez conectados los dispositivos e instalados correctamente todos los programas y librerías, sigue los siguientes pasos para poner en funcionamiento el sistema **SmartNose**:

1. **Sube el sketch** `SN.ino` al **ESP32** desde Arduino IDE.  
2. **Ejecuta el archivo** `SmartNose.py` con Python o desde la terminal con VS Code.

---

## 4.1. Flujo de comunicación

Al ejecutar el script, verás un flujo similar en la consola:

```

📂 Archivos se guardarán en: [Ruta del directorio del archivo SmartNose.py]
🔄 Esperando conexión con ESP32...
ESP32: READY
✅ ESP32 listo.

```

El programa pedirá los parámetros del ensayo antes de iniciar la medición.

```
Nombre del ensayo: [ Nombre con el que se guardarán los resultados de la medición. ]
Número de fases: [ Permite dividir la medición en distintas fases (por ejemplo, una para ventilación y otra para medición con muestra). ]
```

Parámetros de configuración de fases:

```

Configuración fase 1 (ID: F.1):
Muestra: [Introducir tipo de muestra que estará dentro de la cámara durante esta medición, por ejemplo: No/nada para la ventilación, o 10ml AOVE]
Cámara (a=abierta, c=cerrada): [Normalmente se selecciona abierta para las ventilaciones y cerrada para las mediciones con muestras]
Duración (minutos): [Introducir la duración en minutos de esta fase, permite números enteros y decimales, por ejemplo 0.5 para 30 segundos]
Velocidad ventilador (0-100): [Configuración de la velocidad del ventilador durante esta fase, 0% - 100%, 
Normalmente para ventilación 100% y para toma de medidas 0%, pero se puede experimentar con las fases y las velocidades, según el objetivo]
```
A continuación pide configuración de la siguientes fases hasta completar el número de fases que hemos determinado al principio.
Ejemplo de configuración de fase:
```
Configuración fase 2 (ID: F.2):
Muestra: AOVE 10ml
Cámara (a=abierta, c=cerrada): c
Duración (minutos): 10
Velocidad ventilador (0-100): 0


```

Una vez que se introduce la configuración de todas las fases, se recuerdan los parámetros de la fase que corresponde y queda a la espera de recibir ENTER para iniciar la medición, por ejemplo:

```

Configurando fase 1: F.1
Muestra: NO
Cámara: abierta
Duración (minutos): 10
Velocidad ventilador (%): 100
✅ Arduino listo para recibir configuración.
Presiona ENTER para iniciar la fase 'F.1'...
⏳ Medición en curso en fase 'F.1'... (pulsa S para STOP)

```

Al pulsar ENTER se abrirá una ventana con cuatro gráficas actualizadas cada 2 segundos, con las variables:

- Gas (kΩ)
- Humedad (%)
- Temperatura (°C)
- Presión (hPa)

Al terminar el tiempo de la fase mostrará:
```
✅ Fase 'F.1' finalizada
Presiona ENTER para continuar a la siguiente fase…
```
Al pulsar ENTER recordará la configuración de la siguiente fase y volverá a pedir ENTER para continuar con la medición
````
Configurando fase 2: F.2
Muestra: AOVE 10ml
Cámara: cerrada
Duración (minutos): 10.0
Velocidad ventilador (%): 0
✅ Arduino listo para recibir configuración.
Presiona ENTER para iniciar la fase 'F.2'...
⏳ Medición en curso en fase 'F.2'... (pulsa S para STOP)

````

Al finalizar todas las fases indicadas:

````

✅ Fase 'F.2' finalizada
📁 CSV final con suavizado guardado en: [Directorio del archivo]
📊 Excel guardado correctamente: [Directorio del archivo]
✅ Ensayo finalizado correctamente.
Ensayo finalizado. Puedes iniciar otro ensayo o presionar Ctrl+C para salir.

Nombre del ensayo:

````

El programa permite iniciar un nuevo ensayo o salir con `Ctrl + C`.

---

## 4.4. Archivos generados

Tras cada ensayo se crean dos archivos en el mismo directorio que el script `SmartNose.py`:

| Tipo de archivo | Descripción |
|:-----------------|:-------------|
| **CSV (Raw Data)** | Contiene los datos sin procesar registrados durante el ensayo. |
| **Excel (.xlsx)** | Archivo procesado con tres hojas: *Parámetros*, *Datos* y *Gráficas*. |

---

## 4.5. Contenido del archivo Excel

### **Hoja 1 — Parámetros**

| Campo | Descripción |
|:------|:-------------|
| Nombre del ensayo | Identificación del ensayo |
| Fecha de inicio | Fecha y hora de ejecución |
| Fases | Número de fases configuradas |
| Muestra | Descripción de la muestra |
| Cámara | Estado: abierta (a) o cerrada (c) |
| Duración (min) | Duración de cada fase |
| Ventilador (%) | Velocidad del ventilador por fase |

También incluye parámetros de ajuste calculados cuando solo hay **una fase**, y los parámetros estadísticos calculados:

| Variable | y₀ | A | k | R² | Media | Std | Var | Min | Max |
|:----------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Gas | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| Humedad | ... | ... | ... | ... | ... | ... | ... | ... |
| Temperatura | ... | ... | ... | ... | ... | ... | ... | ... |
| Presión | ... | ... | ... | ... | ... | ... | ... | ... |

---

### **Hoja 2 — Datos**

| Fase | Tiempo (s) | PWM | Temp_A (°C) | Temp_B (°C) | Temp_C (°C) | Hum_A (%) | Hum_B (%) | Hum_C (%) | Pres_A (hPa) | Pres_B (hPa) | Pres_C (hPa) | Gas_A (kΩ) | Gas_B (kΩ) | Gas_C (kΩ) | Hum_Media (%) | Gas_Media (kΩ) | Hum_Media_Suavizada (%) | Gas_Media_Suavizada (kΩ) |
|:------|:-----------|:----|:-------------|:-------------|:-------------|:------------|:------------|:------------|:---------------|:---------------|:---------------|:-------------|:-------------|:-------------|:----------------|:----------------|:-------------------------|:-------------------------|

---

### **Hoja 3 — Gráficas**

Contiene imágenes generadas automáticamente que muestran la evolución temporal de las variables:

- Gas, Humedad, Temperatura y Presión.  
- Medias suavizadas de los tres sensores.  
- Funciones de ajuste, si se calcularon.





