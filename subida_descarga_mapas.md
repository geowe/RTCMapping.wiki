# Añadir y descarga de mapas

## Añadir

Las opciones para añadir nuevos datos a nuestra sesión son dos:

1. Desde **Archivo**. El archivo será subido desde un equipo local
2. Desde **URL**. Los datos será añadidos desde una dirección de Internet (ej. un servidor web, GitHub, Drive, Dropbox)

![Diálogo subida de mapas](help/IMG/sube_mapa.PNG "Diálogo subida de mapas")

Para ambas opciones el archivo deberá estar en formato [GeoJSON](http://geojson.org/ "Info GeoJSON") y en [sistema de coordenadas WGS84](https://es.wikipedia.org/wiki/WGS84 "Info WGS84"). Estas dos propiedades pueden ser configuradas por la mayoría de los Sistemas de Información Geográfica o herramientas on-line de mapas como GeoWE.

3. Añadir capa de un servicio WMS
A partir de la versión 1.4.0 se permite la incorporación de otro mapa base, a partir de un servidor de mapas WMS. Aparececiendo una nueva pestaña WMS en el diálogo de añaidr mapas. Será tan sencillo como indicar la URL del servicio de mapas y el nombre de la capa, tal como se muestra en el _capabilities_ de dicho servicio.

![Diálogo carga WMS](help/IMG/rtcm-addWMS.png.PNG "Diálogo de carga WMS")

## Descarga

Comienza la descarga automática de los datos generados en formato GeoJSON WGS84.
 
![Datos RTCMapping](help/IMG/tabla_atributos.PNG "Datos RTCMapping")

![Datos GIS](help/IMG/datos_gis.PNG "Datos GIS")