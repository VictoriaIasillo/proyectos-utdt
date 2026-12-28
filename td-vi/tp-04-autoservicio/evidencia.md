# Autoservicio de supermercado con IA · Evaluación en prueba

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

## Consulta del código

La copia del notebook conserva el análisis y el flujo de entrenamiento. Se retiraron salidas, metadatos y nombres personales. Las dos direcciones privadas del conjunto de datos se sustituyeron por variables de entorno. La ejecución completa requiere acceso autorizado al conjunto y a los archivos del experimento. Las fotografías de entrenamiento, los videos y los pesos quedan fuera de esta publicación.

[Volver al caso](README.md) · [Índice académico](../../README.md)
