# Predicción de géneros musicales

Inteligencia Artificial · TP 2 · Trabajo en equipo

## Contexto y objetivo

Una plataforma musical puede mostrar una etiqueta o sugerir tres géneros posibles. La decisión cambia la forma de evaluar qué tan útil es una predicción.

## Solución desarrollada

El equipo analizó atributos acústicos y comparó modelos con distintas selecciones de variables y pesos por género. Evaluó tanto la clasificación individual como el orden de las sugerencias.

## Metodologías y tecnologías

**Python, Random Forest, XGBoost y SHAP.** Validación cruzada e interpretación de variables. F1 macro da el mismo peso a cada género y MAP@3 valora que el acierto aparezca entre las primeras sugerencias.

**Competencias aplicadas** · Análisis exploratorio, clasificación y selección de métricas de producto.

## Resultados y aprendizajes

En validación, XGBoost con nueve variables logró el mayor **F1 macro de la comparación (0,7607)**. Al sugerir tres géneros, las dos variantes ponderadas empataron con **MAP@3 de 0,8626**. El modelo más simple mantuvo la calidad de las sugerencias a la precisión informada.

## Materiales y documentación

[Exploración de datos](materiales/01_EDA.ipynb) · [Modelos](materiales/02_Modelos.ipynb) · [Resultados y guía de lectura](evidencia.md)

Importancia de los atributos por género en el análisis con SHAP.

![Importancia de atributos por género según SHAP](materiales/variables.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
