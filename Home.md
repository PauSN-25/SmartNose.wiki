# Guía detallada instalación SmartNose

> 📌 **Nota sobre las versiones del código:** > Las instrucciones de instalación y configuración descritas en esta guía son válidas para **todas las versiones** de código incluidas en este repositorio. Sin embargo, la sección correspondiente a la **ejecución del prototipo** se centra específicamente en explicar la versión alojada en la carpeta `SmartNose.codes.2`, la cual implementa la configuración de los sensores mediante **perfiles térmicos**.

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

1. Abre el archivo `SN_HP.ino`.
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
pip install pyserial pandas numpy matplotlib seaborn scikit-learn openpyxl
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
pandas
seaborn
scikit-learn
```

---

## 2.3. Conexión con el ESP32

Para poder ejecutar el script de Python (`SN_Python_Adq_HP.py`), es necesario identificar el **puerto serial (COM)** donde está conectado el **ESP32**.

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

1. **Sube el sketch** `SN_HP.ino` al **ESP32** desde Arduino IDE.  
2. **Ejecuta el archivo** `SN_Python_Adq_HP.py` con Python o desde la terminal con VS Code.

---

## 4.1. Flujo de comunicación

Al ejecutar el script, verás un flujo similar en la consola:

```

🔌 Conectando a COM9...
🔄 Esperando conexión con Arduino ...
✅ Arduino listo.

```

<html>
<body>
<!--StartFragment--><html><head></head><body><p data-path-to-node="3" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">El programa pedirá los parámetros generales del ensayo y la configuración de las fases antes de iniciar la medición.</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c3392757462="" class="ng-tns-c3392757462-291 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c3392757462="" class="code-block ng-tns-c3392757462-291 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="code-block-decoration header-formatted gds-title-s ng-tns-c3392757462-291 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-291" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Plaintext</span><div _ngcontent-ng-c3392757462="" class="buttons ng-tns-c3392757462-291 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c3392757462="" aria-label="Copiar código" mat-icon-button="" mattooltip="Copiar código" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c3392757462-291 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c3392757462="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c3392757462="" class="formatted-code-block-internal-container ng-tns-c3392757462-291" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="animated-opacity ng-tns-c3392757462-291" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-291" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c3392757462="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3392757462-291" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">========================================
   NUEVO ENSAYO DE ADQUISICIÓN
========================================
1. Nombre de la Carpeta: [ Directorio donde se agruparán los resultados dentro de la ruta del script. ]
2. Nombre del Ensayo: [ Identificador principal del experimento. ]
3. Usuario / Investigador: [ Nombre de la persona que realiza el ensayo. ]
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p data-path-to-node="5" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">A diferencia de versiones anteriores, este script tiene <b data-path-to-node="5" data-index-in-node="56" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">dos fases predefinidas</b> (Ventilación y Medición). Solo necesitarás introducir los tiempos y el nombre de la muestra:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c3392757462="" class="ng-tns-c3392757462-292 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c3392757462="" class="code-block ng-tns-c3392757462-292 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="code-block-decoration header-formatted gds-title-s ng-tns-c3392757462-292 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-292" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Plaintext</span><div _ngcontent-ng-c3392757462="" class="buttons ng-tns-c3392757462-292 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c3392757462="" aria-label="Copiar código" mat-icon-button="" mattooltip="Copiar código" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c3392757462-292 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c3392757462="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c3392757462="" class="formatted-code-block-internal-container ng-tns-c3392757462-292" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="animated-opacity ng-tns-c3392757462-292" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-292" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c3392757462="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3392757462-292" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">--- Configuración FASE 0: VENTILACIÓN ---
   Duración Ventilación (minutos): [ Tiempo de purga con aire limpio. El ventilador se fija al 100% y la cámara debe estar abierta. Permite decimales. ]

--- Configuración FASE 1: MEDICIÓN ---
   Nombre de la Muestra: [ Identificador de la muestra que se va a evaluar (ej. AOVE_10ml). ]
   Duración Medición (minutos): [ Tiempo de exposición de los sensores a la muestra. El ventilador se apaga (0%) y la cámara debe estar cerrada. ]
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p data-path-to-node="7" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Una vez introducida la configuración, el programa se conecta con el microcontrolador y queda a la espera de confirmación física (presionar ENTER) para iniciar la primera fase:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c3392757462="" class="ng-tns-c3392757462-293 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c3392757462="" class="code-block ng-tns-c3392757462-293 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="code-block-decoration header-formatted gds-title-s ng-tns-c3392757462-293 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-293" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Plaintext</span><div _ngcontent-ng-c3392757462="" class="buttons ng-tns-c3392757462-293 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c3392757462="" aria-label="Copiar código" mat-icon-button="" mattooltip="Copiar código" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c3392757462-293 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c3392757462="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c3392757462="" class="formatted-code-block-internal-container ng-tns-c3392757462-293" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="animated-opacity ng-tns-c3392757462-293" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-293" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c3392757462="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3392757462-293" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🚀 INICIANDO FASE: VENTILACION
✅ Arduino ha recibido configuración inicial.
🔴 FASE VENTILACIÓN: Asegúrate de que la CÁMARA y el OBTURADOR ESTÉN ABIERTOS.
👉 Presiona ENTER para arrancar fase VENTILACION... 
⏳ Midiendo... (Iniciado a las 10:15:30) - Pulsa 'S' para parar emergencia
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p data-path-to-node="9" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Al pulsar ENTER, se abrirá una ventana emergente con un <b data-path-to-node="9" data-index-in-node="56" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">gráfico circular dinámico</b> (reloj de progreso) que se actualizará mostrando el tiempo transcurrido y restante de la fase actual (en color azul para ventilación y naranja/amarillo para medición).</p><p data-path-to-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Al terminar el tiempo de la fase de ventilación, el programa emitirá un aviso sonoro e indicará por pantalla las instrucciones exactas para introducir la muestra:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c3392757462="" class="ng-tns-c3392757462-294 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c3392757462="" class="code-block ng-tns-c3392757462-294 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="code-block-decoration header-formatted gds-title-s ng-tns-c3392757462-294 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-294" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Plaintext</span><div _ngcontent-ng-c3392757462="" class="buttons ng-tns-c3392757462-294 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c3392757462="" aria-label="Copiar código" mat-icon-button="" mattooltip="Copiar código" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c3392757462-294 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c3392757462="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c3392757462="" class="formatted-code-block-internal-container ng-tns-c3392757462-294" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="animated-opacity ng-tns-c3392757462-294" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-294" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c3392757462="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3392757462-294" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">✅ Fase VENTILACION terminada por tiempo.

🚀 INICIANDO FASE: MEDICION
✅ Arduino ha recibido configuración inicial.

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
🛑 ¡ATENCIÓN! CIERRE EL OBTURADOR, INTRODUZCA MUESTRA 'AOVE_10ml' Y CIERRE LA CÁMARA.
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
👉 Presiona ENTER para arrancar fase MEDICION... 
⏳ Midiendo... (Iniciado a las 10:20:35) - Pulsa 'S' para parar emergencia
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p data-path-to-node="12" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Al finalizar el tiempo programado para la fase de medición, el ensayo concluye automáticamente, emite tres pitidos y guarda los datos:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c3392757462="" class="ng-tns-c3392757462-295 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c3392757462="" class="code-block ng-tns-c3392757462-295 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="code-block-decoration header-formatted gds-title-s ng-tns-c3392757462-295 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-295" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Plaintext</span><div _ngcontent-ng-c3392757462="" class="buttons ng-tns-c3392757462-295 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c3392757462="" aria-label="Copiar código" mat-icon-button="" mattooltip="Copiar código" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c3392757462-295 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_a9ab998cdbb43109&quot;,&quot;c_5ab8ac82b2183dbe&quot;,null,&quot;rc_006f53efd8eaa068&quot;,null,null,&quot;es&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c3392757462="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c3392757462="" class="formatted-code-block-internal-container ng-tns-c3392757462-295" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3392757462="" class="animated-opacity ng-tns-c3392757462-295" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c3392757462="" class="ng-tns-c3392757462-295" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c3392757462="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3392757462-295" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">✅ Fase MEDICION terminada por tiempo.

✅ ENSAYO COMPLETO.
💾 Datos guardados en: [Ruta completa del archivo .csv generado]

========================================
   NUEVO ENSAYO DE ADQUISICIÓN
========================================
1. Nombre de la Carpeta: 
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p data-path-to-node="14" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">El programa entra en bucle permitiendo iniciar un nuevo ensayo de forma continua, o salir en cualquier momento presionando <code data-path-to-node="14" data-index-in-node="123" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Ctrl + C</code>.</p><hr data-path-to-node="15" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="16" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">4.4. Archivos generados</h2><p data-path-to-node="17" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Tras cada ensayo se crea un <b data-path-to-node="17" data-index-in-node="28" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">único archivo</b> dentro de la subcarpeta que indicaste al inicio, la cual se genera en el mismo directorio que el script <code data-path-to-node="17" data-index-in-node="146" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">SN_Python_Adq_HP.py</code>.</p>
Tipo de archivo | Descripción
-- | --
CSV (Datos y Metadatos) | Archivo unificado que contiene un encabezado detallado con los parámetros del ensayo y todas las lecturas de los sensores para ambas fases.

<p data-path-to-node="29" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><i data-path-to-node="29" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">(Nota: Dentro del archivo CSV, se incluye una marca de tiempo adicional <code data-path-to-node="29" data-index-in-node="72" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># --- INICIO REAL FASE [NOMBRE]: HH:MM:SS ---</code> cada vez que el usuario presiona ENTER para iniciar físicamente una lectura).</i></p></body></html><!--EndFragment-->
</body>
</html>