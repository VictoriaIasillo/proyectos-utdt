# Clasificación satelital con EuroSAT

TD VI · Inteligencia Artificial · TP 3 · Trabajo en equipo

El equipo buscó clasificar diez tipos de uso del suelo con imágenes satelitales RGB de EuroSAT. La pregunta de diseño fue cuánto tiempo adicional de entrenamiento justificaba una mejora de exactitud.

## Experimento

Con PyTorch y torchvision entrenamos una red convolucional propia y ajustamos una ResNet18 preentrenada. Seguimos curvas de aprendizaje, gradientes y matrices de confusión. Comparamos dos resoluciones de entrada para ResNet18.

| Modelo | Exactitud en prueba | Tiempo medio por época |
| :--- | ---: | ---: |
| Red propia | 91,70 % | 21,34 s |
| ResNet18 a 64 × 64 | 98,00 % | 32,44 s |
| ResNet18 a 224 × 224 | 98,44 % | 87,60 s |

## Lectura de los resultados

Subir la resolución aportó 0,44 puntos porcentuales y multiplicó por aproximadamente 2,7 el tiempo medio por época en el entorno del experimento. Para iterar con rapidez, la variante de 64 × 64 ofrece una alternativa cercana en exactitud.

La evidencia procede del notebook y del informe de entrega. El tiempo de entrenamiento no permite inferir la latencia de una predicción en producción.

## Evidencia de la entrega

![Métricas de clasificación y tiempos de los modelos en el informe de EuroSAT](materiales/resultados.png)

---

[Índice académico](../../README.md)
