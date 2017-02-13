# Welcome to the Micro-latch wiki!

# COMO INSTALAR:

En primer lugar tenemos que flasear el ESP8266 con la version firmware que adjunta el proyecto,
 ### ** ATENCION!!!** de otro modo puede no funcionar, esta version de NODEMCU esta compilada unica y exclusivamente para hacer andar a MICROLATCH.

## Esptool.py

Una utilidad basada en Python, de código abierto, independiente de la plataforma, para comunicarse con el cargador de arranque ROM en Espressif ESP8266. 

Fuente: https://github.com/espressif/esptool

Plataformas compatibles: OS X, Linux, Windows, cualquier cosa que ejecute Python

Ejecutar esptool.py  esptool.py --port <serial-port-of-ESP8266> write_flash -fm <mode> 0x00000 <nodemcu-firmware>.bin 

Ejecute el siguiente comando para flashearel binario incluido en el proyecto. 

### python esptool.py --port /dev/ttyUSB0  write_flash 0x00000 nodemcu-master-float.bin

