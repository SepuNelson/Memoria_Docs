# Guía de redacción — Capítulo 3: Propuesta de solución

**Destino de escritura:** `tex-thesis-template/contenido/03_propuesta_de_solucion.tex`. Explicar aquí el diseño lógico y el procedimiento común; reservar el detalle de lo construido para el capítulo 4 y las cifras para el capítulo 5, que se trabajará después.

**Lectura mínima:** `Indice.md`, `Contextos/00_Contexto_General.md`, `Contextos/01_Reglas_de_Escritura.md`, `Contextos/02_Contexto_Tecnico_y_Metodologia.md`, `Contextos/03_Casos_de_Uso.md` y `Contextos/04_Contexto_Pipeline_CDC.md`. El archivo LaTeX de trabajo contiene solo la estructura; no debe presumirse una ejecución programada de notebooks ni monitoreo continuo.

**Orientación de la plantilla:** este capítulo debe mostrar el aporte propio: decisiones de diseño, método adoptado y razón de cada componente. Usar figuras o tablas solo cuando aclaren el flujo, con número, título, fuente y referencia desde el texto; no reutilizar las figuras de ejemplo de la plantilla como evidencia del proyecto.

## Instrucciones por sección

| Sección | Qué desarrollar y de dónde obtenerlo |
|---|---|
| 3.1 Flujo e ingesta | Mostrar conceptualmente SAP → tareas CDC de ADI → BigQuery → análisis de calidad y auditoría → reportes. Aclarar que hubo varios datasets y que el caso de centros de beneficio utilizó extractos; no dibujar una única ruta de datos obligatoria para todos los casos. Diferenciar la ingesta CDC implementada de un monitoreo de calidad continuo no demostrado. |
| 3.2 Entorno | Describir componentes y responsabilidades, no una topología de red o servicios GCP no documentados. El destino analítico es BigQuery; no asumir qué servicio alojó Jupyter. |
| 3.2.1 GCP y fuentes | Explicar origen de datos, conjuntos analíticos y capa Raw como parte del diseño. SAP ECC corresponde al contexto original; los datasets de S/4HANA se prevén para una etapa posterior. No fijar nombres, ambientes o fechas de un dataset como si fueran universales. |
| 3.2.2 Arquitectura de software | Presentar separación entre adquisición, preparación, integración, transformación, evaluación y consumo. Las tareas CDC tienen Append para `CDHDR`/`CDPOS` y Merge para las demás tablas identificadas. No afirmar que un orquestador ejecute automáticamente los notebooks. |
| 3.3 Fase 0: Data Profiling | Definir inspección de tipos, claves, nulos, cardinalidad, distribuciones y relaciones. El objetivo es comprender cada fuente antes de aplicar reglas. |
| 3.4 Fase 1: Data Pre-Cleaning | Describir normalizaciones dentro de cada fuente, como tratamiento de vacíos, códigos y formatos; indicar que las operaciones concretas dependen del caso. |
| 3.5 Fase 2: Data Blending | Explicar uniones, claves, granularidad y cardinalidad esperada. La elección de *join* se documenta por caso, no se impone una sola unión a todos los desarrollos. |
| 3.6 Fase 3: Data Post-Cleaning | Describir la revisión de duplicaciones o contradicciones que emergen después de integrar fuentes. No atribuir cambios a un notebook si su sección correspondiente no realiza operaciones. |
| 3.7 Fase 4: Data Transformation | Explicar preparación de matrices, columnas interpretables y estructuras para Excel o Looker Studio. No confundir una salida analítica con una corrección escrita en SAP. |
| 3.8 Fase 5: Data Quality | Definir reglas por dominio, población aplicable y clasificación de hallazgos. Señalar que Data Quality atraviesa las fases anteriores aunque se presente al final del flujo. No prometer una medición general pre/post sin datos comparables. |

## Comprobación antes de cerrar el capítulo

- El diseño se puede comprender sin atribuir una ejecución nueva a los notebooks; estos se leen, no se ejecutan.
- No se presenta como implementada una orquestación o alerta de calidad que no consta en los desarrollos.
- El capítulo conserva la diferencia entre procedimiento previsto, componentes implementados y validaciones pendientes.
