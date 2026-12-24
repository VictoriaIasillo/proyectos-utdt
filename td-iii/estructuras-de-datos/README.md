# Estructuras de datos para consultas de movimientos

TD III · Algoritmos y Estructuras de Datos · TP único · Trabajo en equipo

La clase `Billetera` sirvió como contexto para un problema de estructuras de datos en C++. La consigna pedía cambiar la representación interna sin alterar la interfaz pública de la clase.

## Decisiones y requisitos

El equipo usó mapas y vectores para registrar movimientos, consultar saldos por fecha y mantener frecuencias de destinatarios. La elección dependía de cuánto trabajo debía requerir cada consulta en el peor caso.

| Operación | Complejidad exigida |
| :--- | :--- |
| Consultar saldo actual | O(1) |
| Recuperar saldo al cierre de un día | O(log D), con D días de actividad como máximo |
| Listar k movimientos o destinatarios | O(k) |

## Evidencia y alcance

Las fuentes `billetera.h` y `billetera.cpp` contienen la implementación y las justificaciones. El proyecto incluye pruebas con CMake. La tabla recoge objetivos teóricos. No se conserva la especificación formal completa del invariante y no se midió una mejora de velocidad. El ejercicio se limitó al código de la clase, sin aplicación de pagos.

---

[Índice académico](../../README.md)
