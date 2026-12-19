# Estado de la última ingesta

Generado automáticamente por el workflow «Instantánea de datos».
Dice qué fuentes respondieron y qué aportaron al mapa publicado.

- Ejecución: `50475163531` · 2026-12-19T12:05:54Z

## Fuentes que no aportaron

```
### cnmv (código 1)
{"url": "https://www.cnmv.es/portal/Consultas/derechosvoto/ps_ac_ini.aspx?nif=A20001020", "detalle": "Server disconnected without sending a response.", "event": "cnmv: p\u00e1gina no disponible", "level": "warning", "timestamp": "2026-12-19T10:52:29.308055Z"}
{"url": "https://www.cnmv.es/portal/Consultas/derechosvoto/ps_ac_ini.aspx?nif=A28092583", "detalle": "Server disconnected without sending a response.", "event": "cnmv: p\u00e1gina no disponible", "level": "warning", "timestamp": "2026-12-19T10:53:29.067761Z"}
{"url": "https://www.cnmv.es/portal/Consultas/derechosvoto/ps_ac_ini.aspx?nif=A28212264", "detalle": "Server disconnected without sending a response.", "event": "cnmv: p\u00e1gina no disponible", "level": "warning", "timestamp": "2026-12-19T10:54:29.297784Z"}
{"fuente": "cnmv", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-12-19T10:54:29.298922Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-12-19T10:54:29.299087Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-12-19T10:54:29.299152Z"}

### cnmv-consejos (código 1)
{"url": "https://www.cnmv.es/portal/Consultas/derechosvoto/ps_ac_ini.aspx?nif=A84236934", "detalle": "Server disconnected without sending a response.", "event": "cnmv: p\u00e1gina no disponible", "level": "warning", "timestamp": "2026-12-19T11:53:50.368751Z"}
{"nif": "A84236934", "event": "cnmv: la CNMV no reconoce el NIF", "level": "warning", "timestamp": "2026-12-19T11:53:50.368954Z"}
{"desde": "A08000143", "event": "cnmv: tope de tiempo; quedan cotizadas sin leer", "level": "warning", "timestamp": "2026-12-19T11:53:50.368992Z"}
{"fuente": "cnmv", "documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta terminada", "level": "info", "timestamp": "2026-12-19T11:53:50.369826Z"}
{"documentos_nuevos": 0, "documentos_repetidos": 0, "entidades": 0, "aristas": 0, "registros_descartados": 0, "errores": 0, "event": "ingesta completada", "level": "info", "timestamp": "2026-12-19T11:53:50.369975Z"}
{"errores": 0, "event": "la ingesta no produjo nada", "level": "error", "timestamp": "2026-12-19T11:53:50.370032Z"}

```

## Aporte al volcado

| fuente | entidades en el mapa |
| --- | ---: |
| Base de Datos Nacional de Subvenciones | 628 |
| Boletín Oficial del Estado | 2342 |
| Comisión Nacional del Mercado de Valores | **0 — no aportó** |
| Congreso de los Diputados | 1477 |
| Oficina de Conflictos de Intereses | 341 |
| Plataforma de Contratación del Sector Público | 2753 |
| Senado | 28 |
| Tribunal de Cuentas | 629 |

## Territorio de los organismos

- del Estado: 404
- con comunidad: 2647
- **sin clasificar: 176**

Jerarquías más repetidas entre los sin clasificar (para afinar
`ingest/sinapsis_ingest/territorio.py`):

```
6 x Servicios de La Comarca de Pamplona S.A.
4 x FUNDACION PUBLICA MIGUEL SERVET
3 x ITELAZPI, S.A. > ITELAZPI, S.A.
3 x Sector Público > OTRAS ENTIDADES DEL SECTOR PÚBLICO > MUTUAS DE ACCIDENTES DE TRABAJO COLABORADORAS DE LA SEGURIDAD SOCIAL > ASEPEYO
3 x IZFE - Sociedad Foral de Servicios Informáticos > IZFE - Sociedad Foral de Servicios Informáticos
3 x Gestión de Centrales del Añarbe, S.A. > Gestión de Centrales del Añarbe, S.A.
2 x ETS - Euskal Trenbide Sarea > Euskal Trenbide Sarea
2 x Patronato Municipal de Deportes de Donostia/San Sebastián > Patronato Municipal de Deportes de Donostia/San Sebastián
2 x LANTIK > LANTIK
2 x BIDEGI, S.A. > BIDEGI Agencia Guipuzcoana de Infraestructuras
2 x Aguas del Añarbe-Añarbeko Urak, S.A. > AGASA
2 x Departamento de Universidad, Innovación y Transformación Digital
2 x ZUGAZTEL, M. P., S. A. > ZUGAZTEL, M. P., S. A.
2 x Instituto Foral de Bienestar Social > Instituto Foral de Bienestar Social
2 x Sociedad Fomento de San Sebastián > Sociedad Fomento de San Sebastián, S.A.
```

## Cargos públicos (BOE, OCI, Congreso)

- días del BOE en caché: 5498
- personas: 2891 · actos del BOE: 6109
- actos del BOE leídos del 2011-12-17 al 2026-12-01
- personas con algo de cada fuente: {'boe': 2342, 'congreso': 435, 'oci': 166}
- autorizaciones (OCI): 643
- actividades declaradas (Congreso): 1196
- sociedades del mapa con un ex alto cargo autorizado: 11
- entidades del mapa con un diputado que declaró trabajar en ellas: 4
- órganos del mapa con quién los dirigió: 32
