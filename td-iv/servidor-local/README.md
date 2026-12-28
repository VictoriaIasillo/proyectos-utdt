# Servidor local de archivos

TD IV · Redes de Computadoras · TP único · Trabajo en equipo

¿Cómo pasar un archivo de una computadora a un teléfono dentro de la misma red, sin configurar un servicio externo? El equipo convirtió la computadora en un servidor local con acceso mediante QR desde el navegador.

## Flujo y decisiones

1. Al iniciar el servidor se genera una clave temporal de seis caracteres. El QR permite llegar a la página de acceso.
2. Tras ingresar la clave, el usuario puede cargar o descargar archivos. El servidor limita los errores a tres por dirección IP durante esa sesión.
3. Al agotarse los intentos, esa dirección queda bloqueada hasta reiniciar el servidor. Al reiniciar se genera otra clave.

La implementación usa **Python, sockets TCP, HTTP y gzip**. El equipo observó el tráfico con Wireshark y comparó tamaños y tiempos de transferencia con y sin compresión.

## Cuándo conviene comprimir

| TXT pequeño | Tamaño transferido | Tiempo registrado |
| :--- | ---: | ---: |
| Sin compresión | 8.044 bytes | 0,0897 s |
| Con gzip | 346 bytes | 0,0455 s |

En ese archivo, gzip redujo tanto el tamaño como el tiempo. El beneficio varió según el formato. El control de acceso limita intentos en una red local y no cifra el tráfico HTTP.

## Evidencia de la versión entregada

Vistas reproducidas a partir de la interfaz de la versión B, con el campo de acceso vacío. Las mediciones proceden del informe del equipo.

![Pantalla de acceso con tres intentos disponibles](capturas/acceso.png)

![Aviso de bloqueo al agotar los intentos](capturas/bloqueo.png)

## El caso de un JPEG mediano

En la prueba con un JPEG mediano, el tamaño pasó de 188.654 a 186.137 bytes y el tiempo medido aumentó de 0,0548 a 0,1180 segundos. Para ese archivo, la reducción del volumen transferido no compensó el tiempo de procesamiento.

![Comparación de las transferencias de JPEG y PDF con y sin compresión en el informe](materiales/compresion.png)

---

[Índice académico](../../README.md)
