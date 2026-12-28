# Clasificación satelital con EuroSAT

Inteligencia Artificial · TP 3 · Trabajo en equipo

## Contexto y objetivo

¿Cuánto tiempo adicional de entrenamiento conviene invertir para mejorar la clasificación de diez usos del suelo en imágenes satelitales?

## Solución desarrollada

El equipo comparó una red propia con una red preentrenada y evaluó el efecto de aumentar la resolución de entrada.

## Metodologías y tecnologías

**PyTorch, torchvision y ResNet18.** Aprendizaje por transferencia, análisis de curvas de entrenamiento y matrices de confusión.

**Competencias aplicadas** · Visión por computadora, evaluación de modelos y gestión de recursos de cómputo.

## Resultados y aprendizajes

ResNet18 obtuvo **98,00 %** de exactitud a 64 × 64 y **98,44 %** a 224 × 224. La mayor resolución multiplicó por 2,7 el tiempo medio de entrenamiento por época para ganar 0,44 puntos porcentuales. La resolución menor facilita probar cambios con rapidez.

## Materiales y documentación

| Modelo | Exactitud en prueba | Tiempo medio por época |
| :--- | ---: | ---: |
| Red propia | 91,70 % | 21,34 s |
| ResNet18 a 64 × 64 | 98,00 % | 32,44 s |
| ResNet18 a 224 × 224 | 98,44 % | 87,60 s |

Comparación incluida en el informe de EuroSAT.

![Métricas de clasificación y tiempos de los modelos en el informe de EuroSAT](materiales/resultados.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
