# Ficha · Investigación de nichos y mercados con datos reales

- Fecha: 2026-11-27 · Prioridad: alta
- Responsable: `research-thompson` (apoyan `product-trend-researcher`, `research-synthesist`; skills `market-sizing-analysis`, `competitive-intelligence-analyst`)

## Objetivo
Que cada nicho que llegue al dueño traiga números medidos (volumen de búsqueda, CPC, competencia, tendencia), no solo la opinión de una IA. Hoy el Investigador V3 valida con Google Autocompletar, que no da volumen ni CPC.

## Pasos
1. Tomar los 10 nichos más recientes de la pestaña `NICHOS` (filas `V3-`), solo lectura.
2. Para cada uno, en una sesión de Claude con herramientas disponibles: pedir volumen y CPC por país e idioma (Keyword Tool, Ahrefs `keywords-explorer-*`), y dificultad/competidores (Ahrefs `serp-overview`). Si una herramienta no responde o no hay plan, anotar "sin dato", nunca rellenar.
3. Revisar quién ocupa las 5 primeras posiciones (profundidad, antigüedad, anuncios visibles) con `competitive-intelligence-analyst`.
4. Estimar el tamaño del nicho con `market-sizing-analysis`, marcado como estimación con sus supuestos.
5. `research-synthesist` etiqueta cada afirmación: medido / estimado / opinión.
6. Ordenar con los criterios de la ficha `criterios-eleccion-nicho-adsense` y pasar los 3 finalistas a `critic-munger`.

## Entregable
Informe en español, una página por nicho finalista, y una tabla comparativa de los 10. Se resume en `CEO_V3`. Archivo anexo en esta carpeta con fecha.

## Cómo se mide
- Porcentaje de nichos con al menos volumen y CPC medidos (meta: todos los finalistas).
- Cada cifra del informe tiene su fuente y fecha; cero cifras sin fuente.

## Dependencias
Criterios de nicho (ficha 2); idiomas admitidos (ficha 3); acceso a Ahrefs o Keyword Tool en sesión (el cupo y el plan están por verificar; n8n no tiene esas conexiones).

## Aprobación del dueño
No para investigar (solo lectura). Sí para elegir un nicho (`ELEGIR = SI`) y para cualquier gasto en herramientas de pago.
