# Política de aprobaciones de la Fábrica V3 (2026-11-28)

Regla del dueño: **no quiere ser esclavo de la fábrica**. El CEO y sus agentes hacen casi todo solos. El dueño solo interviene en dos puntos, y solo si decide seguir las recomendaciones del CEO.

## Lo que el DUEÑO hace (solo esto)
1. **Aprobar nichos**: escribir `SI` en `ELEGIR` (pestaña NICHOS) o responder por Telegram, en texto o audio, a lo que le pregunta el CEO.
2. **Crear el blog en Blogger y pegar su `BLOG_ID`**. Es manual porque la API de Blogger no tiene una operación para crear blogs: solo permite leer (`get`, `getByUrl`, `listByUser`) y escribir entradas y páginas. El nodo comunitario de Blogger que usa n8n expone exactamente esas operaciones. Se tarda menos de un minuto por blog.

## Lo que el CEO y los agentes hacen SOLOS, sin preguntar
- Investigar mercados y nichos, validar con datos, puntuar y ordenar.
- Planificar, repartir trabajo a los agentes y escribir fichas.
- Redactar, optimizar (SEO, AEO, schema) y **publicar/programar entradas** en los blogs ya aprobados por el dueño.
- Páginas legales, imágenes, enlaces internos, difusión en redes de lo ya publicado.
- Medir resultados, reescribir lo que no rinde, marcar un proyecto `Completado` y fijar su mantenimiento.
- Crear flujos NUEVOS de n8n (siempre nuevos, y activarlos cuando estén probados).
- Gasto dentro del presupuesto fijo ya existente (hoy ~10 USD/mes de DeepSeek y los servicios gratuitos conectados).

## Lo que SIEMPRE se respeta (no depende de aprobaciones)
- **No tocar los 63 flujos activos** de n8n ni sus credenciales.
- Autor: Luis Arturo García. `experto` solo en veterinaria; en lo demás `bloguero`, sin hacerse pasar por profesional.
- Contenido veterinario con dosis o combinaciones de fármacos: no se publica automáticamente; queda como borrador marcado para revisión del médico.
- Sin invenciones: ni cifras, ni testimonios, ni resultados.

## Lo único que SÍ espera una autorización (una sola vez, no por acción)
- **Gasto de dinero nuevo fuera del presupuesto fijo** (anuncios de Meta/Google, compras, suscripciones). Se resuelve con **una autorización de presupuesto mensual** que el dueño fija una vez; dentro de ese tope el CEO no vuelve a preguntar. Mientras no exista ese tope, el gasto nuevo es 0.

## Cómo se entera el dueño y cómo responde
- Todo informe va a Telegram, en español (chat del dueño `5183452596`, vía el bot ya conectado en n8n).
- El dueño responde ahí mismo, **en texto o en audio**. El flujo `V3 · Habla con el CEO` transcribe el audio, lo entiende con el contexto de la hoja y ejecuta la decisión (por ejemplo, marcar `SI` en un nicho).
- Si no responde, la fábrica sigue sola con todo lo anterior.
