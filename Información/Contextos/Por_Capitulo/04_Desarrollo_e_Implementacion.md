# Guía de redacción — Capítulo 4: Desarrollo e implementación de solución

**Destino de escritura:** `tex-thesis-template/contenido/04_desarrollo_e_implementacion.tex`. Este capítulo explica **qué se desarrolló y cómo**. El archivo LaTeX de trabajo contiene solo la estructura; reservar los resultados cuantitativos para el capítulo 5, que se abordará después.

**Lectura mínima:** `Indice.md`, `Contextos/01_Reglas_de_Escritura.md`, `Contextos/02_Contexto_Tecnico_y_Metodologia.md`, `Contextos/03_Casos_de_Uso.md`, `Contextos/04_Contexto_Pipeline_CDC.md` y `Contextos/06_Mapa_de_Evidencia_y_Fichas.md`. Para detalles de implementación, leer los archivos de `Desarrollos/` indicados abajo. Los `.ipynb` **no se ejecutan**: solo se inspeccionan sus celdas de código y documentación. Del PDF CDC utilizar únicamente la sección «Manual de creación»; las secciones posteriores de datasets no forman parte de esta descripción.

## Infraestructura e ingesta

| Sección | Instrucción y fuente |
|---|---|
| 4.1 y 4.1.1 Entorno | Tomar Python 3.12, memoria y almacenamiento informados del contexto técnico. Distinguir la capacidad histórica del entorno de una configuración actual comprobada. No inventar el servicio que alojó Jupyter. |
| 4.1.2 Notebooks | Describir la estructura general —librerías, funciones, fuentes, Profiling, Pre-Cleaning, Blending, Post-Cleaning, Transformation y, cuando está presente, Data Quality— y aclarar las variaciones por caso. No todos los notebooks incluyen una sección explícita de Data Quality; esto se revisará al desarrollar el capítulo. Inspeccionar estáticamente los seis `.ipynb`; no describir etapas vacías como operaciones realizadas. |
| 4.2 y 4.2.1 ADI | Exponer la conexión SAP–BigQuery y la configuración de tareas en AecorSoft Data Integrator según `Contextos/04_Contexto_Pipeline_CDC.md` y la sección «Manual de creación» de `Desarrollos/PROCESO EXTRACCIÓN CDC.pdf`. Nelson las implementó; no son un diseño pendiente. No se contará con acceso a la VM. |
| 4.2.2 CDC | Explicar la creación de varias tareas `Table CDC Group` para las tablas usadas en los notebooks. `CDHDR` y `CDPOS` usaron Append; `KNA1`, `KNB1`, `KNVV`, `TVV1T`, `MARA`, `MARC`, `MSTA`, `KNVK`, `ADR6`, `ADCP` y `USR21` usaron Merge. No inferir nombres de tareas ni agrupaciones exactas. |
| 4.2.3 Programación | Describir `Replication Cron`, carga inicial y captura de cambios conforme al procedimiento. Aunque el título inmutable menciona «orquestación del flujo ETL», no afirmar que los notebooks o controles de calidad se ejecutaban automáticamente. |

## Casos de uso: fuente primaria de desarrollo

Para cada caso describir objetivo, tablas o extractos, selección de campos, reglas, claves de unión, transformaciones y salida preparada. Utilizar `Contextos/03_Casos_de_Uso.md` como síntesis y confirmar los detalles mediante **lectura estática** del archivo señalado.

| Sección | Archivo de desarrollo | Atención especial |
|---|---|---|
| 4.3.1 Holdings | `Desarrollos/NS_HOM_HOL.ipynb` | Distinguir estandarización de `BEZEI`, relaciones `KUNNR`/`KNRZE` y validación de negocio no demostrada. |
| 4.3.2 Centros de beneficio | `Desarrollos/NS_RES_CEBE.ipynb` | Este desarrollo lee extractos de datos; no describirlo como consulta directa a BigQuery. Separar diagnóstico de un rediseño aplicado en QA o PRD. |
| 4.3.3 Vistas de materiales | `Desarrollos/NS_VST_MAT.ipynb` | Explicar `MARA`, `MARC`, `MSTA`, las claves organizacionales y el diccionario de letras (`PSTAT`/`STATM`). No llamar inconsistencia a toda vista ausente. |
| 4.3.4 Contactos | `Desarrollos/NS_CNT_BP.ipynb` | Las fuentes del caso son `KNVK` y `ADR6`; `KNVV` es otra tabla. Detallar reglas de formato, completitud y duplicidad sin declarar una unificación de identidad ya resuelta. |
| 4.3.5 Transacciones | `Desarrollos/NS_AUD_TRX.ipynb` | Describir `CDHDR`, `CDPOS`, `ADCP`, `USR21` y la tabla de modificaciones observadas. **No se hizo** cruce con matriz de permisos. Mantener el título inmutable como estructura, pero no presentar el caso como evaluación de roles o desviaciones de seguridad. |
| 4.3.6 Cambios en `KNA1` | `Desarrollos/NS_AUD_KNA1.ipynb` | Describir el vínculo entre documentos de cambio y maestro de clientes, los campos usados y la salida preparada para consulta. No afirmar funcionamiento o frecuencia de un dashboard sin comprobarlo. |

## Salidas (4.4)

- **4.4.1 Excel:** identificar únicamente exportaciones o matrices observables en el código y explicar qué permite revisar cada una. Una hoja o archivo generado no acredita que la inconsistencia haya sido corregida en SAP.
- **4.4.2 Looker Studio:** Nelson informó el uso de dashboards, aunque hoy no tiene acceso a ellos. Reservar lugares para capturas o imágenes de ejemplo que aportará posteriormente y rotularlas según lo que realmente representen. Una imagen de ejemplo no verifica actualización continua, cobertura total ni tiempos de respuesta.

## Comprobación antes de cerrar el capítulo

- Ningún `.ipynb` fue ejecutado para redactar o verificar cifras.
- Las tareas CDC se narran como implementadas, pero sin inventar métricas ni estado actual de la VM.
- El caso de transacciones no afirma un cruce con matriz de permisos.
- Toda cifra que se incorpore debe vincularse a un dataset, período y cálculo identificables; las cifras no verificadas permanecen fuera de este capítulo.
