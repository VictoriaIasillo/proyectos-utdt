# Demora al iniciar una reproducción

Inferencia Estadística · TP 4 · Trabajo en equipo

La demora entre pulsar reproducir y ver el contenido puede afectar la experiencia de uso. El equipo comparó una nueva versión con el comportamiento histórico para buscar evidencia de un aumento de esa espera.

## Método

Estimamos la media y la varianza históricas. Aplicamos un contraste unilateral, revisamos la normalidad con Shapiro–Wilk y simulamos el procedimiento bajo la hipótesis de que el promedio no cambiaba.

## Resultados y decisión

La presentación grupal registra un valor p de **0,0247419**, inferior al nivel de 0,05. En 10.000 simulaciones bajo la hipótesis nula, el procedimiento dio un **4,96 % de falsos positivos**, cercano al 5 % previsto.

El contraste justifica investigar la demora. Para decidir sobre un lanzamiento también habría que valorar la magnitud del cambio en la unidad de tiempo del servicio y su efecto sobre el usuario. La evidencia disponible es la presentación, sin el script original.

## Evidencia de la entrega

![Contraste de hipótesis sobre el tiempo de reproducción](materiales/contraste.png)

---

[Índice académico](../../README.md)
