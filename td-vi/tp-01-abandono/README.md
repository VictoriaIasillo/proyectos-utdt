# Predicción de abandono de clientes

TD VI · Inteligencia Artificial · TP 1 · Trabajo en equipo

Una empresa de telecomunicaciones evalúa ofrecer un **50 % de descuento durante tres meses** a clientes con riesgo de baja. Si contacta a demasiadas personas, puede subsidiar a quienes se iban a quedar. Si es demasiado selectiva, pierde oportunidades de retención.

## Mi aporte

Hice todo el **análisis exploratorio de datos (EDA)**. Definí el orden de las etapas de machine learning, organicé la estructura del código y revisé que el flujo fuera metodológicamente consistente. El entrenamiento, la comparación de resultados y las conclusiones se presentan como trabajo del equipo.

## Qué reveló el análisis

En el conjunto de 7.043 clientes, el 26,5 % había abandonado el servicio. Entre quienes tenían hasta 12 meses de antigüedad, la proporción era del **47,4 %**. Entre quienes llevaban de 61 a 72 meses, era del **6,6 %**. La diferencia describe a estos grupos y por sí sola no explica el motivo de la baja.

La distribución desigual de clases importaba para decidir cómo evaluar el modelo. Predecir que todos se quedarían acertaba en el 73,46 % de los casos de prueba y dejaba sin detectar todas las bajas.

## Cómo organizamos el análisis

1. Exploramos antigüedad, cargos, contrato y servicios. Revisamos tipos de datos y montos almacenados como texto.
2. Separamos entrenamiento, validación y prueba en proporciones de 60 %, 20 % y 20 %. Para definir combinaciones de variables a partir del abandono usamos solo entrenamiento.
3. Comparamos representaciones y selección de variables con validación cruzada estratificada de cinco particiones. Ajustamos las transformaciones dentro del proceso de entrenamiento para evitar transferir información de evaluación.
4. Comparamos dos modelos de cinco vecinos cercanos (KNN) con las mismas 13 variables. El segundo aumentó la representación de la clase minoritaria en los datos de entrenamiento.

**Herramientas** · Python, pandas, NumPy, Matplotlib, seaborn y scikit-learn.

## Qué cambia para la campaña

| Indicador en prueba | KNN base | KNN con sobremuestreo |
| :--- | ---: | ---: |
| Bajas detectadas de 374 | 199 | 273 |
| Falsas alarmas | 168 | 318 |
| Sensibilidad | 53,21 % | 72,99 % |
| Precisión de las alertas | 54,22 % | 46,19 % |

Si cada alerta generara una oferta, el segundo modelo implicaría **224 ofertas adicionales** en esta muestra. El saldo es de 74 bajas detectadas más y 150 falsas alarmas más. La decisión depende del costo del descuento y de cuántas bajas evitaría realmente la intervención.

## Límites

El descuento era un supuesto de la consigna. No hubo campaña ni medición de retención incremental. En un segundo análisis se clasificó a clientes según tuvieran soporte técnico contratado. Ese dato describe el estado actual y no permite estimar compras futuras por sí solo.

[Ver matrices de confusión, cálculos y guía de reproducción](evidencia.md)

---

[Índice académico](../../README.md)
