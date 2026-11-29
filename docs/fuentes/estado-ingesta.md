# Estado de la última ingesta

Generado automáticamente por el workflow «Instantánea de datos».
Dice qué fuentes respondieron y qué aportaron al mapa publicado.

- Ejecución: `46268941596` · 2026-11-29T14:15:42Z

## Fuentes que no aportaron

```
### congreso (código 1)
{"fuente": "congreso", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': None}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-29T13:45:27.720003Z"}
{"detalle": "Client error '403 Forbidden' for url 'https://www.congreso.es/es/opendata/diputados'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "congreso: la p\u00e1gina de datos abiertos no responde", "level": "warning", "timestamp": "2026-11-29T13:45:27.799785Z"}
{"fuente": "congreso", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-29T13:45:27.799866Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-29T13:45:27.799985Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-29T13:45:27.800030Z"}

### senado (código 1)
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=13", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=13'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-11-29T13:45:28.378217Z"}
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=14", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=14'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-11-29T13:45:28.499948Z"}
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=15", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=15'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-11-29T13:45:28.521258Z"}
{"fuente": "senado", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-29T13:45:28.521360Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-29T13:45:28.521498Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-29T13:45:28.521541Z"}

### placsp (código 1)
{"fuente": "placsp", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': 30}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-29T14:06:43.211753Z"}
{"url": "https://contrataciondelestado.es/sindicacion/sindicacion_1044/PlataformasAgregadasSinMenores.atom", "content_type": "text/html", "bytes": 244, "pista": "la ruta del feed ha cambiado o ya no existe; comprobar contra la especificaci\u00f3n de sindicaci\u00f3n", "event": "placsp: la ruta no sirve el feed, devuelve una p\u00e1gina HTML", "level": "error", "timestamp": "2026-11-29T14:06:43.641403Z"}
{"fuente": "placsp", "documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-29T14:06:43.641834Z"}
{"documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-29T14:06:43.641954Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-29T14:06:43.641999Z"}

### placsp-licitaciones (código 1)
{"fuente": "placsp", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': 30}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-29T14:06:43.945734Z"}
{"url": "https://contrataciondelestado.es/sindicacion/sindicacion_643/licitacionesPerfilesContratanteCompleto3.atom", "content_type": "text/html", "bytes": 244, "pista": "la ruta del feed ha cambiado o ya no existe; comprobar contra la especificaci\u00f3n de sindicaci\u00f3n", "event": "placsp: la ruta no sirve el feed, devuelve una p\u00e1gina HTML", "level": "error", "timestamp": "2026-11-29T14:06:44.399288Z"}
{"fuente": "placsp", "documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-29T14:06:44.399875Z"}
{"documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-29T14:06:44.399995Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-29T14:06:44.400035Z"}

### placsp-menores (código 1)
{"fuente": "placsp", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': 30}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-29T14:06:44.689034Z"}
{"url": "https://contrataciondelestado.es/sindicacion/sindicacion_1143/contratosMenoresPerfilesContratantes.atom", "content_type": "text/html", "bytes": 244, "pista": "la ruta del feed ha cambiado o ya no existe; comprobar contra la especificaci\u00f3n de sindicaci\u00f3n", "event": "placsp: la ruta no sirve el feed, devuelve una p\u00e1gina HTML", "level": "error", "timestamp": "2026-11-29T14:06:45.156345Z"}
{"fuente": "placsp", "documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-29T14:06:45.156877Z"}
{"documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-29T14:06:45.156997Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-29T14:06:45.157051Z"}

```

## Aporte al volcado

| fuente | entidades en el mapa |
| --- | ---: |
| Base de Datos Nacional de Subvenciones | 3105 |
| Boletín Oficial del Estado | 2342 |
| Comisión Nacional del Mercado de Valores | 202 |
| Congreso de los Diputados | **0 — no aportó** |
| Oficina de Conflictos de Intereses | 341 |
| Plataforma de Contratación del Sector Público | **0 — no aportó** |
| Senado | **0 — no aportó** |
| Tribunal de Cuentas | 630 |

## Territorio de los organismos

- del Estado: 9
- con comunidad: 214
- **sin clasificar: 11**

Jerarquías más repetidas entre los sin clasificar (para afinar
`ingest/sinapsis_ingest/territorio.py`):

```
1 x OTROS > CÁMARA DE COMERCIO DE VALENCIA
1 x LOCAL > CONSEJO INSULAR DE MALLORCA > CONSELL INSULAR DE MALLORCA
1 x LOCAL > CABILDO INSULAR DE TENERIFE > CABILDO INSULAR DE TENERIFE
1 x LOCAL > CABILDO INSULAR DE LANZAROTE > CABILDO INSULAR DE LANZAROTE
1 x LOCAL > CABILDO INSULAR DE FUERTEVENTURA > CABILDO INSULAR DE FUERTEVENTURA
1 x LOCAL > ALCOY/ALCOI > AYUNTAMIENTO DE ALCOY/ALCOI
1 x LOCAL > CONSELL COMARCAL DE ALT PENEDÈS > CONSELL COMARCAL DE ALT PENEDÈS
1 x LOCAL > CONSELL COMARCAL DE ALT URGELL > CONSELL COMARCAL DE ALT URGELL
1 x LOCAL > ENTIDAD METROPOLITANA DE SERVICIOS HIDRÁULICOS > ENTIDAD METROPOLITANA DE SERVICIOS HIDRÁULICOS
1 x OTROS > UNIVERSIDAD JAUME I DE CASTELLÓN
1 x (ninguna)
```

## Cargos públicos (BOE, OCI, Congreso)

- días del BOE en caché: 5478
- personas: 2508 · actos del BOE: 6084
- actos del BOE leídos del 2011-12-17 al 2026-11-18
- personas con algo de cada fuente: {'boe': 2342, 'oci': 166}
- autorizaciones (OCI): 643
- actividades declaradas (Congreso): 0
- sociedades del mapa con un ex alto cargo autorizado: 9
- entidades del mapa con un diputado que declaró trabajar en ellas: 0
- órganos del mapa con quién los dirigió: 5
