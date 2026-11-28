# PROMPT 1 · Hoja de Google + n8n (para Claude normal, con Drive, Sheets y n8n conectados)

Úsalo en **claude.ai** (no en Claude Code), con los conectores de Google Drive, Google Sheets y n8n activados. Pega el bloque completo.

> **Seguridad:** nunca pegues en el chat el token del bot de Telegram. Se carga **directo en n8n** (Credentials → Telegram API). Si Claude te pide un token, no se lo des.

```
Soy Luis Arturo García. Tengo una fábrica de blogs en n8n (https://vmi3096105.contaboserver.net) y una hoja de Google llamada REGISTRY_BLOGS (ID 1Vq8TuyqI22C3_Ffth-GsGdDRuXfHORpdAGOiowLxIpk). Soy el dueño de ambas. Necesito que dejes todo establecido y probado, usando tus conectores. Hazlo en el orden de abajo y avísame al final con un informe.

LEE PRIMERO (GitHub luisarturo88/luis-claude-code-n8n, rama claude/n8n-blog-factory-seo-9btfgf, carpeta fabrica-v3/): INVENTARIO.md, POLITICA_DE_APROBACIONES.md, ESTRUCTURA_GOOGLE_SHEET.md, ESTADO_Y_PENDIENTES.md, n8n/PROMPT_INVESTIGADOR_N8N_JSON.md, PROMPT_CEO_N8N.md, n8n/HABLA_CON_EL_CEO_TELEGRAM.md y asignaciones/2026-11-27-especificacion-flujos-nuevos-n8n.md. Si no puedes leer GitHub, pídeme que te pegue esos archivos.

REGLAS QUE NO SE ROMPEN
1. En n8n hay 63 flujos ACTIVOS que ya trabajan (lista en INVENTARIO.md). NO los modifiques, NO los desactives, NO los borres. Solo puedes editar flujos cuyo nombre empiece con "🚀 V3 ·" (ids: Investigador me2hx2R4oYtw3eU0, CEO semanal RM4ZsEhumHppaFH8, Redactor qT3Y8wSiicsKMK48, Vigía bbmhJxiTAduYpX6r) y los flujos NUEVOS que tú crees. Antes de editar cualquier flujo, comprueba su nombre e id.
2. En la hoja NO borres ni cambies filas, columnas ni encabezados existentes de FABRICA, NICHOS, INVENTARIO_TEMAS, VISUAL_ASSETS. Los flujos activos leen esas columnas por su nombre y se romperían. Solo agregas pestañas nuevas, columnas nuevas a la derecha y formato.
3. El autor de todos los blogs es Luis Arturo García. No inventes cifras ni resultados. Si algo falla, dímelo tal cual.
4. Política de aprobaciones (POLITICA_DE_APROBACIONES.md): yo solo apruebo nichos (SI en ELEGIR o por Telegram) y creo el blog en Blogger y pego su BLOG_ID. Todo lo demás es autónomo.

PARTE A · GOOGLE SHEET
A1. Crea estas pestañas nuevas, color de pestaña verde, fila 1 congelada, con ESTOS encabezados exactos y en este orden:
 • CEO_V3: FECHA | AGENTE | PRIORIDAD | RECOMENDACION | POR_QUE | IMPACTO_ESTIMADO | ACCION_SI_APRUEBO | APROBAR | ESTADO
 • V3_BORRADORES: FECHA | BLOG_ID | IDIOMA | TITULO | KEYWORD | PALABRAS | CALIDAD_OK | NOTAS | REQUIERE_REVISION_VET | HTML | APROBAR | ESTADO
 • FABRICA_V3: BLOG_ID | NICHO_ID | NOMBRE_BLOG | SUPERFICIE | IDIOMA | PAIS | URL | META_ARTICULOS | ARTICULOS_PUBLICADOS | ESTADO | RITMO_MANTENIMIENTO | FECHA_INICIO | FECHA_COMPLETADO | ULTIMA_PUBLICACION | PROXIMA_PUBLICACION | NOTAS_CEO | ACTIVO
   (Es la tabla del ciclo de vida de ESTRUCTURA_GOOGLE_SHEET.md. Va en una pestaña aparte para no tocar la FABRICA que usa la fábrica pequeña.)
 • METRICAS_BLOGS: FECHA | BLOG_ID | NICHO_ID | URL | ARTICULOS_PUBLICADOS | CLICS | IMPRESIONES | CTR | POSICION_MEDIA | SESIONES | INGRESOS_ADSENSE_USD | RPM_USD | NOTAS
 • ALERTAS: FECHA | FLUJO | NIVEL | MENSAJE | ESTADO | RESUELTO_POR
 • ORDENES_CEO: FECHA | ORDEN | TIPO | PARAMETROS | ESTADO | RESULTADO | EJECUTADO_EN
A2. Validación de datos (listas desplegables):
 • APROBAR en CEO_V3 y V3_BORRADORES: SI, NO.
 • ESTADO en CEO_V3: INFORME, PENDIENTE, APROBADO, RECHAZADO, EJECUTADO.
 • ESTADO en V3_BORRADORES: BORRADOR, REVISAR, APROBADO, PUBLICADO, RECHAZADO.
 • ESTADO en FABRICA_V3: En producción, Completado, Mantenimiento, Pausado, Muerto. RITMO_MANTENIMIENTO: Semanal, Mensual, Semestral, Anual, Solo puntuales. SUPERFICIE: Blog, YouTube, App. ACTIVO: SI, NO.
 • NIVEL en ALERTAS: INFO, AVISO, ERROR.
A3. En NICHOS: escribe W1 = ORIGEN y X1 = POTENCIAL_USD_MES_12M (columnas nuevas; no toques las demás). Formato condicional en A2:X1000 con fórmula personalizada =LEFT($C2,3)="V3-" y fondo verde claro. Las filas V3- son de la fábrica nueva con IA; las demás (sin color) son de la fábrica pequeña.
A4. En CEO_V3, fila 2 en blanco y en A3 una leyenda: "Verde = fábrica V3 con IA · Sin color = fábrica pequeña".
A5. Léeme de vuelta los encabezados de cada pestaña nueva y confirma que las reglas de formato y validación quedaron creadas.

PARTE B · N8N
B0. Credenciales: no pidas ni pegues tokens aquí. Yo ya creé (o crearé) en n8n la credencial del bot de Telegram del CEO (@ceoblogbot). Si no la ves en la lista de credenciales, dímelo y me detienes: yo la creo en n8n.
B1. Aplica mis prompts a los flujos V3: Investigador (me2hx2R4oYtw3eU0) con n8n/PROMPT_INVESTIGADOR_N8N_JSON.md y CEO semanal (RM4ZsEhumHppaFH8) con PROMPT_CEO_N8N.md, respetando el formato de salida que esos flujos necesitan para escribir en NICHOS (NICHO_ID con prefijo V3-) y en CEO_V3. El CEO debe leer también FABRICA_V3.
B2. PRUEBAS CON GEMINI (DeepSeek no tiene saldo todavía): en los flujos V3 reemplaza temporalmente el modelo DeepSeek por "Google Gemini Chat Model" usando la credencial "Google Gemini(PaLM) UNICA VALIDAD" (si falla, la "Google Gemini(PaLM) Api account 2"). Antes de probar, DESACTIVA el flujo Vigía (bbmhJxiTAduYpX6r) para que no dispare pruebas por su cuenta. Ejecuta manualmente, en este orden: Investigador, CEO semanal, Redactor. Después de cada ejecución mira la ejecución en n8n, dime en qué nodo falló o no, y corrige lo que falle en estos flujos V3. Repite hasta que los tres pasen y verifica que las filas aparecieron en NICHOS (verdes), CEO_V3 y V3_BORRADORES, y que llegó el mensaje a Telegram.
B3. Cuando los tres pasen con Gemini, VUELVE a poner DeepSeek como modelo en esos flujos (credencial "DeepSeek account") y vuelve a ACTIVAR el Vigía. No dejes Gemini puesto. Dime explícitamente que lo dejaste en DeepSeek.
B4. Construye el flujo NUEVO "🚀 V3 · Habla con el CEO" según n8n/HABLA_CON_EL_CEO_TELEGRAM.md (Telegram Trigger del bot @ceoblogbot, filtro de chat 5183452596, texto o audio transcrito, el CEO decide con el contexto de CEO_V3 y NICHOS V3-, marca APROBAR/ELEGIR y responde). Pruébalo con un mensaje de texto de ejemplo.
B5. Construye los flujos NUEVOS F4, F2, F7, F5, F1, F8, F6 y F3 de asignaciones/2026-11-27-especificacion-flujos-nuevos-n8n.md, en ese orden, cada uno como flujo nuevo "🚀 V3 · ...". Ajustes por la política vigente:
 • F2 (publicador): publica en Blogger los borradores de V3_BORRADORES de blogs que estén en FABRICA_V3 con ACTIVO=SI y ESTADO=En producción, CALIDAD_OK=SI y REQUIERE_REVISION_VET=NO (o con APROBAR=SI). Los de REQUIERE_REVISION_VET=SI nunca se publican solos.
 • F3: Blogger NO permite crear blogs por código. F3 no crea el blog: cuando yo marque SI un nicho, avisa por Telegram "Crea el blog en Blogger y mándame el BLOG_ID", y cuando yo responda con el BLOG_ID, crea la fila en FABRICA_V3 y lanza páginas legales y plan de temas.
 • F6 (órdenes del CEO): solo ejecuta órdenes de una lista cerrada (las que figuran en la especificación); nada fuera de esa lista.
 • Todo flujo que escribe en la hoja sigue la regla: no toca ELEGIR de NICHOS salvo el flujo "Habla con el CEO" cuando yo se lo ordeno.
 Prueba cada uno con Gemini y datos de ejemplo, SIN publicar en blogs reales durante la prueba. Cuando un flujo pase la prueba, déjalo con DeepSeek y actívalo. Si un flujo no se puede construir (por ejemplo falta una credencial de Search Console para F4), déjalo documentado como bloqueo, no lo inventes.
B6. Nunca modifiques ni toques flujos que no empiecen con "🚀 V3 ·".

INFORME FINAL (en español, corto)
1) Qué pestañas y reglas quedaron creadas en la hoja. 2) Qué flujos V3 pasaron las pruebas y cuáles fallaron y por qué. 3) Confirmación de que quedaron en DeepSeek y de que el Vigía está activo. 4) Qué flujos nuevos quedaron construidos, probados y activos. 5) Qué quedó bloqueado y qué necesito hacer yo.
```

## Qué sigue después
Cuando termine, vuelve a Claude Code y dile: "El Prompt 1 ya se ejecutó; revisa el estado de los flujos V3".
