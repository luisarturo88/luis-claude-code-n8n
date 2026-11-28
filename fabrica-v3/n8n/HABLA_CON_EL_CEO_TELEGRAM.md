# Flujo nuevo · "🚀 V3 · Habla con el CEO" (Telegram, texto o audio)

**Objetivo:** que el dueño le responda al CEO en Telegram por texto o por audio y que el CEO entienda de qué trata y actúe. Sin que el dueño abra n8n ni el Sheet.

**Estado:** diseñado, **no construido** (n8n pidió volver a iniciar sesión). Se construye como flujo NUEVO; no toca ninguno de los 63 activos.

## A qué Telegram reporta hoy
Los flujos V3 envían a `chatId 5183452596` (el chat del dueño, el mismo que usan sus flujos actuales) con el bot **@articulosblogbot** (credencial `8A3BX2hbHeQbMU8E`).

## Cuidado importante: un bot solo puede tener UN webhook
Para recibir mensajes n8n registra un webhook en el bot. Si el bot ya tiene un `Telegram Trigger` activo en otro flujo, registrar otro **lo rompería**. Por eso el flujo debe usar un **bot nuevo y propio del CEO** (se crea en 1 minuto con @BotFather y se carga como credencial en n8n). Los reportes de los flujos V3 pasarían a salir por ese mismo bot para que la conversación sea en un solo chat.

## Cómo funciona
1. `Telegram Trigger` (mensajes) del bot del CEO.
2. Filtro de seguridad: si `chat.id` no es `5183452596`, se ignora. Nadie más puede dar órdenes.
3. ¿Audio/nota de voz? → se descarga el archivo y se transcribe (credencial OpenAI ya existente; Whisper). ¿Texto? → se usa tal cual.
4. Se leen de Google Sheets las recomendaciones **pendientes** de `CEO_V3` y los nichos `V3-` sin decidir, numerados.
5. DeepSeek (el CEO) recibe: lo que dijo el dueño + esa lista + las reglas de `POLITICA_DE_APROBACIONES.md`. Devuelve JSON: `{"respuesta":"texto corto en español","acciones":[{"tipo":"aprobar|rechazar|pregunta|ninguna","fila_ceo_v3":n,"nicho_id":"V3-..."}]}`.
6. Se ejecutan las acciones: `APROBAR=SI/NO` en `CEO_V3` o `ELEGIR=SI` en `NICHOS`.
7. Se responde por Telegram con lo entendido y hecho. Si hay ambigüedad ("sí, el segundo") y no se puede resolver, pregunta una sola vez.

## Ejemplos
- Audio: "Aprueba el de los seguros de mascotas y el de las cámaras" → `ELEGIR=SI` en esos dos nichos y aviso "Crea los blogs en Blogger y mándame los BLOG_ID".
- Texto: "Rechaza la 3" → `APROBAR=NO` en la recomendación 3 de `CEO_V3`.

## Límites honestos
- Crear el blog en Blogger sigue siendo manual (la API no lo permite); el CEO te recordará pegar el `BLOG_ID`.
- Si el dueño no responde, el CEO sigue solo con todo lo que no necesita decisión.
