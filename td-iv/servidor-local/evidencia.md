# Servidor local de archivos · Pruebas de transferencia

## Cuándo conviene comprimir

| TXT pequeño | Tamaño transferido | Tiempo registrado |
| :--- | ---: | ---: |
| Sin compresión | 8.044 bytes | 0,0897 s |
| Con gzip | 346 bytes | 0,0455 s |

En ese archivo, gzip redujo tanto el tamaño como el tiempo. El beneficio varió según el formato. El control de acceso limita intentos en una red local y no cifra el tráfico HTTP.

## El caso de un JPEG mediano

En la prueba con un JPEG mediano, el tamaño pasó de 188.654 a 186.137 bytes y el tiempo medido aumentó de 0,0548 a 0,1180 segundos. Para ese archivo, la reducción del volumen transferido no compensó el tiempo de procesamiento.

![Comparación de las transferencias de JPEG y PDF con y sin compresión en el informe](materiales/compresion.png)

[Volver al caso](README.md) · [Índice académico](../../README.md)
