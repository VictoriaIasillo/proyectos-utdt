# Predicción de abandono de clientes · Evidencia

## De la exploración a la evaluación

El notebook de entrega de TD VI, TP 1, compara los modelos sobre los mismos 1.409 registros de prueba. El análisis exploratorio inicial describía la base completa. Las métricas siguientes usan solo la partición de prueba.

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

## Reproducción en el entorno original

La entrega utiliza Jupyter con pandas, NumPy, Matplotlib, seaborn y scikit-learn. Con acceso al material de la cursada, colocar `telco.csv` junto al [notebook de entrega](materiales/abandono.ipynb), reiniciar el kernel y ejecutar las celdas en orden. La selección de variables usa particiones estratificadas con semilla 42. Las dos matrices impresas permiten comprobar los cálculos sin exponer registros individuales.

[Volver al caso](README.md) · [Índice académico](../../README.md)
