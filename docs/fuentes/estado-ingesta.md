# Estado de la última ingesta

Generado automáticamente por el workflow «Instantánea de datos».
Dice qué fuentes respondieron y qué aportaron al mapa publicado.

- Ejecución: `48098675872` · 2026-12-08T17:17:48Z

## Fuentes que no aportaron

```
### congreso (código 1)
{"fuente": "congreso", "params": "{'fecha_desde': datetime.date(2025, 1, 1), 'fecha_hasta': datetime.date(2025, 12, 31), 'max_paginas': None}", "event": "ingesta iniciada", "level": "info", "timestamp": "2026-12-08T15:53:34.024853Z"}
{"detalle": "Client error '403 Forbidden' for url 'https://www.congreso.es/es/opendata/diputados'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "congreso: la p\u00e1gina de datos abiertos no responde", "level": "warning", "timestamp": "2026-12-08T15:53:34.213297Z"}
{"fuente": "congreso", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-12-08T15:53:34.213429Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-12-08T15:53:34.213582Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-12-08T15:53:34.213639Z"}

### senado (código 1)
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=13", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=13'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-12-08T15:53:34.950865Z"}
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=14", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=14'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-12-08T15:53:35.098632Z"}
{"url": "https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=15", "detalle": "Client error '403 Forbidden' for url 'https://www.senado.es/web/ficopendataservlet?tipoFich=4&legis=15'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403", "event": "senado: fichero no disponible", "level": "warning", "timestamp": "2026-12-08T15:53:35.153627Z"}
{"fuente": "senado", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-12-08T15:53:35.153724Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-12-08T15:53:35.153861Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-12-08T15:53:35.153920Z"}

```

## Aporte al volcado

| fuente | entidades en el mapa |
| --- | ---: |
| Base de Datos Nacional de Subvenciones | 572 |
| Boletín Oficial del Estado | 2342 |
| Comisión Nacional del Mercado de Valores | 173 |
| Congreso de los Diputados | **0 — no aportó** |
| Oficina de Conflictos de Intereses | 341 |
| Plataforma de Contratación del Sector Público | 2810 |
| Senado | **0 — no aportó** |
| Tribunal de Cuentas | 629 |

## Territorio de los organismos

- del Estado: 506
- con comunidad: 3600
- **sin clasificar: 188**

Jerarquías más repetidas entre los sin clasificar (para afinar
`ingest/sinapsis_ingest/territorio.py`):

```
6 x Servicios de La Comarca de Pamplona S.A.
4 x Sector Público > OTRAS ENTIDADES DEL SECTOR PÚBLICO > MUTUAS DE ACCIDENTES DE TRABAJO COLABORADORAS DE LA SEGURIDAD SOCIAL > ASEPEYO
4 x FUNDACION PUBLICA MIGUEL SERVET
3 x IZFE - Sociedad Foral de Servicios Informáticos > IZFE - Sociedad Foral de Servicios Informáticos
3 x Gestión de Centrales del Añarbe, S.A. > Gestión de Centrales del Añarbe, S.A.
2 x ETS - Euskal Trenbide Sarea > Euskal Trenbide Sarea
2 x ITELAZPI, S.A. > ITELAZPI, S.A.
2 x LANTIK > LANTIK
2 x Departamento de Universidad, Innovación y Transformación Digital
2 x Aguas del Añarbe-Añarbeko Urak, S.A. > AGASA
2 x Instituto Foral de Bienestar Social > Instituto Foral de Bienestar Social
2 x Sociedad Fomento de San Sebastián > Sociedad Fomento de San Sebastián, S.A.
2 x BSTK FUNDAZIOA > BSTK FUNDAZIOA
2 x Sector Público > COMUNIDADES Y CIUDADES AUTÓNOMAS > Castilla - La Mancha
2 x Bilbao Ekintza, E.P.E.L. > Bilbao Ekintza, E.P.E.L.
```

## Cargos públicos (BOE, OCI, Congreso)

- días del BOE en caché: 5487
- personas: 2508 · actos del BOE: 6109
- actos del BOE leídos del 2011-12-17 al 2026-12-01
- personas con algo de cada fuente: {'boe': 2342, 'oci': 166}
- autorizaciones (OCI): 643
- actividades declaradas (Congreso): 0
- sociedades del mapa con un ex alto cargo autorizado: 23
- entidades del mapa con un diputado que declaró trabajar en ellas: 0
- órganos del mapa con quién los dirigió: 46
