# Prompt para Claude normal (claude.ai) con Google Drive conectado

Úsalo en claude.ai (no en Claude Code), con los conectores de Google Drive y Google Sheets activados. Copia y pega el bloque.

```
Tengo una hoja de Google Sheets llamada "REGISTRY_BLOGS_template" (ID 1Vq8TuyqI22C3_Ffth-GsGdDRuXfHORpdAGOiowLxIpk, soy el dueño). Es el panel de mi fábrica de blogs. Necesito que la edites tú directamente con tus conexiones a Drive.

REGLA: no borres ni modifiques ninguna fila existente de las pestañas FABRICA, NICHOS, INVENTARIO_TEMAS ni VISUAL_ASSETS. Solo vas a agregar pestañas nuevas, encabezados y formato. Antes de empezar, lee la hoja y dime qué pestañas tiene.

TAREAS
1. Crea una pestaña nueva llamada CEO_V3 con color de pestaña verde. En la fila 1 escribe exactamente estos encabezados, en este orden, y congela la fila 1:
   FECHA | AGENTE | PRIORIDAD | RECOMENDACION | POR_QUE | IMPACTO_ESTIMADO | ACCION_SI_APRUEBO | APROBAR | ESTADO
2. Crea una pestaña nueva llamada V3_BORRADORES con color de pestaña verde. En la fila 1 escribe exactamente:
   FECHA | BLOG_ID | IDIOMA | TITULO | KEYWORD | PALABRAS | CALIDAD_OK | NOTAS | REQUIERE_REVISION_VET | HTML | APROBAR | ESTADO
   Congela la fila 1.
3. En las dos pestañas nuevas, en la columna APROBAR añade validación de datos con una lista desplegable: SI, NO. En la columna ESTADO de CEO_V3 la lista: INFORME, PENDIENTE, APROBADO, RECHAZADO, HECHO.
4. En la pestaña NICHOS aplica formato condicional: rango A2:V1000, fórmula personalizada =LEFT($C2,3)="V3-" , color de fondo verde claro. (Las filas cuyo NICHO_ID empieza con "V3-" son las recomendadas por la fábrica nueva con IA; las demás son de la fábrica pequeña y se quedan sin color.)
5. Haz lo mismo en la pestaña FABRICA: rango A2:AA1000 con la fórmula =ISNUMBER(SEARCH("V3-",$Y2)) usando la columna NOTAS (Y) donde aparezca "V3-"; si no hay ninguna fila así todavía, solo deja la regla creada.
6. En NICHOS escribe en W1 "ORIGEN" y en X1 "POTENCIAL_USD_MES_12M" (son dos columnas nuevas; no toques las demás).
7. En la pestaña CEO_V3, en la celda A3 (debajo de los encabezados, deja la fila 2 en blanco) escribe una leyenda: "Verde = recomendado por la fábrica V3 con IA · Sin color = fábrica pequeña". 
8. Al terminar, léeme de vuelta los encabezados de CEO_V3 y V3_BORRADORES y confirma que las reglas de color quedaron creadas. Si algo falla por permisos, dime exactamente qué y no inventes que lo hiciste.

No cambies nada más.
```

## Después de esto
Cuando Claude normal confirme, vuelve a Claude Code y escribe: "Las pestañas ya están creadas; corre las pruebas de la V3". 
