# Predicción de abandono de clientes

Inteligencia Artificial · TP 1 · Trabajo en equipo

## Contexto y objetivo

Una empresa de telecomunicaciones evalúa ofrecer un descuento del 50 % durante tres meses. ¿Cómo identificar a los clientes con riesgo de baja sin extender la oferta a demasiadas personas que se quedarían de todos modos?

## Solución desarrollada

El equipo analizó 7.043 clientes y comparó dos modelos de clasificación. El segundo dio más peso a los casos de abandono al aumentar su presencia en los datos de entrenamiento. Para elegir entre ellos se estimó cuántas ofertas generaría cada modelo.

## Metodologías y tecnologías

**Python, pandas, NumPy, seaborn, Matplotlib y scikit-learn.** Análisis exploratorio, clasificación por vecinos cercanos (KNN), validación cruzada y comparación sobre el mismo conjunto de prueba.

**Competencias aplicadas** · Segmentación de clientes, aprendizaje automático y evaluación de estrategias de retención.

## Resultados y aprendizajes

La tasa de abandono fue del **47,4 %** entre los clientes con hasta un año de antigüedad y del **6,6 %** entre quienes llevaban de 61 a 72 meses. La diferencia sugiere investigar los primeros meses del servicio.

En la prueba, el segundo modelo detectó **74 bajas adicionales** y generó **150 falsas alarmas más**. Para decidir si conviene ampliar la campaña habría que conocer el costo de cada oferta y su efecto real sobre la retención. La comparación mide predicciones sobre datos históricos.

## Materiales y documentación

[Notebook de análisis y modelos](materiales/abandono.ipynb) · [Métricas y metodología](evidencia.md)

La copia pública conserva los gráficos y las métricas agregadas. Para ejecutar el análisis se necesita la base original.

| Antigüedad y abandono | Cargo mensual y abandono |
| :--- | :--- |
| ![Análisis de abandono por antigüedad](materiales/antiguedad.png) | ![Análisis del cargo mensual según permanencia](materiales/cargo.png) |

| KNN base | KNN con sobremuestreo |
| :--- | :--- |
| ![Matriz de confusión del modelo base con 199 bajas detectadas](materiales/base.png) | ![Matriz de confusión del modelo balanceado con 273 bajas detectadas](materiales/balanceado.png) |

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
