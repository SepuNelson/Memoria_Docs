---
id: CTX-04
version: 3.1
fecha_actualizacion: 2026-09-25
estado: implementado_documentado_sin_metricas
---

# Contexto de las tareas CDC

## Propósito

Nelson configuró y ejecutó varias tareas CDC desde SAP hacia BigQuery mediante AecorSoft Data Integrator en una máquina virtual de Copec. Estas tareas se crearon para las tablas utilizadas en los desarrollos de las actividades 1 a 6. `CDHDR` y `CDPOS` se configuraron en Append para conservar cambios de auditoría; las demás tablas identificadas se configuraron en Merge para mantener datos actualizados. El procedimiento de implementación se resume a continuación. No se dispone aquí de datos replicados ni métricas de ejecución por tarea.

**Nota interna para el LLM:** Nelson no tendrá acceso a la VM de Copec para visualizar o administrar las tareas. Este contexto se basa en el procedimiento que implementó y en las tablas identificadas mediante lectura de los notebooks. No pedir acceso futuro ni presentar las tareas como teóricas; tampoco trasladar esta limitación literalmente a la memoria.

**Procedencia de las afirmaciones:** Nelson confirmó la implementación, la existencia de varias tareas y la asignación Append para `CDHDR`/`CDPOS` y Merge para las demás tablas identificadas. La sección «Manual de creación» de `Desarrollos/PROCESO EXTRACCIÓN CDC.pdf` documenta los pasos de configuración que realizó; sus capturas son ejemplos del procedimiento y no un inventario de las tareas, nombres, agrupaciones, fechas ni resultados particulares de Nelson. El inventario de tablas proviene de la lectura estática de los seis notebooks.

## Procedimiento implementado

### Paso 1 Crear las tareas

Se abrió el asistente de creación desde la opción `New` de AecorSoft Data Integrator para configurar las tareas necesarias.

### Paso 2 Definir las propiedades

Se asignó un nombre a cada tarea y se seleccionó `Table CDC Group` como tipo.

### Paso 3 Seleccionar el origen

Se seleccionó la conexión SAP correspondiente, se buscaron las tablas técnicas requeridas y se agregaron a las tareas. En conjunto, las tareas cubrieron las tablas utilizadas en las actividades 1 a 6; una tarea podía agrupar varias tablas. Las tablas identificadas mediante lectura de esos desarrollos son `KNA1`, `KNB1`, `KNVV`, `TVV1T`, `MARA`, `MARC`, `MSTA`, `KNVK`, `ADR6`, `CDHDR`, `CDPOS`, `ADCP` y `USR21`. La agrupación exacta por tarea no forma parte de la información disponible.

### Paso 4 Configurar el destino

Se seleccionó la conexión y el dataset de la capa Raw en BigQuery. Se activó `Use Primary Key Constraint` para que ADI utilizara las claves primarias de las tablas SAP durante el tratamiento de actualizaciones y eliminaciones.

### Paso 5 Inicializar CDC

Se revisaron los identificadores de las tareas, las tablas seleccionadas y sus metadatos. Se utilizó `Create CDC log table` para crear el mecanismo de control de deltas en SAP destinado a registrar eventos `INSERT`, `UPDATE` y `DELETE`.

### Paso 6 Configurar la replicación

Se configuró el comportamiento de replicación según el propósito de cada tarea. Se utilizaron dos modalidades:

- Merge (`Automerge` o `Upsert`), para actualizar en BigQuery el estado vigente de cada clave primaria.
- Append (`Append Mode`), para agregar los eventos de cambio y conservar su historial con fines de auditoría.

También se definió `Replication Cron` y se revisaron parámetros de conversión de datos, extracción, carga inicial completa y tratamiento de fechas SAP. La asignación de modalidad por tabla se conoce:

| Modalidad | Tablas identificadas | Finalidad |
|---|---|---|
| Append | `CDHDR`, `CDPOS` | Conservar los cambios para auditoría. |
| Merge | `KNA1`, `KNB1`, `KNVV`, `TVV1T`, `MARA`, `MARC`, `MSTA`, `KNVK`, `ADR6`, `ADCP`, `USR21` | Mantener el estado actualizado. |

Esta clasificación no permite inferir cuántas tareas se crearon ni cómo se agruparon las tablas dentro de cada una.

### Paso 7 Guardar y ejecutar

Se guardaron las configuraciones mediante `Save` y se ejecutaron las tareas mediante `Run`. El procedimiento contempló la carga inicial y la posterior captura de cambios según la configuración establecida para cada tarea.

## Componentes confirmados

- El origen corresponde a un sistema SAP.
- El destino corresponde a BigQuery.
- Se utiliza AecorSoft Data Integrator.
- Se implementaron varias tareas de tipo `Table CDC Group` para las tablas usadas en las actividades 1 a 6.
- El destino corresponde a una capa Raw.
- Se utilizan claves primarias para gestionar cambios.
- Las tareas contemplan carga inicial y captura de deltas.
- La frecuencia se define mediante `Replication Cron`.
- `CDHDR` y `CDPOS` utilizan Append; las otras tablas identificadas utilizan Merge.

## Información aún no verificada

- Identificadores de las tareas, agrupación exacta de tablas por tarea y datasets de destino específicos.
- Volumen de datos replicados.
- Resultados de rendimiento, latencia o calidad.
- Historial de ejecuciones y errores.
- Evidencia de reconciliación entre SAP y BigQuery.
- Parámetros técnicos particulares de cada tarea no descritos en el procedimiento disponible.
- Resultados producidos por Automerge o Append Mode.

Esta información no puede establecerse con los materiales disponibles y no debe inferirse ni presentarse como resultado comprobado.
