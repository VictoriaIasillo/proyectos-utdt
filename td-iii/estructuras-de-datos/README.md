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

## Fragmento de la entrega

La consulta recorre el historial desde el movimiento más reciente y se detiene al reunir los últimos `k` movimientos o agotar el historial. Se omitieron los comentarios de línea.

```cpp
vector<Transaccion> Billetera::ultimas_transacciones(int k) const {
  vector<Transaccion> ult_trans= {};
  for(int i=0; i<k && i<_total_transacciones.size(); i++){
    ult_trans.push_back(_total_transacciones[_total_transacciones.size()-1-i]);
  }
  return ult_trans;
}
```

---

[Índice académico](../../README.md)
