# Autoservicio de supermercado con IA

TD VI · Inteligencia Artificial · TP 4 · Trabajo en equipo

¿Podría una caja de autoservicio reconocer productos parecidos mientras se desplazan frente a una cámara? El proyecto evaluó detección y seguimiento en video como primer paso para estudiar la viabilidad del servicio.

## Preparación y decisión de modelo

El equipo etiquetó **289 apariciones de productos en 103 imágenes**. Usamos 61 imágenes para entrenamiento, 22 para validación y 20 para prueba. Trabajamos con Python, Colab, Ultralytics y YOLO11n.

Se comparó el modelo sin adaptar con dos estrategias de entrenamiento. En validación, la extracción de características alcanzó 63,04 % de mAP@0,5 frente a 45,51 % del ajuste completo. Se eligió la primera estrategia para evaluar el conjunto de prueba.

## Qué ocurrió en prueba

| Indicador | Resultado |
| :--- | ---: |
| mAP@0,5 | 53,72 % |
| Productos identificados con umbral de confianza 0,25 | 41 de 81 |
| Precisión al umbral elegido | 46,6 % |
| Sensibilidad al umbral elegido | 50,6 % |

La mAP resume precisión a través de distintos umbrales de confianza bajo un criterio de solapamiento. Para una caja importa también qué pasa con el umbral elegido. En este ensayo quedaron **40 apariciones sin detectar**.

## Evidencia y límites

El informe, el notebook y las pruebas de seguimiento en video documentan el experimento. El tamaño reducido de la muestra y las omisiones limitan su uso para un cobro autónomo. El equipo no implementó transacciones ni evaluó la facturación.

## Del reconocimiento al cobro

![Ejemplo de detección de productos en la prueba del autoservicio](materiales/deteccion.png)

[Ver el informe del equipo y los ejemplos de detección](materiales/informe.pdf) · La figura 4 ilustra el riesgo de confundir productos al armar el ticket.

---

[Índice académico](../../README.md)
