# Predicción de géneros musicales

TD VI · Inteligencia Artificial · TP 2 · Trabajo en equipo

Clasificar una canción con una etiqueta y proponer tres géneros posibles son decisiones distintas. El equipo evaluó cómo cambiaba la elección del modelo según la experiencia de uso esperada en una competencia de Kaggle.

## Método

Trabajamos con atributos acústicos en Python. Comparamos Random Forest y XGBoost, validación cruzada, selección de variables y ponderación de clases. Usamos SHAP para explorar qué atributos influían en las predicciones.

**F1 macro** da el mismo peso a cada género y resume precisión y sensibilidad de la clasificación. **MAP@3** premia que la respuesta correcta aparezca lo más arriba posible entre tres sugerencias.

## Qué mostró la validación

| Alternativa XGBoost | Variables | F1 macro | MAP@3 |
| :--- | ---: | ---: | ---: |
| Sin ponderar | 15 | 0,7468 | 0,8568 |
| Con ponderación | 15 | 0,7576 | 0,8626 |
| Con ponderación y selección | 9 | 0,7607 | 0,8626 |

La alternativa de nueve variables logró el mayor F1 macro de esta comparación. Para tres sugerencias, las dos variantes ponderadas empataron al redondear a cuatro decimales.

## Resultado externo y aprendizaje

Terminamos en el **puesto 23** según recuerdo. Interpretamos el desempeño como una señal de posible sobreajuste. Para comprobarlo haría falta contrastar resultados comparables fuera de la muestra. La posición por sí sola no identifica la causa.

Los dos notebooks de exploración y modelado y la tabla de experimentos respaldan los valores de validación. No se conserva un puntaje verificable del envío de Kaggle. Para repetir el análisis con los datos de la competencia, ejecutar primero la exploración y luego el notebook de modelos, manteniendo las mismas particiones.

---

[Índice académico](../../README.md)
