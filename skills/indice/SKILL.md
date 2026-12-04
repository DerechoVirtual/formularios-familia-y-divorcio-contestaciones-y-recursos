---
name: indice
description: "Índice de los 37 formularios de Familia: separación, divorcio y medidas — Contestaciones y oposiciones y Recursos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Familia: separación, divorcio y medidas — Contestaciones y oposiciones y Recursos: índice de formularios

> Plugin `formularios-familia-y-divorcio-contestaciones-y-recursos` · 37 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las crisis matrimoniales: separación y divorcio de mutuo acuerdo o contencioso, nulidad matrimonial, convenio regulador, medidas provisionales y definitivas y su modificación, pensión compensatoria, uso de la vivienda familiar y su ejecución, con especialidades forales. Los asuntos de los hijos y la economía familiar tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-familia-y-divorcio-contestaciones-y-recursos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-familia-y-divorcio`: Demandas y solicitudes I
- `formularios-familia-y-divorcio-demandas-2`: Demandas y solicitudes II
- `formularios-familia-y-divorcio-demandas-3`: Demandas y solicitudes III
- `formularios-familia-y-divorcio-demandas-4`: Demandas y solicitudes IV
- `formularios-familia-y-divorcio-tramite`: Escritos de trámite
- `formularios-familia-y-divorcio-documentos`: Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

### Contestaciones, oposiciones y alegaciones (31)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0001 | Contestación a demanda de divorcio reconviniendo por la prestación compensatoria del Derecho catalán | `contestacion-demanda-divorcio-reconviniendo-prestacion-civ-0001` |
| CIV-0025 | Contestación a la demanda de modificación de medidas por cambio de domicilio del progenitor custodio | `contestacion-demanda-modificacion-medidas-cambio-civ-0025` |
| CIV-0031 | Contestación a la reconvención que pide indemnización por el artículo 98 del Código Civil | `contestacion-reconvencion-pide-indemnizacion-articulo-civ-0031` |
| CIV-0032 | Contestación a la reconvención que pide prestación compensatoria según el Derecho catalán | `contestacion-reconvencion-pide-prestacion-civ-0032` |
| CIV-0034 | Contestación a divorcio con medidas y reconvención de alimentos a hijo mayor, Derecho catalán | `contestacion-divorcio-medidas-reconvencion-alimentos-civ-0034` |
| CIV-0035 | Contestación a la reconvención de pensión compensatoria alegando que no hay desequilibrio económico | `contestacion-reconvencion-pension-compensatoria-civ-0035` |
| CIV-0036 | Contestación a la reconvención de pensión compensatoria por larga separación de hecho sin ayuda | `contestacion-reconvencion-pension-compensatoria-larga-civ-0036` |
| CIV-0037 | Contestación a divorcio contencioso con reconvención de pensión compensatoria, Derecho catalán | `contestacion-divorcio-contencioso-reconvencion-pension-civ-0037` |
| CIV-0039 | Contestación a divorcio contencioso con medidas propuestas y reconvención de alimentos a hijo mayor | `contestacion-divorcio-contencioso-medidas-propuestas-civ-0039` |
| CIV-0040 | Contestación a demanda contenciosa de separación con reconvención de divorcio y medidas definitivas | `contestacion-demanda-contenciosa-separacion-civ-0040` |
| CIV-0041 | Contestación a divorcio contencioso con medidas propuestas y reconvención de pensión compensatoria | `contestacion-divorcio-contencioso-medidas-propuestas-civ-0041` |
| CIV-0049 | Oposición oral al desahucio por precario de la vivienda familiar alegando fraude de ley | `oposicion-oral-desahucio-precario-vivienda-familiar-civ-0049` |
| CIV-0051 | Oposición a la solicitud de declarar un gasto extraordinario no previsto en las medidas | `oposicion-solicitud-declarar-gasto-extraordinario-no-civ-0051` |
| CIV-0074 | Contestación a la demanda de divorcio que pide modificar las medidas fijadas en la separación previa | `contestacion-demanda-divorcio-pide-modificar-medidas-civ-0074` |
| CIV-0085 | Contestación a la demanda de nulidad matrimonial con oposición | `contestacion-demanda-nulidad-matrimonial-oposicion-civ-0085` |
| CIV-0086 | Contestación a la demanda de nulidad matrimonial con allanamiento | `contestacion-demanda-nulidad-matrimonial-allanamiento-civ-0086` |
| CIV-0093 | Escrito de oposición a la ejecución de medidas definitivas de familia | `escrito-oposicion-ejecucion-medidas-definitivas-familia-civ-0093` |
| CIV-0108 | Contestación a la demanda de modificación de medidas de un proceso matrimonial (Derecho catalán) | `contestacion-demanda-modificacion-medidas-proceso-civ-0108` |
| CIV-0246 | Contestación a la demanda de disolución del régimen matrimonial que impugna su determinación | `contestacion-demanda-disolucion-regimen-matrimonial-civ-0246` |
| CIV-0268 | Contestación a la demanda sobre los derechos del artículo 160 del Código Civil | `contestacion-demanda-sobre-derechos-articulo-160-civ-0268` |
| CIV-0286 | Oposición a la reclamación de actualización de pensiones fijadas judicialmente | `oposicion-reclamacion-actualizacion-pensiones-fijadas-civ-0286` |
| CIV-0323 | Contestación del Ministerio Fiscal a la demanda de separación matrimonial contenciosa | `contestacion-ministerio-fiscal-demanda-separacion-civ-0323` |
| CIV-0324 | Contestación a la reconvención del cónyuge demandado en separación matrimonial contenciosa | `contestacion-reconvencion-conyuge-demandado-separacion-civ-0324` |
| CIV-0328 | Contestación a demanda de separación con hijo menor y mayor conviviente, y reconvención de divorcio | `contestacion-demanda-separacion-hijo-menor-mayor-civ-0328` |
| CIV-0333 | Oposición a la eficacia civil de sentencia canónica de nulidad sin petición de medidas | `oposicion-eficacia-civil-sentencia-canonica-nulidad-civ-0333` |
| CIV-0348 | Contestación que pide seguir el divorcio por mutuo acuerdo aportando convenio regulador | `contestacion-pide-seguir-divorcio-mutuo-acuerdo-civ-0348` |
| CIV-2209 | Contestación con reconvención a la demanda de divorcio y petición de medidas provisionales | `contestacion-reconvencion-demanda-divorcio-peticion-civ-2209` |
| CIV-2210 | Contestación a la demanda de separación con reconvención que pide el divorcio | `contestacion-demanda-separacion-reconvencion-pide-civ-2210` |
| CIV-2224 | Contestación oponiendo justa causa a la demanda de los abuelos para relacionarse con los nietos | `contestacion-oponiendo-justa-causa-demanda-abuelos-civ-2224` |
| CIV-2226 | Contestación que pide un régimen de relación con los abuelos más limitado que el solicitado | `contestacion-pide-regimen-relacion-abuelos-mas-civ-2226` |
| CIV-2232 | Contestación a la demanda que reclama la mitad de los bienes adquiridos durante la convivencia | `contestacion-demanda-reclama-mitad-bienes-adquiridos-civ-2232` |
### Recursos (6)

| Código | Formulario | Skill |
|---|---|---|
| CIV-2208 | Recurso de apelación contra sentencia que deniega la separación o divorcio, invocando la nueva ley | `recurso-apelacion-contra-sentencia-deniega-separacion-civ-2208` |
| CIV-2245 | Recurso de reposición contra el auto que inadmite la reconvención sobre pensión compensatoria | `recurso-reposicion-contra-auto-inadmite-reconvencion-civ-2245` |
| CIV-2246 | Recurso de apelación para que se suprima la pensión compensatoria fijada en la sentencia | `recurso-apelacion-suprima-pension-compensatoria-fijada-civ-2246` |
| CIV-2247 | Recurso de apelación contra las medidas acordadas en la sentencia de separación o divorcio | `recurso-apelacion-contra-medidas-acordadas-sentencia-civ-2247` |
| CIV-2311 | Recurso ante la Dirección General de los Registros contra la resolución de un Consulado | `recurso-ante-direccion-general-registros-contra-civ-2311` |
| CIV-2313 | Recurso ante la DGRN contra la denegación de inscribir la nacionalidad por opción | `recurso-ante-dgrn-contra-denegacion-inscribir-civ-2313` |
