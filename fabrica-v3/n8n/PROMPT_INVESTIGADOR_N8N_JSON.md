# Prompt del Investigador listo para el nodo de n8n (versión JSON)

Es tu prompt de `PROMPT_INVESTIGADOR_N8N.md` tal cual, más el contrato de salida que necesita el flujo para escribir filas en NICHOS. **Pendiente de aplicar** en el flujo `me2hx2R4oYtw3eU0` cuando n8n vuelva a conectar (nodo `Armar petición al analista de mercado`).

## Cambios respecto al flujo actual
- Reemplaza mi prompt provisional por el tuyo (investigador privado inagotable, 5 capas, superficies Blog/YouTube/App, prefijo `V3-`).
- Mantiene la validación con búsquedas reales de Google y el puntaje, y escribe en NICHOS con `NICHO_ID` que empieza con `V3-`.
- Autor siempre Luis Arturo García.

## Bloque a añadir al final de tu SYSTEM PROMPT
```
## SALIDA PARA N8N (obligatoria; sustituye al "Formato de respuesta" narrativo)
Responde SOLO con JSON válido, sin texto fuera del JSON:
{"resumen":"máx. 5 líneas","nichos":[{
 "nicho_id":"V3-nombre-corto",
 "nicho":"nombre del hiper-nicho",
 "tipo":"hipernicho|micronicho|nicho",
 "idioma":"es|en|de|fr|it|pt|nl|...", "pais":"us|gb|ca|au|de|fr|es|mx|...",
 "superficie":"Blog|YouTube|App", "superficie_por_que":"...",
 "semilla":"2-4 palabras tal como las buscaría la gente",
 "keyword_principal":"...", "publico":"...",
 "producto":"producto digital propio y precio USD",
 "rpm_adsense_usd":0, "cpc":"alto|medio|bajo (indica si es estimado)",
 "competencia":"baja|media|alta", "competencia_evidencia":"...",
 "facilidad_1_10":0, "angulo_diferenciacion":"...",
 "afiliados":"programas concretos y comisión",
 "potencial_usd_mes_12m":0, "meses_a_ingresos":0,
 "riesgos":"AdSense, YMYL, saturación...", "score":0,
 "recomendacion":"Atacar|Vigilar|Descartar", "autor_tipo":"experto|bloguero"}],
 "top3_semana":["V3-...","V3-...","V3-..."],
 "descartados":[{"nicho":"...","razon":"..."}],
 "notas_profundidad":"capas investigadas y datos que faltan"}
Entrega entre 12 y 24 nichos; el flujo valida con búsquedas reales y se queda con los mejores.
```

## Cambio de código en el flujo (cuando se aplique)
- En `Armar petición...`: `system` = tu SYSTEM PROMPT + el bloque anterior; `prompt` = lista de nichos ya existentes a evitar (de NICHOS y FABRICA) + "Propón entre 12 y 24 hiper-nichos nuevos".
- En `Validar...`: el parser usa `nicho_id` como `NICHO_ID` (forzando el prefijo `V3-`), `superficie` y `recomendacion` van dentro de `POR_QUE`, y se descartan los marcados `Descartar`.
