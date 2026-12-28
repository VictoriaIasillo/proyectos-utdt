# Demora al iniciar una reproducción

Inferencia Estadística · TP 4 · Trabajo en equipo

## Contexto y objetivo

Una nueva versión de un servicio de video podría aumentar la espera entre pulsar reproducir y ver el contenido. ¿Hay evidencia suficiente para investigar la demora?

## Solución desarrollada

El equipo comparó la espera con su referencia histórica y simuló qué ocurriría si el tiempo medio se mantuviera estable.

## Metodologías y tecnologías

**Contraste unilateral y prueba de Shapiro–Wilk.** Estimación de media y varianza, revisión de normalidad y simulación de falsos positivos.

**Competencias aplicadas** · Análisis de rendimiento, inferencia estadística y evaluación de cambios de producto.

## Resultados y aprendizajes

El valor p de **0,0247419** quedó por debajo del umbral de 0,05. En 10.000 simulaciones sin cambio real, la tasa de falsas alarmas fue del **4,96 %**. Antes de decidir sobre el lanzamiento convendría medir también cuánto aumenta la espera para el usuario.

## Materiales y documentación

Región de rechazo del contraste en la presentación del equipo.

![Contraste de hipótesis sobre el tiempo de reproducción](materiales/contraste.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
