# Ficha · Especificación de los flujos nuevos de n8n (F1 a F8)

- Fecha: 2026-11-27 · Prioridad: media
- Responsable: `project-manager-senior` (apoyan `agents-orchestrator`, `product-sprint-prioritizer`, `product-manager`)

## Objetivo
Convertir la sección c) del organigrama en especificaciones construibles, una por flujo, para que cuando el dueño apruebe cada uno se cree como flujo NUEVO, inactivo hasta su visto bueno. Esta ficha no crea nada en n8n.

## Flujos a especificar
F1 Validador de nichos con datos · F2 Publicador de borradores aprobados · F3 Constructor de blog · F4 Medidor de resultados · F5 Vigilante de calidad y AdSense · F6 Lector de órdenes del CEO · F7 Resumen al dueño por Telegram · F8 Traductor de informes al español.

## Pasos
1. Por flujo, escribir: objetivo, disparador, hojas y pestañas que lee y escribe (columnas exactas), credenciales que usa (solo nombres del inventario), nodos probables, manejo de errores y qué se registra.
2. Reglas comunes: nada escribe en la columna `ELEGIR` de `NICHOS`; nada publica sin `APROBAR = SI`; todo error repetido avisa por Telegram; todo texto para el dueño pasa por F8.
3. Confirmar qué credencial cubre Search Console (F4) y si Blogger permite lo previsto; si no, dejarlo anotado como bloqueo.
4. Orden de construcción propuesto: F4, F2, F7, F5, F1, F8, F6, F3. Revisar con `product-sprint-prioritizer`.
5. Pruebas por flujo: con datos de ejemplo y sin publicar; `critic-munger` revisa los riesgos.
6. Cuando el dueño apruebe uno, construirlo con las herramientas de n8n en una sesión que tenga el conector conectado (en esta no lo estaba).

## Entregable
Una especificación de 1 página por flujo (en esta carpeta, anexos con fecha) y el tablero con estado.

## Cómo se mide
Especificaciones completas / 8; cada flujo construido pasa su prueba sin tocar los 63 activos.

## Dependencias
Pestañas nuevas creadas a mano (`METRICAS_BLOGS`, `ALERTAS`, `ORDENES_CEO`, `CEO_V3`, `V3_BORRADORES`); fichas 2, 4, 5 y 6.

## Aprobación del dueño
Sí, flujo por flujo, antes de crearlo y de nuevo antes de activarlo. F2, F3 y F6 son los más sensibles (publican, crean o ejecutan órdenes).
