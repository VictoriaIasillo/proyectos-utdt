# Logística de primera milla · Evidencia

## Escenario de primera milla

Síntesis del cuadro 3 del informe grupal. La columna de costo representa el objetivo del modelo. Un valor menor es mejor para igual cobertura.

| Método | Costo | Vendedores sin asignar |
| :--- | ---: | ---: |
| H1 | 788 | 0 |
| H2 | 1.770 | 0 |
| Greedy aleatorizado, k = 77 | 5.867 | 0 |
| Greedy aleatorizado, k = 155 | 8.853 | 0 |
| Greedy aleatorizado, k = 310 | 10.514 | 0 |
| **H1 + Swap** | **730** | **0** |
| H2 + Swap | 1.251 | 0 |
| H1 + Relocate | 788 | 0 |
| H2 + Relocate | 757 | 0 |
| GRASP, k = 77 | 742 | 0 |
| GRASP, k = 155 | 762 | 0 |
| GRASP, k = 310 | 767 | 0 |

El informe muestra cifras enteras. Al volver a compilar la entrega y repetir H1 y H1 + Swap en una copia aislada, se obtuvieron **788,20 y 730,40**, respectivamente, con cero vendedores sin asignar. La reducción calculada con esos valores es `(788,20 − 730,40) / 788,20 × 100 = 7,33 %`. El 7,36 % que se obtiene de la tabla redondeada refleja la diferencia de precisión.

## El tiempo también condiciona la decisión

En esta instancia, la configuración de 500 iteraciones de GRASP no terminó. El informe registra cerca de 40 segundos para una sola iteración. El mejor resultado registrado de GRASP quedó 12 unidades por encima de H1 + Swap. La comparación refleja el presupuesto de ejecución disponible.

## Cómo explorar el simulador del equipo

La [versión de entrega del código del equipo](https://github.com/IsaacSilva01/TP-2-TD-V/tree/31c06db86f9f2f8237b14c36ef0e2424718447f7/tp2/src) requiere Make y un compilador compatible con C++17. En una copia de trabajo de esa revisión, desde la raíz del repositorio del equipo, compilar y abrir el menú.

```bash
cd tp2/src
mkdir -p respuestas
make -B
./gap_simulator
```

Elegir la instancia 28 (`real1100x310`). Seleccionar 1 y luego 1 para H1. Guardar el resultado con un nombre nuevo. En el menú principal, seleccionar 2, luego 1 como heurística inicial y 2 para Swap. Guardar con otro nombre y salir con 0. Comparar el costo y la cantidad de vendedores sin asignar antes y después. La variante aleatoria puede producir valores distintos entre corridas.

## Cómo comparamos las alternativas

Modelamos el problema como una **asignación generalizada con restricciones de capacidad**. Usamos C++17 y Make para construir un simulador y comparar instancias de referencia con el escenario de ThunderPack.

- **H1** recorre vendedores y elige para cada uno el depósito factible de menor costo. **H2** recorre depósitos y considera cuántas alternativas tiene cada vendedor.
- **Swap** intercambia dos asignaciones. **Relocate** mueve un vendedor a otro depósito. Ambos respetan las capacidades.
- **GRASP** explora distintas soluciones iniciales con un componente aleatorio y luego las mejora mediante búsqueda local.

En escenarios con capacidad más ajustada, la cobertura puede cambiar el orden de preferencia de las alternativas. El mejor costo observado no garantiza un óptimo global.

[Volver al caso](README.md) · [Índice académico](../../README.md)
