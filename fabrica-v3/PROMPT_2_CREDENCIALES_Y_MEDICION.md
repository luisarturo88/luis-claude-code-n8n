# PROMPT 2 · Credenciales, datos reales y primer blog V3 (para Claude normal con n8n, Drive y Sheets)

Es lo que más falta y que no se puede hacer desde Claude Code. Úsalo **después del Prompt 1**. Sin tráfico ni ingresos reales, el CEO opina a ciegas.

```
Soy Luis Arturo García. Mi fábrica de blogs V3 (n8n + hoja REGISTRY_BLOGS, ID 1Vq8TuyqI22C3_Ffth-GsGdDRuXfHORpdAGOiowLxIpk) ya tiene flujos y un CEO con agentes. Lo que falta son datos reales y que las conexiones no se caigan. Usa tus conectores de n8n, Drive y Sheets. Lee antes fabrica-v3/INVENTARIO.md y POLITICA_DE_APROBACIONES.md en GitHub luisarturo88/luis-claude-code-n8n (rama claude/n8n-blog-factory-seo-9btfgf).

REGLAS: no modifiques ni desactives ninguno de los 63 flujos activos; solo flujos "🚀 V3 ·" y flujos nuevos. No me pidas pegar tokens en el chat: las credenciales las creo yo directamente en n8n; tú me dices exactamente qué crear y dónde. No inventes datos.

1. AUDITORÍA DE CREDENCIALES (solo lectura): lista las credenciales de n8n que usan los flujos V3 y la fábrica pequeña (Google Sheets, Blogger, Google Drive, Gemini, DeepSeek, Telegram, YouTube). Para cada una dime si hay riesgo de que caduque (por ejemplo, una app de Google en modo "Prueba/Testing" hace caducar los tokens a los 7 días) y qué debo hacer para evitarlo, con los pasos exactos y dónde hacerlos.
2. SEARCH CONSOLE Y MEDICIÓN: en n8n no hay credencial de Google Search Console. Dime los pasos exactos para crear una (OAuth con el alcance de Search Console) y, cuando yo te diga que ya existe, construye el flujo nuevo "🚀 V3 · Medidor de resultados" (F4) que cada día lee, por cada blog de la pestaña FABRICA_V3, clics, impresiones, CTR y posición media, y escribe una fila en METRICAS_BLOGS. Para los blogs viejos de la fábrica pequeña, hazlo de solo lectura en otra pestaña METRICAS_FABRICA_PEQUEÑA, sin modificar nada de la fábrica pequeña. Ingresos de AdSense: dime si hay una forma oficial y gratuita de traerlos a n8n (API de AdSense) y los pasos para habilitarla; si no la hay, dímelo y propón dejar una columna manual.
3. LÍNEA BASE: con lo que el medidor recoja, escribe en CEO_V3 (ESTADO=INFORME, AGENTE=CEO) un informe corto de cómo van mis blogs hoy, con datos medidos separados de estimaciones.
4. PRIMER PILOTO V3: mira NICHOS (filas V3-, verdes) y CEO_V3. Dime cuál es el nicho recomendado primero y por qué, y prepárame un checklist de 5 pasos para crear su blog en Blogger (nombre, URL, descripción, idioma, plantilla) y cómo pegar su BLOG_ID para que la fábrica lo tome. Yo creo el blog (Blogger no deja crearlo por código).
5. TELEGRAM: confirma que los avisos de los flujos V3 llegan al chat 5183452596 y que el bot @ceoblogbot responde cuando le escribo texto y audio (flujo "Habla con el CEO"). Si hay un problema (por ejemplo, el bot ya tiene un webhook en otro flujo), dime cuál y cómo resolverlo sin tocar los flujos activos.
6. PRESUPUESTO: pregúntame una sola vez cuánto es el tope mensual de gasto nuevo (anuncios u otros) que autorizo. Mientras no lo diga, el tope es 0. Anótalo en la fila de un nuevo apartado "CONFIG" al inicio de la pestaña CEO_V3 (o en una pestaña nueva CONFIG con columnas CLAVE | VALOR | FECHA).

INFORME FINAL en español: qué credenciales corren riesgo y qué hacer, qué quedó construido, qué datos reales ya existen, el nicho piloto recomendado y qué necesito hacer yo.
```
