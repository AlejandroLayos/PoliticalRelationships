# Estado de la última ingesta

Generado automáticamente por el workflow «Instantánea de datos».
Dice qué fuentes respondieron y qué aportaron al mapa publicado.

- Ejecución: `46457649801` · 2026-11-30T16:46:15Z

## Fuentes que no aportaron

```
### congreso (código 1)
{"fuente": "congreso", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': None}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-30T16:06:59.201292Z"}
{"detalle": "Client error '403 Forbidden' for url 'https://www.congreso.es/es/opendata/diputados'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "congreso: la p\u00e1gina de datos abiertos no responde", "level": "warning", "timestamp": "2026-11-30T16:06:59.307388Z"}
{"fuente": "congreso", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-30T16:06:59.307495Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-30T16:06:59.307647Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-30T16:06:59.307727Z"}

### senado (código 1)
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=13", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=13'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-11-30T16:06:59.836728Z"}
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=14", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=14'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-11-30T16:06:59.861661Z"}
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=15", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=15'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-11-30T16:06:59.890000Z"}
{"fuente": "senado", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-30T16:06:59.890121Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-30T16:06:59.890276Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-30T16:06:59.890322Z"}

### placsp (código 1)
{"fuente": "placsp", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': 30}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-30T16:28:43.749046Z"}
{"url": "https://contrataciondelestado.es/sindicacion/sindicacion_1044/PlataformasAgregadasSinMenores.atom", "content_type": "text/html", "bytes": 244, "pista": "la ruta del feed ha cambiado o ya no existe; comprobar contra la especificaci\u00f3n de sindicaci\u00f3n", "event": "placsp: la ruta no sirve el feed, devuelve una p\u00e1gina HTML", "level": "error", "timestamp": "2026-11-30T16:28:45.225643Z"}
{"fuente": "placsp", "documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-30T16:28:45.226123Z"}
{"documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-30T16:28:45.226226Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-30T16:28:45.226265Z"}

### placsp-licitaciones (código 1)
{"fuente": "placsp", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': 30}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-30T16:28:45.510057Z"}
{"url": "https://contrataciondelestado.es/sindicacion/sindicacion_643/licitacionesPerfilesContratanteCompleto3.atom", "content_type": "text/html", "bytes": 244, "pista": "la ruta del feed ha cambiado o ya no existe; comprobar contra la especificaci\u00f3n de sindicaci\u00f3n", "event": "placsp: la ruta no sirve el feed, devuelve una p\u00e1gina HTML", "level": "error", "timestamp": "2026-11-30T16:28:47.006904Z"}
{"fuente": "placsp", "documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-30T16:28:47.007461Z"}
{"documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-30T16:28:47.007579Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-30T16:28:47.007629Z"}

### placsp-menores (código 1)
{"fuente": "placsp", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': 30}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-11-30T16:28:47.318918Z"}
{"url": "https://contrataciondelestado.es/sindicacion/sindicacion_1143/contratosMenoresPerfilesContratantes.atom", "content_type": "text/html", "bytes": 244, "pista": "la ruta del feed ha cambiado o ya no existe; comprobar contra la especificaci\u00f3n de sindicaci\u00f3n", "event": "placsp: la ruta no sirve el feed, devuelve una p\u00e1gina HTML", "level": "error", "timestamp": "2026-11-30T16:28:48.756480Z"}
{"fuente": "placsp", "documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-11-30T16:28:48.757029Z"}
{"documentos_nuevos": 1, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-11-30T16:28:48.757156Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-11-30T16:28:48.757206Z"}

```

## Aporte al volcado

| fuente | entidades en el mapa |
| --- | ---: |
| Base de Datos Nacional de Subvenciones | 3377 |
| Boletín Oficial del Estado | 2342 |
| Comisión Nacional del Mercado de Valores | 201 |
| Congreso de los Diputados | **0 — no aportó** |
| Oficina de Conflictos de Intereses | 341 |
| Plataforma de Contratación del Sector Público | **0 — no aportó** |
| Senado | **0 — no aportó** |
| Tribunal de Cuentas | 630 |

## Territorio de los organismos

- del Estado: 9
- con comunidad: 209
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

- días del BOE en caché: 5479
- personas: 2508 · actos del BOE: 6084
- actos del BOE leídos del 2011-12-17 al 2026-11-18
- personas con algo de cada fuente: {'boe': 2342, 'oci': 166}
- autorizaciones (OCI): 643
- actividades declaradas (Congreso): 0
- sociedades del mapa con un ex alto cargo autorizado: 9
- entidades del mapa con un diputado que declaró trabajar en ellas: 0
- órganos del mapa con quién los dirigió: 5
