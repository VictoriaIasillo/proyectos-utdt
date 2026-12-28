# Servidor local de archivos

Redes de Computadoras · TP único · Trabajo en equipo

## Contexto y objetivo

Transferir un archivo entre una computadora y un teléfono conectados a la misma red debería requerir pocos pasos. ¿En qué casos comprimirlo también ahorra tiempo?

## Solución desarrollada

El equipo convirtió la computadora en un servidor local. Un código QR abre la página de acceso en el teléfono y una clave temporal habilita la carga y descarga. El servidor bloquea la dirección después de tres intentos fallidos y genera una clave nueva al reiniciarse.

## Metodologías y tecnologías

**Python, sockets TCP, HTTP, gzip y Wireshark.** Observación del tráfico y comparación del tamaño transferido y el tiempo de respuesta.

**Competencias aplicadas** · Diseño de flujos de acceso, redes y evaluación de rendimiento.

## Resultados y aprendizajes

Para un archivo de texto pequeño, la compresión redujo el tiempo de **0,0897 a 0,0455 segundos**. Para un JPEG mediano, el tiempo aumentó aunque se enviaron menos bytes. El formato del archivo importa al decidir cuándo comprimir. El servicio está pensado para una red local de confianza y utiliza HTTP sin cifrado.

## Materiales y documentación

[Comparación de tiempos y tamaños](evidencia.md)

Vistas de acceso y bloqueo de la versión entregada.

| Clave temporal | Límite de intentos |
| :--- | :--- |
| ![Acceso con clave temporal](capturas/acceso.png) | ![Bloqueo después de tres intentos](capturas/bloqueo.png) |

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
