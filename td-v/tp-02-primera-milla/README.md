# Logística de primera milla

Diseño de Algoritmos · TP 2 · Trabajo en equipo

## Contexto y objetivo

ThunderPack necesita asignar 1.100 vendedores a 310 depósitos. El desafío es reducir la distancia de transporte sin exceder la capacidad de los depósitos ni dejar vendedores sin cobertura.

## Solución desarrollada

El equipo desarrolló un simulador para comparar doce alternativas. La estrategia recomendada asigna a cada vendedor el depósito disponible de menor costo y luego intercambia pares de asignaciones cuando eso mejora el recorrido.

## Metodologías y tecnologías

**C++17 y Make.** Modelado matemático con restricciones de capacidad, algoritmos heurísticos, búsqueda local y comparación de costos y tiempos de cálculo.

**Competencias aplicadas** · Optimización de procesos, planificación logística y análisis de escenarios.

## Resultados y aprendizajes

El intercambio redujo el costo simulado de **788,20 a 730,40** y mantuvo la cobertura de todos los vendedores. La mejora del **7,33 %** se calculó al repetir la simulación con los valores sin redondear. El indicador representa el costo del modelo y no equivale a un ahorro monetario observado.

## Materiales y documentación

[Informe del equipo](materiales/informe.pdf) · [Código C++ de la entrega](https://github.com/IsaacSilva01/TP-2-TD-V/tree/31c06db86f9f2f8237b14c36ef0e2424718447f7/tp2/src) · [Resultados y reproducción](evidencia.md)

El cuadro del informe muestra valores enteros. La comparación detallada explica la diferencia de redondeo.

![Cuadro 3 del informe con costos y vendedores sin asignar para doce alternativas](materiales/costos.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
