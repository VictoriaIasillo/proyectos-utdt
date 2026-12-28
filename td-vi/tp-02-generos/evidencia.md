# Predicción de géneros musicales · Validación de modelos

## Qué mostró la validación

| Alternativa XGBoost | Variables | F1 macro | MAP@3 |
| :--- | ---: | ---: | ---: |
| Sin ponderar | 15 | 0,7468 | 0,8568 |
| Con ponderación | 15 | 0,7576 | 0,8626 |
| Con ponderación y selección | 9 | 0,7607 | 0,8626 |

La alternativa de nueve variables logró el mayor F1 macro de esta comparación. Para tres sugerencias, las dos variantes ponderadas empataron al redondear a cuatro decimales.

## Resultado externo y aprendizaje

El equipo consideró el posible sobreajuste como una hipótesis. Para evaluarla habría que comparar la validación local con el desempeño en datos externos bajo la misma métrica.

Los dos notebooks de exploración y modelado y la tabla de experimentos respaldan los valores de validación. No se conserva un puntaje verificable del envío de Kaggle. Para repetir el análisis con los datos de la competencia, ejecutar primero la exploración y luego el notebook de modelos, manteniendo las mismas particiones.

## Cómo consultar los notebooks

Las copias públicas conservan el código y el análisis escrito. Se quitaron los metadatos y las salidas de ejecución. Para reproducir el trabajo se requieren los datos de la competencia. Ubicar ambos notebooks junto a `train.csv`, `test.csv`, `sample_submission.csv` y la [tabla de experimentos previos](materiales/comparacion_experimentos.csv). Revisar primero la exploración y después los modelos.

La tabla documenta pruebas anteriores sobre registros repetidos. Sus puntajes públicos corresponden a esas pruebas y no acreditan el resultado del envío definitivo.

[Volver al caso](README.md) · [Índice académico](../../README.md)
