# Predicción de abandono de clientes · Evidencia

## De la exploración a la evaluación

El notebook de entrega de Inteligencia Artificial, TP 1, compara los modelos sobre los mismos 1.409 registros de prueba. El análisis exploratorio inicial describía la base completa. Las métricas siguientes usan solo la partición de prueba.

| Estado observado | Base, sin alerta | Base, alerta | Con sobremuestreo, sin alerta | Con sobremuestreo, alerta |
| :--- | ---: | ---: | ---: | ---: |
| Continuó | 867 | 168 | 717 | 318 |
| Abandonó | 175 | 199 | 101 | 273 |

| Métrica | Base | Con sobremuestreo |
| :--- | ---: | ---: |
| Exactitud | 75,66 % | 70,26 % |
| Precisión | 54,22 % | 46,19 % |
| Sensibilidad | 53,21 % | 72,99 % |
| F1 | 0,5371 | 0,5658 |
| Exactitud balanceada | 68,49 % | 71,14 % |

## Cómo comprobar la comparación

- Se marcarían 367 clientes con el modelo base y 591 con sobremuestreo. La diferencia es de 224 alertas.
- El saldo de detecciones correctas es `273 − 199 = 74`. La variación de falsas alarmas es `318 − 168 = 150`.
- La sensibilidad divide las detecciones correctas por las 374 bajas observadas. La precisión las divide por el total de alertas de cada modelo.

Los cambios son diferencias de recuentos. Para saber exactamente qué personas cambiaron de clasificación harían falta las predicciones emparejadas. Para estimar rentabilidad harían falta además el costo de cada oferta y una medición del efecto del descuento.

## Cómo organizamos el análisis

1. Exploramos antigüedad, cargos, contrato y servicios. Revisamos tipos de datos y montos almacenados como texto.
2. Separamos entrenamiento, validación y prueba en proporciones de 60 %, 20 % y 20 %. Para definir combinaciones de variables a partir del abandono usamos solo entrenamiento.
3. Comparamos representaciones y selección de variables con validación cruzada estratificada de cinco particiones. Ajustamos las transformaciones dentro del proceso de entrenamiento para evitar transferir información de evaluación.
4. Comparamos dos modelos de cinco vecinos cercanos (KNN) con las mismas 13 variables. El segundo aumentó la representación de la clase minoritaria en los datos de entrenamiento.

## Qué cambia para la campaña

| Indicador en prueba | KNN base | KNN con sobremuestreo |
| :--- | ---: | ---: |
| Bajas detectadas de 374 | 199 | 273 |
| Falsas alarmas | 168 | 318 |
| Sensibilidad | 53,21 % | 72,99 % |
| Precisión de las alertas | 54,22 % | 46,19 % |

Si cada alerta generara una oferta, el segundo modelo implicaría **224 ofertas adicionales** en esta muestra. El saldo es de 74 bajas detectadas más y 150 falsas alarmas más. La decisión depende del costo del descuento y de cuántas bajas evitaría realmente la intervención.

| KNN base | KNN con sobremuestreo |
| :--- | :--- |
| ![Matriz de confusión del modelo base con 199 bajas detectadas](materiales/base.png) | ![Matriz de confusión del modelo balanceado con 273 bajas detectadas](materiales/balanceado.png) |

## Límites

El descuento era un supuesto de la consigna. No hubo campaña ni medición de retención incremental. En un segundo análisis se clasificó a clientes según tuvieran soporte técnico contratado. Ese dato describe el estado actual y no permite estimar compras futuras por sí solo.

## Reproducción en el entorno original

La entrega utiliza Jupyter con pandas, NumPy, Matplotlib, seaborn y scikit-learn. Con acceso al material de la cursada, colocar `telco.csv` junto al [notebook de entrega](materiales/abandono.ipynb), reiniciar el kernel y ejecutar las celdas en orden. La selección de variables usa particiones estratificadas con semilla 42. Las dos matrices impresas permiten comprobar los cálculos sin exponer registros individuales.

[Volver al caso](README.md) · [Índice académico](../../README.md)
