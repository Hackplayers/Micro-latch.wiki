# Welcome to the Micro-latch wiki!
![](https://4.bp.blogspot.com/-s6ZtHRRiD_4/WJMDVX2qJsI/AAAAAAAAC3c/MKID0uEQdUUsyDIfjuTYGteEPnSuxLVUACLcB/s1600/micro-latch.jpeg)
# COMO INSTALAR:

En primer lugar tenemos que flasear el ESP8266 con la version firmware que adjunta el proyecto,
###** ATENCION!!!**
 de otro modo puede no funcionar, esta version de NODEMCU esta compilada unica y exclusivamente para hacer andar a MICROLATCH.

## Esptool.py
Source: https://github.com/espressif/esptool

Una utilidad basada en Python, de código abierto, independiente de la plataforma, para comunicarse con el cargador de arranque ROM en Espressif ESP8266. 
![](http://fotos.subefotos.com/9ff1cd3c3d8607ed13fcb3a24f07a7ebo.png)
![](https://techtutorialsx.files.wordpress.com/2016/02/esp01.png?w=419&h=232)

Plataformas compatibles: OS X, Linux, Windows, cualquier cosa que ejecute Python

Ejecutar esptool.py  esptool.py --port <serial-port-of-ESP8266> write_flash -fm <mode> 0x00000 <nodemcu-firmware>.bin 

Ejecute el siguiente comando para flashearel binario incluido en el proyecto. 

### python esptool.py --port /dev/ttyUSB0  write_flash 0x00000 nodemcu012507master13m.bin

## CONFIGURACION WIFI:
Una vez descargado los archivos del proyecto editaremos el archivo gifi.lua cambiando los parametros de nuestra red.


    station_cfg.ssid="NUESTRO ESSID"
    station_cfg.pwd="NUESTRO PASSWORD"
    wifi.sta.setip({ip="192.168.1.149",netmask="255.255.255.0",gateway="192.168.1.1"}) --NUESTRA CONFIGURACION IP
   
## SUBIDA DE ARCHIVOS:

AHORA  subiremos los archivos, init.lua , estado.lua , gifi.lua , main.lua , pareado.lua, preparadata.lua ,servidor.lua, a nuestro dispositgivo con la ayuda de ESPlorer
![](http://fotos.subefotos.com/607943b418177a7bef20928807419be8o.png)

Para arrancar ESPlorer dirigete a su carpeta y teclea java -jar ESPlorer.jar
para subir archivos pulse upload
una vez subidos reinicie el dispositivo.

Source: https://github.com/4refr0nt/ESPlorer

Supported platforms: OS X, Linux, Windows, anything that runs Java

## PAREADO

Dirijase a la pagina de latch [LATCH](https://latch.elevenpaths.com/www/) abrase una cuenta de desarrollador , de de alta una nueva App y descarge la APP de LATCH en su smartphone y dispongase a parear la app creada.
![](https://4.bp.blogspot.com/-OMYOqyra7UQ/WKJaq0ndTLI/AAAAAAAAC6E/3wJ0nnOLfNY92gNoTXbWNscOE29mesLbQCLcB/s1600/use.png)

Una vez pareado el ESP8266-01 DIVIERTASE!!!!

[video pareado](https://www.youtube.com/watch?v=jRPnyPBGrbk)

[video control led](https://www.youtube.com/watch?v=_D8ihMxYxbE)

[video control rele](https://www.youtube.com/watch?v=KuHQX6tyqis&t=27s)

MAS INFO:http://www.hackplayers.com/search/?q=micro-latch
