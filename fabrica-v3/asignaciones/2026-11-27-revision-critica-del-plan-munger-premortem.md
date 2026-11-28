# Ficha · Revisión crítica del plan (critic-munger y premortem)

- Fecha: 2026-11-27 · Prioridad: alta
- Responsable: `critic-munger` (con skill `premortem` y, si hay desacuerdo, `specialized-strategy-duel-agent`)

## Objetivo
Que el plan de `ORGANIGRAMA_Y_ASIGNACIONES.md` sea atacado por alguien cuyo trabajo es encontrar cómo fracasa, antes de que el dueño lo apruebe.

## Aviso de origen
La primera revisión (sección "Objeciones del crítico" del organigrama) la escribió el CEO con ese enfoque porque no pudo invocar a `critic-munger` ni a `premortem` como subagentes en esa sesión. Esta ficha pide la revisión hecha por ellos de verdad.

## Pasos
1. Invocar a `critic-munger` con el organigrama, las fichas y `INVENTARIO.md`. Pedirle: razonamiento inverso ("qué haría falta para garantizar el fracaso"), cuatro objeciones fatales máximo y qué dato haría cambiar su opinión.
2. Invocar el skill `premortem`: "es noviembre de 2027, no hay ingresos o AdSense rechazó los blogs; ¿por qué?". Pedir causas ordenadas por probabilidad e impacto, con una prevención concreta.
3. Comparar con las 13 objeciones ya escritas: marcar cuáles coinciden, cuáles son nuevas y cuáles contradicen al CEO. Los desacuerdos se muestran, no se esconden.
4. Si un punto divide (por ejemplo, piloto inmediato vs esperar línea base), correr `specialized-strategy-duel-agent`.
5. Actualizar el organigrama con los cambios aceptados y dejar anotados los rechazados con su razón.
6. Repetir la revisión antes de abrir cada blog nuevo y cada trimestre.

## Entregable
Informe de objeciones en español (1 página) y una versión corregida de la sección del organigrama.

## Cómo se mide
Cada objeción tiene respuesta escrita (aceptada, rechazada con razón o convertida en tarea). Cero objeciones sin cerrar al pedir aprobación al dueño.

## Dependencias
Una sesión de Claude donde se puedan invocar subagentes y skills; las demás fichas redactadas.

## Aprobación del dueño
No para la revisión. Sí para los cambios de alcance o de gasto que de ella salgan.
