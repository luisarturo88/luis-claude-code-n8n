# Organigrama y asignaciones · Fábrica V3

> **Actualización 2026-11-28 (manda sobre el resto del documento).** (1) Se instaló el catálogo COMPLETO (≈300 agentes) en `.claude/agents/`: ya no hay agentes en "reserva" ni un tope de 47; el CEO decide cuántos movilizar. (2) La política de aprobaciones vigente está en `POLITICA_DE_APROBACIONES.md`: el dueño solo aprueba nichos y crea el blog en Blogger; publicar en blogs aprobados y el resto es autónomo. Donde este documento y las fichas digan que algo "requiere aprobación del dueño", rige esa política.


Fecha: 2026-11-27. Autor: CEO de la Fábrica (agente `ceo-fabrica-blogs`). Destinatario: Luis Arturo García (dueño).
Todo lo que se le informa al dueño va en español, aunque el blog esté en otro idioma. Este documento no modifica n8n, Google Sheets ni ningún sistema externo; solo define cómo se trabaja.

Convenciones: "dato medido" = sale de una herramienta o de una hoja. "Estimación" = cálculo con supuestos. "Opinión de IA" = lo dice un modelo sin dato detrás. Ninguna cifra de ingresos de este documento es una promesa.

---

## a) Organigrama

```
                              DUEÑO · Luis Arturo García
                      (aprueba o rechaza; nadie más decide gasto ni publicación)
                                         |
                              CEO · ceo-fabrica-blogs
        ______________________________|________________________________
       |          |            |              |            |          |            |
  Investigación  SEO/AEO   Contenido      Monetización  Difusión   Riesgo y    Operaciones
  de mercado y             e idiomas      y finanzas    y anuncios  calidad     y n8n
  nichos
 (lidera:       (lidera:   (lidera:       (lidera:      (lidera:   (lidera:    (lidera:
 research-      marketing- marketing-     cfo-campbell) marketing- critic-     agents-
 thompson)      seo-       content-                     social-    munger)     orchestrator)
                specialist) creator)                    media-
                                                        strategist)
```

Regla del jefe de equipo: recibe de sus miembros, resume en una página y entrega al CEO. Los miembros no le escriben directamente al dueño.

Total: 47 agentes instalados en `.claude/agents/` (incluido el CEO) y 11 skills en `.claude/skills/`. Se usan los nombres reales de los archivos. Un agente marcado "reserva" no aporta a la fábrica hoy; se deja instalado pero no se le asigna trabajo.

### Equipo 1 · Investigación de mercado y nichos
Jefe: `research-thompson`. Entrega al CEO cada lunes (el Investigador V3 corre ese día a las 06:07) y bajo demanda.

| Agente / skill | Función concreta en la fábrica | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `research-thompson` | Analiza demanda real de un nicho, competencia y modelo de negocio. Exige datos (volumen de búsqueda, CPC, competidores) antes de opinar. | Informe de nicho de 1 página con "medido / estimado / opinión" | CEO | Semanal y por nicho candidato |
| `product-trend-researcher` | Detecta tendencias emergentes y huecos de mercado por idioma y país. | Lista de 5 tendencias con fuente y fecha | `research-thompson` | Quincenal |
| `research-synthesist` | Pesa la evidencia de varias fuentes, separa lo comprobado de lo supuesto; verifica requisitos de AdSense por idioma. | Mapa de evidencia por nicho; tabla de idiomas admitidos por AdSense con fecha de verificación | `research-thompson` | Por nicho, y mensual para idiomas |
| `product-feedback-synthesizer` | Resume comentarios de lectores, búsquedas relacionadas y preguntas de "La gente también pregunta" para ver qué necesita el usuario. | Resumen de intención de búsqueda por nicho | `marketing-content-creator`, `research-thompson` | Por blog, mensual |
| skill `market-sizing-analysis` | Estima tamaño de mercado (TAM/SAM/SOM) del nicho. Siempre es estimación. | Rango con supuestos explícitos | `research-thompson` | Por nicho finalista |
| skill `competitive-intelligence-analyst` | Compara los blogs que hoy ocupan las primeras posiciones: profundidad, autoridad, monetización. | Ficha de competidores top 5 | `research-thompson` | Por nicho finalista |
| skill `user-persona-creation` | Describe a quién le escribe cada blog (lector, país, dispositivo, problema). | Persona de lector por blog | `marketing-content-creator` | Una vez por blog |

### Equipo 2 · SEO y AEO
Jefe: `marketing-seo-specialist`.

| Agente / skill | Función concreta | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `marketing-seo-specialist` | Define keywords, silos de temas sin canibalizar, estructura de enlaces internos y SEO técnico de Blogger. | Plan de silos por blog; lista priorizada de temas | CEO; temas al Redactor V3 | Al abrir un blog y mensual |
| skill `seo-audit` | Audita un blog ya publicado (veterinarioluis.com, hurones.online, los de la fábrica pequeña), solo lectura. | Informe de problemas por gravedad | `marketing-seo-specialist` | Una vez por blog y trimestral |
| skill `seo-content-strategist` | Agrupa palabras clave en clusters y páginas pilar. Nota: está escrito para SaaS/B2B; se adapta a blogs de contenido. | Mapa de clusters | `marketing-seo-specialist` | Al abrir un blog |
| `marketing-aeo-foundations` | Prepara lo que leen los buscadores con IA: formato de respuesta directa, FAQ, datos estructurados, `llms.txt` donde Blogger lo permita. | Checklist AEO y plantilla de artículo | `marketing-content-creator`, CEO | Al abrir un blog y trimestral |
| `marketing-ai-citation-strategist` | Revisa si ChatGPT, Gemini, Perplexity y Claude citan los blogs y por qué no. | Informe de visibilidad en IA con ejemplos | CEO | Mensual (solo tiene sentido con blogs de más de 3 meses) |
| `marketing-agentic-search-optimizer` | Pensado para que agentes de IA completen tareas en un sitio (reservar, comprar). Un blog de contenido casi no lo necesita. | Ninguna hoy | - | Reserva (útil solo si un blog vende un producto propio) |

### Equipo 3 · Contenido e idiomas
Jefe: `marketing-content-creator`.

| Agente / skill | Función concreta | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `marketing-content-creator` | Define el estándar editorial (E-E-A-T, tono por tipo de autor, estructura, rich snippets) y el calendario de cada blog. Revisa muestras del Redactor V3. | Guía de estilo por blog y calendario de 30 días | CEO | Al abrir un blog y mensual |
| skill `content-strategy` | Decide qué temas cubrir y en qué orden; evita contenido delgado. | Mapa de temas por blog | `marketing-content-creator` | Mensual |
| `language-translator` | Traduce y revisa en el par español-inglés con contexto cultural. Cubre solo ES-EN: para alemán, francés, quichua u otros no hay agente específico; se usa DeepSeek con revisión de muestra y se avisa que no hay revisor nativo. | Informes traducidos al español; revisión ES/EN de artículos | CEO | Cada informe semanal; por artículo de muestra |
| `marketing-godin` | Posicionamiento: qué hace distinto a cada blog para que no sea "uno más". | Frase de posicionamiento y público por blog | `marketing-content-creator` | Al abrir un blog |
| `product-norman` | Revisa si la plantilla del blog es fácil de leer y usar (móvil, anuncios que no estorben, navegación). | Lista de mejoras de lectura | CEO | Una vez por blog y tras cambios de plantilla |

### Equipo 4 · Monetización y finanzas
Jefe: `cfo-campbell`.

| Agente / skill | Función concreta | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `cfo-campbell` | Responsable del modelo de ingresos por blog y de la regla "no prometer cifras"; une costos de IA y publicidad. | Resumen financiero semanal (medido vs estimado) | CEO | Semanal |
| `finance-financial-analyst` | Modelos de escenarios (bajo / medio / alto) de ingresos AdSense y afiliados con supuestos visibles. | Tabla de escenarios por blog | `cfo-campbell` | Por nicho nuevo y trimestral |
| `finance-fpa-analyst` | Presupuesto y variación real vs plan: gasto de DeepSeek, dominios, herramientas. | Informe de costos vs ingresos | `cfo-campbell` | Mensual |
| `specialized-pricing-analyst` | Precio de productos digitales propios o afiliados cuando un blog los tenga. | Propuesta de precio con comparables | `cfo-campbell` | Solo si hay producto |
| `sales-offer-lead-gen-strategist` | Ideas de oferta, lead magnet y captación de correos para blogs con tráfico. | Propuesta de oferta | `cfo-campbell` | Fase 2 (con tráfico) |
| `sales-ross` | Modelo de ventas y costo de adquisición. Relevante solo si hay productos o servicios. | Ninguna hoy | - | Reserva |
| skill `financial-unit-economics` | Calcula ingreso por 1.000 visitas (RPM) y costo por artículo para saber si un blog es rentable. | Unidad económica por blog | `cfo-campbell` | Mensual |
| skill `pricing-strategy` | Marco para fijar precios de productos propios. | Ninguna hoy | - | Reserva |

### Equipo 5 · Difusión y anuncios
Jefe: `marketing-social-media-strategist`. Hoy la difusión de veterinarioluis.com y hurones.online ya la hacen flujos activos de n8n (no se tocan). Para blogs nuevos, la difusión es fase 2: primero hay que tener contenido que valga la pena difundir. Los anuncios pagados nunca se activan sin aprobación del dueño.

| Agente / skill | Función concreta | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `marketing-social-media-strategist` | Plan de qué difundir y dónde para blogs con al menos 20 artículos indexados. | Plan de difusión de 30 días | CEO | Mensual, desde fase 2 |
| `marketing-growth-hacker` | Experimentos de crecimiento de bajo costo (Pinterest, Discover, boletines). | Lista de 3 experimentos con hipótesis | `project-management-experiment-tracker` | Mensual |
| `marketing-video-optimization-specialist` | Optimiza títulos, miniaturas y capítulos de los videos de YouTube que ya produce la fábrica antigua y que enlazan a los blogs. | Recomendaciones de metadatos | CEO | Mensual |
| `marketing-email-strategist` | Boletín y secuencias para blogs con audiencia propia. | Plan de boletín | CEO | Fase 3 |
| skill `email-sequence` | Redacta secuencias de correo. | Ninguna hoy | - | Reserva (fase 3) |
| skill `community-led-growth` | Comunidad de lectores. | Ninguna hoy | - | Reserva |
| `marketing-instagram-curator` | Instagram visual. Ya hay flujos activos de difusión. | Ninguna hoy | - | Reserva |
| `marketing-linkedin-content-creator` | LinkedIn. Solo para blogs de negocios. | Ninguna hoy | - | Reserva |
| `marketing-tiktok-strategist` | TikTok. Ya hay publicador activo. | Ninguna hoy | - | Reserva |
| `marketing-reddit-community-builder` | Reddit penaliza la autopromoción; riesgo de reputación. | Ninguna hoy | - | Reserva |
| `marketing-multi-platform-publisher` | Publica en plataformas chinas (Zhihu, CSDN, etc.). No aplica salvo un blog en chino. | Ninguna hoy | - | Reserva |
| `paid-media-paid-social-strategist` | Diseña (no ejecuta) campañas Meta para empujar un artículo que ya funciona. | Propuesta con presupuesto | CEO, luego dueño | Solo bajo pedido |
| `paid-media-creative-strategist` | Textos y creatividades de esas campañas. | Propuesta de anuncios | `paid-media-paid-social-strategist` | Solo bajo pedido |
| `paid-media-tracking-specialist` | Configura bien GA4 / Meta Pixel para medir. Útil también para medir los blogs sin gastar. | Plan de medición | `project-management-experiment-tracker` | Una vez por blog |
| `paid-media-auditor` | Audita cuentas publicitarias existentes de Meta/Google si el dueño las tiene. | Informe de auditoría | CEO | Solo bajo pedido |
| `paid-media-ppc-strategist`, `paid-media-programmatic-buyer`, `paid-media-search-query-analyst` | Google Ads, display y análisis de términos. No hay cuenta ni presupuesto aprobado. | Ninguna hoy | - | Reserva |

### Equipo 6 · Riesgo y calidad
Jefe: `critic-munger`. Este equipo es el freno obligatorio: toda recomendación de prioridad alta pasa por aquí antes de llegar al dueño.

| Agente / skill | Función concreta | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `critic-munger` | Busca cómo puede fracasar cada decisión (razonamiento inverso) y objeta. | Objeciones numeradas con respuesta exigida | CEO | Antes de cada recomendación alta y revisión mensual del plan |
| skill `premortem` | "Imagina que fracasó en 12 meses: por qué". Convierte causas en prevenciones. | Lista de causas y prevenciones | `critic-munger` | Antes de abrir cada blog y trimestral |
| `specialized-strategy-duel-agent` | Defiende el lado contrario en una decisión dividida (por ejemplo, un idioma poco común). | Informe de duelo con ganador y razón | CEO | Solo ante decisiones con desacuerdo |
| `data-privacy-officer` | Páginas legales, cookies y consentimiento (GDPR en la UE, CCPA en EE. UU.) por país del blog; requisito de AdSense. | Checklist legal por país; revisión de las páginas que crea `🏭 FB · Páginas obligatorias` | CEO | Por blog nuevo y semestral |

### Equipo 7 · Operaciones y coordinación con n8n
Jefe: `agents-orchestrator`.

| Agente / skill | Función concreta | Entrega | A quién | Frecuencia |
|---|---|---|---|---|
| `agents-orchestrator` | Convierte las fichas de `fabrica-v3/asignaciones/` en una secuencia de tareas; revisa dependencias entre equipos y flujos. | Tablero de fichas (estado, bloqueos) | CEO | Semanal |
| `project-manager-senior` | Convierte una necesidad en especificación de flujo n8n nuevo con alcance realista. | Ficha de especificación de flujo | `agents-orchestrator` | Por flujo nuevo |
| `project-management-project-shepherd` | Sigue plazos y dependencias de lanzamiento de cada blog nuevo. | Calendario de lanzamiento | `agents-orchestrator` | Por blog nuevo |
| `project-management-experiment-tracker` | Registra experimentos (¿el formato X sube clics?) y qué se concluyó. | Registro de experimentos | CEO | Mensual |
| `operations-pg` | Arranque en frío: cómo conseguir los primeros lectores y retener. Aporta a la fase de primeros 90 días. | Plan de arranque por blog | CEO | Por blog nuevo |
| `data-consolidation-agent` | Pensado para datos de ventas. Se adapta: consolida métricas de varios blogs en una sola tabla (`METRICAS_BLOGS`). Hasta que exista esa hoja, queda en espera. | Tabla consolidada | `cfo-campbell`, CEO | Semanal, tras construir el medidor |
| `report-distribution-agent` | Pensado para repartir informes de ventas a representantes. No hay representantes: reserva. El reparto al dueño lo hace el flujo de Telegram. | Ninguna hoy | - | Reserva |
| `product-manager` | Decide qué se construye primero en la fábrica (flujos y funciones). | Hoja de ruta de 90 días | CEO | Mensual |
| `product-sprint-prioritizer` | Ordena las fichas por impacto/esfuerzo. | Lista priorizada | `agents-orchestrator` | Semanal |

Resumen de reserva (no aportan hoy): `marketing-agentic-search-optimizer`, `sales-ross`, `marketing-instagram-curator`, `marketing-linkedin-content-creator`, `marketing-tiktok-strategist`, `marketing-reddit-community-builder`, `marketing-multi-platform-publisher`, `paid-media-ppc-strategist`, `paid-media-programmatic-buyer`, `paid-media-search-query-analyst`, `report-distribution-agent`; skills `pricing-strategy`, `email-sequence`, `community-led-growth`.
Los demás (36 agentes incluido el CEO, y 8 skills) tienen trabajo asignado, aunque varios arrancan en fase 2.

Límite importante: un "agente" aquí es un archivo de instrucciones para Claude, no una persona ni un proceso que corre solo. Sus opiniones valen tanto como los datos que se le entreguen. Por eso la regla: máximo 2 o 3 agentes por decisión, y cada informe separa medido, estimado y opinión.

---

## b) Cadena de mando y de informes

```
 Flujos n8n (Investigador, CEO semanal, Redactor, Vigía, nuevos)
        |  escriben hojas: NICHOS, V3_BORRADORES, METRICAS_BLOGS, ALERTAS
        v
 Agentes de equipo (sesión de Claude o paso de DeepSeek en n8n)
        |  informe de 1 página con medido / estimado / opinión
        v
 Jefe de equipo  -->  critic-munger (objeta si es prioridad alta)
        v
 CEO  (consolida; máximo 6 recomendaciones)
        v
 Pestaña CEO_V3 (detalle, una fila por recomendación) + Telegram (resumen corto)
        v
 DUEÑO: escribe SI / NO en la columna APROBAR de CEO_V3, V3_BORRADORES o NICHOS
```

Reglas del flujo de informes:
1. Los informes de equipo se guardan como archivos en `fabrica-v3/asignaciones/` (en la ficha correspondiente o un anexo con fecha). El CEO los lee desde ahí.
2. Todo informe que llegue al dueño está en español. Si el blog está en otro idioma, el texto original va como anexo y el resumen en español va primero. El flujo "Traductor de informes" (sección c) automatiza esto para lo que genere n8n.
3. Pestaña `CEO_V3`: columnas ya definidas (`FECHA, AGENTE, PRIORIDAD, RECOMENDACION, POR_QUE, IMPACTO_ESTIMADO, ACCION_SI_APRUEBO, APROBAR, ESTADO`). El CEO no escribe en la columna APROBAR; solo el dueño.
4. Telegram (bot `@articulosblogbot`): 1 mensaje semanal (lunes, tras el CEO semanal) con las 3 frases de resumen y cuántas propuestas esperan; alertas inmediatas solo para saldo de DeepSeek agotado, error repetido de un flujo o aviso de AdSense/Google. Sin spam: máximo 1 resumen diario y 1 semanal.
5. La aprobación por silencio no existe. Si el dueño no responde, la propuesta queda "pendiente" y caduca a los 30 días (se archiva, no se ejecuta).

---

## c) Ciclo de trabajo en n8n

### Calendario
| Cuándo | Qué | Quién lo hace |
|---|---|---|
| Lunes 06:07 | Investigador V3 propone y valida nichos; deja los 10 mejores en `NICHOS` | Flujo `me2hx2R4oYtw3eU0` |
| Lunes 07:07 | CEO semanal: lee FABRICA, NICHOS y rendimiento; escribe recomendaciones en `CEO_V3` | Flujo `RM4ZsEhumHppaFH8` |
| Lunes (tras el CEO) | Resumen en español por Telegram | Flujo nuevo F7 |
| Cada 30 min | Vigía de saldo DeepSeek; al detectar saldo lanza las 3 pruebas una sola vez | Flujo `bbmhJxiTAduYpX6r` |
| Diario (por definir, madrugada) | Medidor de blogs, vigilante de calidad, publicador de aprobados, lector de órdenes | Flujos nuevos F2 a F6 |
| Mensual | Informe a dueño de costos, ingresos medidos y experimentos | Sesión programada de Claude (ver sección e) |

### Flujos V3 existentes (según `ESTADO_Y_PENDIENTES.md`; no los toco, solo los describo)
- Investigador `me2hx2R4oYtw3eU0`: DeepSeek propone 24 nichos, valida demanda con búsquedas de Google, puntúa y deja 10 en `NICHOS` con `NICHO_ID` `V3-...`. Avisa por Telegram. Limitación: la validación es de Google Autocompletar, no da volumen ni CPC; por eso se añade el validador F1.
- CEO semanal `RM4ZsEhumHppaFH8`: panel de agentes simulado con DeepSeek que escribe en `CEO_V3`. Limitación: sin datos de tráfico real (aún no existen en una hoja) opina sobre estructura, no sobre resultados.
- Redactor `qT3Y8wSiicsKMK48`: artículo con SEO/AEO/schema; deja borrador en `V3_BORRADORES`, no publica.
- Vigía `bbmhJxiTAduYpX6r`: avisa y dispara pruebas cuando el saldo vuelve.
Estado real hoy: todos se detienen en `402 Insufficient Balance` de DeepSeek; las pestañas `CEO_V3` y `V3_BORRADORES` hay que crearlas a mano (n8n recibió `403` al intentar crearlas).

### Flujos nuevos que hacen falta (todos como flujo nuevo, inactivos hasta que el dueño apruebe cada uno)
Nombre sugerido con el prefijo `🚀 V3 · `. Ninguno modifica los 63 flujos activos.

| ID | Flujo | Objetivo | Disparador | Entradas | Salidas | Aprobación del dueño |
|---|---|---|---|---|---|---|
| F1 | Validador de nichos con datos | Que un nicho candidato tenga números (volumen, CPC, competencia, tendencia) antes de que el dueño lo vea. | Cuando el Investigador deja filas nuevas en `NICHOS` | Filas `V3-` sin validar; Google Trends / Autocompletar; Keyword Tool o Ahrefs si hay llave en n8n (hoy Ahrefs y Keyword Tool solo están disponibles en sesiones de Claude, no en n8n) | Columnas de validación en `NICHOS`; marca "sin dato" cuando no se pudo medir | Activar el flujo: sí. Elegir el nicho: siempre el dueño |
| F2 | Publicador de borradores aprobados | Subir a Blogger lo que el dueño aprobó. | Cada hora, revisa `V3_BORRADORES` | Filas con `APROBAR = SI`, `ESTADO` vacío, `CALIDAD_OK = SI`, y `REQUIERE_REVISION_VET = NO` o ya revisada | Publica o programa en Blogger; `ESTADO = PUBLICADO` con URL; aviso Telegram | Activar: sí. Cada artículo: `SI` del dueño. En blogs nuevos nunca publica sin `SI` |
| F3 | Constructor de blog | Al aprobar un nicho: crear estructura (páginas legales, plantilla, silos, plan de 90 días). | Fila de `NICHOS` con `ELEGIR = SI` y `BLOG_ID` pegado | Datos del nicho; subflujos existentes `🏭 FB ·` (se llaman, no se modifican) | Pestaña de temas, páginas legales creadas, plan de 90 días en el registro | Crear blog: sí, por nicho |
| F4 | Medidor de resultados | Medir qué pasó en los blogs ya publicados. | Diario | Blogger API (publicaciones, fechas, vistas del blog); Search Console y GA4 si las credenciales lo permiten (hay credencial Google Analytics; Search Console no figura en el inventario: verificar) | Hoja `METRICAS_BLOGS` (fecha, blog, publicaciones, clics, impresiones, posición, páginas vistas); "sin dato" explícito cuando falta | Activar: sí. Solo lectura |
| F5 | Vigilante de calidad y AdSense | Detectar contenido delgado, duplicado, imágenes rotas, políticas. | Diario, tras F4 | Publicaciones recientes; reglas del `GUARDIÁN` existente como referencia | Hoja `ALERTAS`; aviso Telegram si hay problema grave; no corrige ni borra | Activar: sí. Corregir: propuesta, no automático |
| F6 | Lector de órdenes del CEO | Que una orden escrita por el CEO (o por el dueño) la ejecute n8n. | Cada hora | Hoja `ORDENES_CEO` (orden, parámetros, estado) con lista cerrada de órdenes permitidas, por ejemplo "correr investigador ahora", "recalcular métricas" | Ejecuta solo flujos V3 de la lista; deja registro | Activar: sí. La lista de órdenes permitidas la aprueba el dueño y no incluye nada que publique o gaste |
| F7 | Resumen al dueño (Telegram) | Cerrar el ciclo: informe corto y alertas. | Lunes tras el CEO semanal; alertas por evento | `CEO_V3`, `METRICAS_BLOGS`, `ALERTAS` | Mensaje Telegram en español | Activar: sí |
| F8 | Traductor de informes al español | Que todo texto interno esté en español para el dueño. | Subflujo, llamado por los demás flujos | Texto en cualquier idioma | Texto en español + original en anexo | Activar: sí. Si DeepSeek no tiene saldo, usa la cascada de IA gratis existente `xKXUVcu1WnhJobla` solo para este paso |

Orden recomendado de construcción: F4 (sin datos no hay decisiones), F2, F7, F5, F1, F8, F6, F3. F3 va al final porque los subflujos `🏭 FB ·` ya cubren gran parte; solo se crea si el dueño aprueba un blog que ellos no resuelvan.

Pestañas nuevas a crear a mano en `REGISTRY_BLOGS` (n8n no puede): `METRICAS_BLOGS`, `ALERTAS`, `ORDENES_CEO` (además de `CEO_V3` y `V3_BORRADORES` ya pendientes).

Acoplamiento a vigilar: el flujo antiguo activo `K1q0Alwa9BNcy0fP` (INVESTIGADOR DE NICHOS) pasa a FABRICA las filas de `NICHOS` con `ELEGIR = SI`. Los flujos nuevos nunca escriben `SI` en `ELEGIR`; solo lo hace el dueño.

---

## d) Modo dueño en la finca (sin internet)

Sigue funcionando solo (ya aprobado o ya activo):
- Los 63 flujos activos de la fábrica antigua (blogs veterinarios, difusión, videos) tal como están.
- Investigador V3 y CEO semanal los lunes; Vigía de saldo; y los flujos nuevos que el dueño haya aprobado activar (medidor, vigilante, resumen).
- Publicación de los blogs que ya tienen programación aprobada.

Se acumula como propuesta (en `CEO_V3`, `NICHOS`, `V3_BORRADORES`) y espera:
- Nichos nuevos y su validación; borradores de blogs nuevos; plan de difusión; propuestas de experimentos; solicitudes de presupuesto.
- Cola máxima: 10 propuestas abiertas. Si se llena, el CEO deja de generar nuevas y prioriza. Caducan a los 30 días.

Nunca se hace sin aprobación explícita del dueño:
- Crear un blog nuevo o publicar en un blog nuevo.
- Gastar dinero (anuncios, herramientas de pago, dominios, recarga de DeepSeek).
- Modificar, desactivar o borrar cualquier flujo activo, credencial o hoja existente.
- Publicar contenido veterinario con dosis o combinaciones de fármacos sin su revisión.
- Cambiar el autor, o presentar al dueño como profesional en salud humana, finanzas o legal.
- Solicitar o modificar cuentas de AdSense, o aceptar términos en su nombre.

Alertas que sí atraviesan el silencio: saldo agotado, error repetido de un flujo, aviso de Google o AdSense. Se envían por Telegram; no ejecutan acciones por su cuenta.

---

## e) Honestidad: qué es 24/7 de verdad

| Parte | ¿Real hoy? | Detalle y límite |
|---|---|---|
| Flujos de n8n con horario | Sí | Corren en el servidor propio (`vmi3096105.contaboserver.net`). Límites: un solo servidor (si se cae, todo se detiene), tokens de Google/Meta que caducan, y DeepSeek sin saldo (estado actual: `402`). |
| DeepSeek como "empleados" dentro de n8n | Parcial | El panel de agentes del CEO semanal es un prompt a DeepSeek que imita roles. No son estos agentes de Claude. Sirve para ordenar y resumir, no para analizar datos que no recibe. |
| Yo (CEO, agente de GitHub/Claude Code) | No corro solo | Solo actúo cuando alguien me invoca. No tengo memoria entre sesiones: mi continuidad son los archivos del repositorio y las hojas. |
| Mecanismo A: n8n lee mis órdenes escritas (flujo F6, hoja `ORDENES_CEO`) | Real una vez construido | Hace que lo ya decidido se ejecute sin mí. Límite: solo ejecuta órdenes de una lista cerrada; no piensa ni decide. |
| Mecanismo B: sesiones programadas de Claude (tareas programadas de Claude Code en la nube) | Posible, no configurado | Una sesión podría abrirse sola cada semana, leer las hojas, redactar las recomendaciones y dejar archivos. Límites: intervalo mínimo normalmente de una hora; consume el cupo del plan de Claude; la sesión necesita permisos y conectores (n8n, Sheets, Ahrefs) que en esta sesión varios están sin conexión; no puede aprobar nada; hay que crearla y el dueño decide si la activa. |
| Mecanismo C: Claude Code en un servidor propio con un ciclo (no recomendado ahora) | Posible, costoso en atención | Requiere mantener un proceso, llaves y límites de gasto. Se descarta hasta que haya ingresos medidos. |
| Datos reales (Search Console, GA4, Ahrefs) | Parcial | Ahrefs y Keyword Tool están disponibles en sesiones de Claude (con cupo propio); en n8n no hay conexión a Ahrefs. Search Console no figura entre las credenciales de n8n. Hasta que F4 exista, el CEO no tiene datos de tráfico y lo dirá. |

Conclusión práctica: el "24/7" de ejecución es real con n8n; el "24/7" de pensamiento del CEO es, como mucho, semanal (sesión programada) más lo que escriba F6/F7. Prometer otra cosa sería engañar.

---

## Objeciones del crítico y cómo se resuelven

Nota de método: en esta ejecución no pude invocar a `critic-munger` ni al skill `premortem` como subagentes (mi entorno no incluye esa herramienta). Escribí estas objeciones yo mismo, con el enfoque de cada uno: razonamiento inverso al estilo Munger ("¿cómo garantizar el fracaso?") y premortem ("estamos en noviembre de 2027 y esto fracasó: por qué"). Siguen siendo opiniones de IA. La ficha `2026-11-27-revision-critica-del-plan-munger-premortem.md` pide la revisión real invocando a ambos desde una sesión que tenga esa capacidad.

| # | Objeción | Cómo se resuelve |
|---|---|---|
| 1 | Se está construyendo una empresa entera antes de tener un solo dato de ingresos o tráfico. Mucha estructura, cero medición. | La primera prioridad es F4 (medidor) y medir los blogs ya publicados. No se abren blogs nuevos hasta tener esa línea base (ficha de medición) y 1 a 3 pilotos aprobados por el dueño. |
| 2 | 47 agentes dan apariencia de rigor, pero son instrucciones de IA; opinar no es medir. | Máximo 2 o 3 agentes por decisión; todo informe separa medido, estimado y opinión; 14 agentes y skills quedan en reserva en vez de fingir trabajo. |
| 3 | Contenido masivo con IA puede caer en la política de "contenido a escala de poco valor" de Google y ser rechazado por AdSense. Es el mayor riesgo del negocio. | Tope de publicación por blog, revisor automático con rechazo, requisito de aporte propio (experiencia, datos, fuentes), vigilante F5 y muestreo humano. Ver ficha de calidad. Nunca "masivo" por velocidad. |
| 4 | La meta de USD 5.000 a 10.000 al mes por blog es muy improbable para un blog nuevo; usarla como objetivo empuja a malas decisiones. | No es KPI. Los KPI son medidos: impresiones, clics, posición, RPM real. Los escenarios de ingresos son estimaciones con supuestos y probabilidad baja de llegar al rango alto. Un blog nuevo suele tardar 6 a 12 meses en posicionar. |
| 5 | Blogs en subdominio de Blogger tienen menos autoridad y confianza que un dominio propio; AdSense puede tardar o rechazar. | La ficha de criterios incluye dominio propio como condición para escalar un blog (costo: requiere aprobación de gasto). Piloto primero en el subdominio, decisión del dueño. |
| 6 | "24/7" es una promesa falsa si descansa en mí. | Sección e): se dice qué corre solo (n8n) y qué no (yo). Mecanismos A y B con sus límites; el dueño decide si los activa. |
| 7 | Dependencia de un solo proveedor de IA (DeepSeek) y de un solo servidor; fallo silencioso. | Vigía de saldo existente; alertas por Telegram; el traductor F8 usa la cascada gratuita como respaldo; plan del saldo en su ficha (reanudar con pruebas chicas). |
| 8 | Idiomas poco comunes (alemán, quichua) sin revisor nativo: errores y riesgo cultural; además quichua probablemente no es un idioma admitido por AdSense. | Ficha de idiomas: verificar en la lista oficial de AdSense con fecha antes de proponer cualquier idioma; marcar "se puede publicar, no se puede monetizar" cuando corresponda; muestra revisada por el dueño o un revisor externo antes del primer lote en idioma que el dueño no domina. |
| 9 | El dueño como autor de blogs fuera de su experiencia roza la suplantación de credenciales y debilita E-E-A-T. | Regla ya vigente: `AUTOR_TIPO = bloguero` fuera de veterinaria/finca/automatización; salud humana, finanzas y legal quedan fuera por defecto salvo aprobación explícita, con fuentes y aviso. |
| 10 | Sin el dueño, la cola de propuestas crece sin fin o alguien "aprueba por defecto". | Cola máxima de 10, caducidad a 30 días, ninguna aprobación por silencio, solo el dueño escribe `SI`. |
| 11 | Premortem: tokens de Google OAuth caducan (las apps en modo prueba pierden el acceso a los pocos días) y los flujos mueren sin que nadie lo note. | Verificar el estado de la credencial de Blogger y Google; F5/F7 envían alerta si una ejecución falla dos veces seguidas; revisar caducidades en la ficha de medición. |
| 12 | Premortem: un flujo nuevo escribe en `NICHOS` y el flujo antiguo `K1q0Alwa9BNcy0fP` crea un blog por error. | Solo el dueño escribe `SI` en `ELEGIR`; los flujos nuevos no tocan esa columna; revisión de F1 y F3 antes de activar. |
| 13 | Premortem: se mide RPM antes de tener tráfico y se concluye mal; o AdSense rechaza el blog y no hay plan B. | Plan B documentado en la ficha de modelo de ingresos: afiliados, productos propios o pausar el blog; no se descarta por un solo rechazo sin leer el motivo. |

Desacuerdos entre perspectivas que quedan abiertos para el dueño (no los resuelvo yo): si conviene arrancar ya con 1 piloto en un nicho nuevo mientras se construye el medidor, o esperar a tener la línea base; y si invertir en dominio propio desde el primer piloto.

---

## Fichas de trabajo (2026-11-27)
Carpeta `fabrica-v3/asignaciones/`:
1. `2026-11-27-investigacion-nichos-con-datos-reales.md`
2. `2026-11-27-criterios-eleccion-nicho-adsense.md`
3. `2026-11-27-idiomas-adsense-y-paises.md`
4. `2026-11-27-plan-calidad-contenido-eeat-aeo-schema.md`
5. `2026-11-27-medicion-blogs-publicados.md`
6. `2026-11-27-plan-cuando-vuelva-saldo-deepseek.md`
7. `2026-11-27-revision-critica-del-plan-munger-premortem.md`
8. `2026-11-27-auditoria-seo-blogs-existentes.md`
9. `2026-11-27-modelo-ingresos-y-costos-por-blog.md`
10. `2026-11-27-paginas-legales-y-privacidad.md`
11. `2026-11-27-especificacion-flujos-nuevos-n8n.md`
