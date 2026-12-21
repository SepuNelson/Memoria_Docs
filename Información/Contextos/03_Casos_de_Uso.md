---
id: CTX-03
version: 2.1
fecha_actualizacion: 2026-09-25
---

# Casos de uso

## CU-01 Homologación de holdings

Busca consolidar la clasificación de grupos económicos utilizada por distintas líneas de negocio. Emplea datos de clientes, sociedades, áreas de ventas y textos de grupos mediante `KNA1`, `KNB1`, `KNVV` y `TVV1T`. El desarrollo contempla la separación y estandarización de la denominación `BEZEI`, la comparación de textos similares y uniones entre las cuatro tablas. Las revisiones se enfocan en clientes `KUNNR` con denominaciones distintas y en relaciones `KNRZE` cuyos clientes presentan denominaciones diferentes. La asociación final con un holding requiere validación de negocio.

## CU-02 Centros de beneficio

Analiza la asociación entre clientes y estructuras de imputación de los negocios de medios de pago. Utiliza `KNA1`, `KNB1` y `KNVV`. El desarrollo contempla la unión de datos de sociedad y área de ventas, y controles sobre `KVGR2`, `KVGR3`, `KUNNR` y `KNRZE`. El análisis documenta la situación actual como insumo para rediseñar la estructura; la aplicación del modelo propuesto en QA o PRD debe confirmarse por separado.

## CU-03 Vistas de materiales

Analiza la presencia y consistencia de vistas asociadas a materiales mediante `MARA`, `MARC` y `MSTA`. El desarrollo contempla la normalización de `MATNR`, uniones con datos generales y de centro, análisis separados por material, centro y organización de ventas, y el pivoteo de indicadores de vistas para facilitar su revisión. Las reglas de interpretación de vistas fueron entregadas previamente como un diccionario de equivalencias entre letras y vistas. Una secuencia como `ABC` indica extensión a las vistas identificadas por `A`, `B` y `C`; no constituye una vista única. En el desarrollo, `PSTAT` se interpreta por presencia de letras y `STATM` se asocia a una vista mediante el diccionario.

Las equivalencias registradas son: `A` preparación de trabajo; `B` contabilidad financiera; `C` clasificación; `D` planificación de necesidades; `E` compras; `F` medio auxiliar de fabricación; `G` cálculo del coste; `K` datos básicos; `L` almacenamiento; `P` pronóstico; `Q` gestión de calidad; `S` gestión de almacenes; `V` comercial; `X` stocks de centro; `Z` stocks de almacén. Para `STATM` también se registra `0` como Oil. La presencia de una letra acredita la vista correspondiente; no implica que todas las vistas deban existir para todos los materiales.

## CU-04 Gestión de contactos

Analiza personas de contacto asociadas a clientes para identificar problemas de completitud, formato y duplicidad. Utiliza `KNVK` y `ADR6` y se relaciona con la transición hacia Business Partner y Salesforce. `KNVK` es la tabla de contactos utilizada en este desarrollo; no debe confundirse con `KNVV`, que corresponde a datos de área de ventas y se usa en otros casos. El desarrollo contempla controles de formato de teléfono y correo, ausencia de ambos medios de contacto y duplicidad de correo, teléfono o código de contacto. Se trata de un diagnóstico para orientar una futura unificación; no se ha confirmado una resolución de identidad ni una transformación de salida.

## CU-05 Auditoría de transacciones y usuarios

Consolida documentos de cambio y atributos de usuario para estudiar acciones observadas en un conjunto acotado de usuarios y transacciones. Utiliza `CDHDR`, `CDPOS`, `ADCP` y `USR21`; el desarrollo contempla la unión de `ADCP` con `USR21` mediante `PERSNUMBER` y la normalización de identificadores de usuario. No se contó con la matriz teórica de permisos y no se realizó un cruce con ella; por tanto, el resultado es una auditoría de modificaciones observadas, no una evaluación de autorizaciones. El filtro por fecha limita el volumen extraído; no sustituye las claves de unión de los documentos de cambio.

## CU-06 Auditoría de KNA1

Construye una vista de las modificaciones realizadas sobre el maestro de clientes. Relaciona `CDHDR` y `CDPOS` con `KNA1` para consultar usuario, transacción, campo, valores y período. El desarrollo contempla la normalización de `OBJECTID` y `KUNNR` antes de relacionar cambios con clientes, y propone filtrar por usuario, fecha, petición de borrado, bloqueo central y grupo de cuentas. Nelson informó el uso de dashboards de Looker Studio, pero hoy no conserva acceso a ellos; la frecuencia de actualización y las métricas de uso no están verificadas. Las imágenes de ejemplo se incorporarán posteriormente.

## CU-07 Tareas CDC

Nelson configuró varias tareas CDC desde SAP hacia BigQuery mediante AecorSoft Data Integrator en una máquina virtual de Copec, cubriendo las tablas utilizadas en los desarrollos de las actividades 1 a 6. `CDHDR` y `CDPOS` se configuraron en Append para conservar el historial de auditoría; las demás tablas identificadas en esos desarrollos se configuraron en Merge para mantener su estado actualizado. El desarrollo incluyó tareas de tipo `Table CDC Group`, la selección del origen SAP y el destino BigQuery, la activación del log CDC, la programación, la carga inicial, el guardado y la ejecución. No se dispone aquí de métricas ni datos replicados.

## Regla común

Cada caso debe explicar problema, fuentes, transformaciones, reglas y limitaciones. Los conteos y hallazgos se mantienen fuera de este archivo porque dependían del dataset y de las condiciones bajo las cuales fueron obtenidos. Los notebooks se revisan como registro del desarrollo, sin ejecutarlos.
