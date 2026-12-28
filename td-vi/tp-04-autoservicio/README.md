# Autoservicio de supermercado con IA

Inteligencia Artificial · TP 4 · Trabajo en equipo

## Contexto y objetivo

En una caja de autoservicio, omitir un producto o confundir dos envases cambia el importe del ticket. El proyecto evaluó si una cámara podía identificar los artículos y seguirlos en movimiento.

## Solución desarrollada

El equipo anotó 289 apariciones de productos en 103 imágenes y comparó un detector genérico con dos formas de adaptarlo al supermercado. Reservó 20 imágenes para evaluar la alternativa seleccionada.

## Metodologías y tecnologías

**Python, Google Colab, Ultralytics y YOLO11n.** Anotación de imágenes, extracción de características, ajuste completo del modelo y seguimiento en video.

**Competencias aplicadas** · Visión por computadora, diseño experimental y análisis de errores operativos.

## Resultados y aprendizajes

La extracción de características logró **63,04 % de mAP@0,5** en validación frente al **45,51 %** del ajuste completo. En prueba, el modelo seleccionado detectó **41 de 81 productos** con el umbral elegido. Las omisiones indican que conviene revisar el ticket antes de automatizar el cobro.

## Materiales y documentación

[Informe y ejemplos](materiales/informe.pdf) · [Notebook de autoservicio](materiales/autoservicio.ipynb) · [Métricas y alcance](evidencia.md)

La figura del informe ilustra cómo una confusión entre productos puede afectar el ticket.

![Ejemplo de detección de productos en la prueba del autoservicio](materiales/deteccion.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
