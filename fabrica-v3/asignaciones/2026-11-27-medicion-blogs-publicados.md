# Ficha · Medición de resultados de los blogs ya publicados

- Fecha: 2026-11-27 · Prioridad: alta (sin esto no hay decisiones basadas en datos)
- Responsable: `project-management-experiment-tracker` (apoyan `paid-media-tracking-specialist`, `data-consolidation-agent`, `cfo-campbell`)

## Objetivo
Tener una línea base medida de cada blog publicado (veterinarioluis.com, hurones.online, automatizacionesnegocios.blogspot.com, los tres en inglés de la fábrica pequeña y el de lesiones) para que el CEO deje de opinar sin datos de tráfico.

## Pasos
1. Inventario de fuentes: qué blogs tienen Search Console verificada, GA4 y AdSense conectado. En el inventario hay credencial de Google Analytics; Search Console no figura: anotar "por verificar".
2. Definir las métricas mínimas: publicaciones totales y de los últimos 30 días, impresiones, clics, CTR, posición media, páginas vistas, y (si hay AdSense) ingresos y RPM reales. Para la sección de IA, dejar la cita en buscadores con IA como medida manual mensual.
3. Elegir cómo obtenerlas: lectura con la API de Blogger y Search Console desde n8n (flujo F4, ficha 11) o exportación manual del dueño mientras tanto. El flujo antiguo `3FbUdb3Cabr3mcci` (Medidor veterinarioluis.com) ya mide un blog: se puede leer su salida, no modificarlo.
4. Tabla `METRICAS_BLOGS` (fecha, blog, métrica, valor, fuente). Valores faltantes se escriben "sin dato".
5. Primera lectura base: una foto de hoy por blog; segunda a los 14 días para ver tendencia.
6. Revisar caducidad de credenciales (Google/Blogger) para que la medición no muera en silencio.

## Entregable
Informe en español "línea base" por blog (qué hay, qué falta medir) y la tabla con la primera foto, cuando haya acceso.

## Cómo se mide
Cobertura: blogs con al menos páginas vistas e impresiones / blogs totales. Frescura: la tabla se actualiza todos los días sin intervención.

## Dependencias
Credenciales y verificación en Search Console (acción del dueño si falta); especificación del flujo F4 (ficha 11).

## Aprobación del dueño
Sí para conectar Search Console/AdSense si requiere autorizarlas con su cuenta. La lectura es solo lectura.
