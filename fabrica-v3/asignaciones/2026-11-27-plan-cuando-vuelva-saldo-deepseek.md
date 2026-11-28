# Ficha · Plan para cuando vuelva el saldo de DeepSeek (pruebas)

- Fecha: 2026-11-27 · Prioridad: alta
- Responsable: `agents-orchestrator` (apoyan `finance-fpa-analyst`, `project-manager-senior`)

## Objetivo
Cuando el dueño recargue DeepSeek, ejecutar las pruebas pequeñas de los flujos V3 sin gastar de más y sin publicar nada, y saber qué falló antes de confiar en ellos.

## Estado de partida (dato de `ESTADO_Y_PENDIENTES.md`)
Investigador, CEO semanal y Redactor se detienen con `402 Insufficient Balance`. No escribieron nada. n8n recibió `403` al intentar crear pestañas. El Vigía (`bbmhJxiTAduYpX6r`) lanza las 3 pruebas una sola vez al detectar saldo.

## Pasos
1. Antes de recargar (acción del dueño, una vez): crear a mano las pestañas `CEO_V3` y `V3_BORRADORES` con los encabezados indicados en `ESTADO_Y_PENDIENTES.md`, y el formato condicional de `NICHOS`.
2. Recarga sugerida: un monto pequeño decidido por el dueño. El costo por prueba no está medido; la primera tarea es anotarlo (tokens y costo por ejecución) para estimar el gasto semanal.
3. Tras el aviso del Vigía, revisar las 3 ejecuciones: ¿terminaron? ¿escribieron en la hoja correcta? ¿el texto está en español en lo que ve el dueño?
4. Revisar la salida del Redactor con la rúbrica de la ficha 4 (nada se publica: queda en `V3_BORRADORES`).
5. Registrar fallos y costos en un anexo con fecha; `critic-munger` lee los resultados y objeta.
6. Si algo escribió datos incorrectos en las hojas, proponer la corrección (no hacerla automática).
7. Decidir con el dueño si se deja el horario semanal activo o se baja la frecuencia para controlar el gasto.

## Entregable
Informe de pruebas en español (qué pasó, cuánto costó, qué corregir) y una estimación de gasto mensual con supuestos.

## Cómo se mide
Las 3 ejecuciones terminan sin error; el costo por ejecución está registrado; cero publicaciones no aprobadas.

## Dependencias
Recarga de saldo por el dueño; pestañas creadas; ficha 4 (rúbrica).

## Aprobación del dueño
Sí: recargar saldo (gasto) y decidir la frecuencia. Mientras no haya saldo, no se hace nada.
