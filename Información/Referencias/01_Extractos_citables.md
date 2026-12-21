# Extractos citables para la memoria

Archivo de trabajo. No es texto de la memoria. Complementa `00_Indice_de_fuentes.md`.

Cada extracto es una cita corta, en el idioma de la fuente, con la página del PDF guardado en esta carpeta. La glosa en español dice para qué afirmación de la memoria alcanza. Una fuente de esta carpeta no demuestra un hecho de Copec.

Reglas de uso:

- Citar la frase y la página. No convertir un porcentaje de un proveedor en un resultado del caso.
- Si el PDF es una prepublicación, las páginas son las de ese archivo, no las de la revista.
- El libro DAMA-DMBOK no está en la carpeta. Para las seis dimensiones, la fuente usable es DAMA UK (2013), cruzada con DAMA NL (2020).
- Wang y Strong (1996) no tiene PDF aquí. Su definición de completitud se cita a través de DAMA NL, que la reproduce, o se consigue por la biblioteca.
- Abedjan, Golab y Naumann (2015) está en `bibliografia.bib` y no tiene PDF en esta carpeta.
- Las entradas de ejemplo de `bibliografia.bib` (las anteriores a `dama2013dimensiones` y las posteriores a `mohammed2025facets`) no pertenecen a esta memoria.

Claves BibTeX nuevas, además de las ya usadas en el capítulo 3: `christophides2020entity`, `mohammed2025facets`.

---

## 1. La calidad depende del uso

**Strong, Lee y Wang (1997).** `strong1997context`. Archivo: `1997 Strong Lee Wang Data Quality in Context.pdf`. *Communications of the ACM, 40*(5), 103–110. El PDF tiene 8 páginas; la página 2 del archivo corresponde al inicio del artículo.

> «We define a DQ problem as any difficulty encountered along one or more quality dimensions that renders data completely or largely unfit for use.» (p. 2 del PDF)

> «Using this definition, the characteristics of high-quality data (Table 1) consist of four categories: intrinsic, accessibility, contextual, and representational aspects.» (p. 2 del PDF)

La Tabla 1 del mismo PDF ubica *completeness* y *timeliness* en la categoría contextual, junto con *relevancy*, *value-added* y *amount of data*. *Accuracy* queda en la categoría intrínseca.

Sirve para el capítulo 2 y para la propuesta: la completitud de una vista de material, de un correo o de un centro de beneficio se juzga para el uso del frente, no como un vacío universal. El mismo párrafo usa la conversión de un sistema como ejemplo de momento en que la mala calidad se vuelve visible. Eso ambienta la migración, sin describir SAP.

No sirve para afirmar que el procedimiento midió la aptitud para el uso ni que corrigió los datos.

**Mohammed, Ehrlinger, Harmouch, Naumann y Srivastava (2025).** `mohammed2025facets`. Archivo: `2025 Mohammed Ehrlinger Harmouch Naumann Srivastava Five Facets of Data Quality Assessment.pdf`. *ACM SIGMOD Record, 54*(2), 18–27. El PDF tiene 10 páginas: la página 1 del archivo es la página 18 de la revista.

> «We propose five facets as ingredients to assess data quality: data, source, system, task, and human.» (p. 18 de la revista; p. 1 del PDF)

> «The task facet pertains to the specific use case and the context in which the data is employed. Thus, it inherently aligns with the “fitness for use” definition of DQ.» (p. 20 de la revista; p. 3 del PDF)

> «The human facet introduces a subjective view, while including the diverse groups that interact with the data, perform the task, and interpret the results.» (p. 20 de la revista; p. 3 del PDF)

Sirve para explicar por qué una marca en un notebook no cierra la evaluación. Falta la faceta de la tarea (la regla de negocio) y la faceta humana (quién valida el hallazgo). También sirve para no presentar la limpieza y la evaluación como la misma actividad: el resumen dice que, sin evaluación, no se puede juzgar si una limpieza tuvo éxito.

No sirve para afirmar que la memoria aplicó el marco de la AI Act ni que midió las cinco facetas.

**Gregório y Duncan (2026).** `gregorio2026guide`. Archivo: `2025 NPL Good Practice Guide Data Quality MS63.pdf`. NPL Report MS 63. La portada está fechada en marzo de 2026. El nombre del archivo conserva 2025.

> «A central theme of this guide is that data quality is inherently contextual.» (p. 4 del PDF)

> «Data quality is also inherently contextual, meaning that data suitable for one application may be inadequate for another.» (p. 9 del PDF)

Sirve como guía abierta de ISO/IEC 25012 cuando se explique que el mismo dato puede ser suficiente para un frente e insuficiente para otro. Citar el año 2026.

**Sadiq (ed.) (2013).** *Handbook of Data Quality: Research and Practice.* Springer. Archivo: `2013 The Handbook of Data Quality.pdf`. 440 páginas. Es una compilación de investigación. No es el manual de practitioner de Sebastian-Coleman.

En el capítulo de Redman, página 27 del PDF, el autor enumera por qué la mayoría de las organizaciones no sostiene un programa de calidad: el caso de negocio no está claro; intervienen cuestiones sociales, políticas y estructurales; los datos no se comportan como otros activos; y no está claro cómo la organización obtiene valor de ellos.

Sirve, con una cita breve, para el gobierno de datos del capítulo 2: un procedimiento técnico no reemplaza ese programa. No copiar capítulos. No usar el índice del libro (la entrada «fitness for use») como si fuera una definición.

---

## 2. Seis dimensiones, con la población que corresponde

**DAMA UK Working Group (2013).** `dama2013dimensiones`. Archivo: `2013 DAMA UK The Six Primary Dimensions for Data Quality Assessment.pdf`. 17 páginas. Las definiciones están en las páginas 8 a 14 del PDF.

Completitud, p. 8:

> «The proportion of stored data against the potential of “100% complete”.»

La referencia de esa medida son «business rules which define what “100% complete” represents». La nota al pie de la p. 9 añade: medir primero los datos críticos, porque la incompletitud de un dato no crítico puede no importar al negocio. Si el ítem es obligatorio, el 100 % de presencia todavía exige validez y exactitud.

Unicidad, p. 10:

> «No thing will be recorded more than once based upon how that thing is identified.»

La medida compara el número de cosas en el mundo real con el número de registros. La nota dice que la unicidad es el inverso de una evaluación de duplicación. El ejemplo del documento (Fred Smith y Freddy Smith) es un candidato, no una fusión ya decidida.

Oportunidad, p. 11:

> «The degree to which data represent reality from the required point in time.»

Validez, p. 12:

> «Data are valid if it conforms to the syntax (format, type, range) of its definition.»

Exactitud, p. 13:

> «The degree to which data correctly describes the “real world” object or event being described.»

La exactitud exige una referencia del mundo real o una fuente de terceros considerada confiable. La validez es condición relacionada, porque un valor exacto tiene que ser el valor correcto y, además, estar bien representado.

Consistencia, p. 14:

> «The absence of difference, when comparing two or more representations of a thing against a definition.»

El propio documento advierte que puede haber consistencia sin validez y sin exactitud.

Sirve para separar, en los seis frentes, presencia, formato, contradicción entre fuentes, candidato a duplicado y correspondencia con el mundo real. La ausencia de una letra de vista es completitud solo si una regla de negocio declara esa vista exigible. Un correo vacío es completitud. Un correo presente que no cumple el patrón es validez. El desarrollo de contactos mezcla esas dos marcas: ver el diagnóstico.

No sirve para presentar estas seis medidas como porcentajes ya calculados en la memoria. Pipino describe la forma de la métrica; los notebooks marcan filas.

**Black y van Nederpelt (2020), dimensiones.** `black2020dimensiones`. Archivo: `2020 DAMA NL Dimensions of Data Quality Research Paper v1.2.pdf`. Versión 1.2, 3 de septiembre de 2020. En la p. 54 del PDF, bajo «11.1 Definitions», conviven varias definiciones de *completeness*:

- DAMA 2017: «Refers to whether all required data is present.»
- DAMA UK 2013: «The proportion of stored data against the potential of “100% complete”.»
- Wang 1996, reproducida ahí: «The extent to which data are of sufficient breadth, depth, and scope for the task at hand.»

Sirve para no tratar como sinónimos «dato requerido», «campo poblado» y «dato suficiente para la tarea». La tercera formulación es la que justifica el diccionario de vistas y la regla de aplicabilidad. Citar a Wang (1996) solo como definición recogida por DAMA NL, mientras no esté el artículo de 1996.

**Black y van Nederpelt (2020), selección.** `black2020seleccion`. Archivo: `2020 DAMA NL How to Select the Right Dimensions of Data Quality.pdf`. Versión 1.1, 14 de noviembre de 2020.

> «Determine the category of the data. Examples of data categories are master data, reference data, transactional data, basic registers, and statistical output. Determine which dimensions are important for the data category.» (p. 10 del PDF)

Definiciones del apéndice, p. 16 del PDF:

> «Traceability. Data. The degree to which data lineage is available.»

> «Uniqueness. Objects. The degree to which objects (of the real world) occur only once as a record in a data file.»

La Tabla 4 (pp. 18–20 del PDF) marca combinaciones distintas para datos maestros, de referencia y transaccionales. La traza y la unicidad no se aplican por igual a objetos y a registros.

Sirve para justificar que holdings, materiales y contactos no se midan con el mismo conjunto de dimensiones que los documentos de cambio. La auditoría de `CDHDR` y `CDPOS` aporta linaje del cambio observado. No es, por esa sola reconstrucción, una medida de oportunidad de la réplica CDC: esa oportunidad pediría un desfase medido, y no hay métrica de latencia.

---

## 3. Cómo se evalúa, y qué queda fuera de la evaluación

**Pipino, Lee y Wang (2002).** `pipino2002assessment`. Archivo: `2002 Pipino Lee Wang Data Quality Assessment.pdf`. *Communications of the ACM, 45*(4), 211–218.

> «Companies must deal with both the subjective perceptions of the individuals involved with the data, and the objective measurements based on the data set in question.» (p. 1 del PDF)

> «Objective assessments can be task-independent or task-dependent. Task-independent metrics reflect states of the data without the contextual knowledge of the application [...]. Task-dependent metrics, which include the organization’s business rules [...], are developed in specific application contexts.» (p. 1 del PDF)

> «The simple ratio measures the ratio of desired outcomes to total outcomes.» (p. 3 del PDF)

El mismo pasaje dice que completitud, consistencia y ausencia de error suelen tomar esa forma, y que 1 es el mejor puntaje y 0 el peor. La forma habitual resta de 1 la proporción de resultados indeseados.

Sirve para el capítulo 2 y, con cuidado, para el capítulo 5: una marca objetiva de fila puede convertirse en razón simple solo cuando están definidos el numerador, el denominador y si la regla es independiente de la tarea o depende de una regla de negocio. Hoy las marcas no están calculadas como esa razón. La percepción de las áreas usuarias sería la evaluación subjetiva, y no se hizo como cuestionario.

**Cichy y Rass (2019).** `cichy2019frameworks`. Archivo: `2019 Cichy Rass An Overview of Data Quality Frameworks.pdf`. *IEEE Access, 7*, 24634–24648. doi:10.1109/ACCESS.2019.2899751.

> «This paper surveys data quality frameworks in a comparative way regarding the definition, assessment, and improvement of data quality.» (p. 1 del PDF)

Sirve para mantener separados tres momentos: definir la dimensión y la población, evaluar, y mejorar. El procedimiento de la memoria cubre definición y evaluación. La mejora dentro de SAP queda en el negocio. PDCA, en los contextos, pide esa misma separación: Plan y Do están en el desarrollo; Check y Act dependen de validación que no consta como hecha.

**Ehrlinger y Wöß (2022).** `ehrlinger2022survey`. Archivo: `2022 Ehrlinger Woess Survey of Data Quality Measurement and Monitoring Tools.pdf`. *Frontiers in Big Data, 5*, 850611.

El catálogo de requisitos del artículo separa tres categorías: *data profiling*, medición de la calidad por dimensiones y métricas, y monitoreo continuo de la calidad (p. 2 del PDF).

Sirve para no llamar monitoreo a la programación de la réplica. El cron de CDC actualiza la copia. No ejecuta los notebooks ni alerta por una dimensión de calidad.

**Papastergios y Gounaris (2024).** `papastergios2024tools`. Archivo: `2024 Papastergios Gounaris Survey of Open-Source Data Quality Tools.pdf`. arXiv:2407.18649.

> «ISO/IEC 25012 Standard defines a data quality model with fifteen such dimensions, setting the requirements a data product should meet.» (p. 1 del PDF)

El artículo muestra que una función de una herramienta no equivale a una dimensión: la relación es de muchas funciones a muchas dimensiones. Sirve si en el estado del arte se compara el procedimiento propio con herramientas, sin presentar Pandas como un producto de calidad de datos.

---

## 4. Datos maestros

**Gualo, Caballero, Rodríguez y Piattini (2023).** `gualo2023master`. Archivo: `2023 Gualo Caballero Rodriguez Piattini Data Quality Model for Master Data Repositories.pdf`. *Informatica, 34*(4), 795–824. doi:10.15388/23-INFOR534.

> «The main contribution of this paper is a data quality model to guide repeatable and homogeneous evaluations of the level of data quality of master data repositories.» (p. 1 del PDF)

El modelo se apoya en ISO/IEC 25012, ISO/IEC 25024 y la serie ISO 8000-100. Holdings, materiales, contactos y el maestro de clientes son repositorios de maestros en ese sentido: se evalúan sobre un conjunto delimitado y la evaluación tiene que poder repetirse.

En la p. 16 el artículo describe, además, una certificación cuyos resultados serían objetivos y comparables sin explicar el contexto. Esa vía no es la de esta memoria. La memoria sigue la calidad contextual de Strong y de NPL. Citar a Gualo por el modelo de evaluación repetible de maestros, no por una certificación.

**Ibrahim, Mohamed y Satar (2021).** `ibrahim2021factors`. Archivo: `2021 Ibrahim Mohamed Satar Factors Influencing Master Data Quality.pdf`. *IJACSA, 12*(2). doi:10.14569/IJACSA.2021.0120224.

El resumen propone 19 factores que inhiben la calidad del dato maestro. Los primeros son gobierno de datos, sistema de información, política y estándar de calidad, evaluación de la calidad e integración (p. 1 del PDF).

Sirve para el capítulo 2: el script es uno de los factores, no el que decide la calidad del maestro. Encaja con el límite de Salesforce, con la validación de negocio del holding y con la ausencia de una matriz de roles.

---

## 5. Duplicados: candidato, umbral y registro definitivo

**Christophides, Efthymiou, Palpanas, Papadakis y Stefanidis (2020).** `christophides2020entity`. Archivo: `2020 Christophides Efthymiou Palpanas Papadakis Stefanidis End-to-End Entity Resolution.pdf`. Encuesta publicada en *ACM Computing Surveys, 53*(6), artículo 127. doi:10.1145/3418896. El PDF guardado es la prepublicación arXiv:1905.06397v3 (19 de agosto de 2020), 37 páginas. Las páginas siguientes son las de esa prepublicación.

> «Entity Resolution (ER), which aims to identify different descriptions that refer to the same real-world entity.» (p. 1)

> «ER aims to identify different descriptions that refer to the same real-world entity appearing either within or across data sources, when unique entity identifiers are not available.» (p. 1)

> «An ER process usually encompasses several tasks, including Indexing (a.k.a., Blocking), which reduces the number of candidate descriptions to be compared in detail, and Matching, which assesses the similarity of pairs of candidate descriptions using a set of functions.» (p. 2)

Sirve para holdings y contactos. Comparar denominaciones con un umbral, o nombres de la misma inicial, es bloqueo más comparación de similitud. El resultado es un par candidato. La decisión de que dos descripciones son la misma entidad del mundo real es otra tarea, y DAMA UK exige para la unicidad un conteo del mundo real, no solo un puntaje. Los umbrales 80 y 98 del desarrollo son parámetros de esa comparación. No están calibrados contra un conjunto de pares ya resueltos, así que no constituyen una regla de identidad.

No sirve para decir que el notebook implementa un algoritmo de la encuesta, ni que Netflix, DBpedia o el volumen de la LOD cloud describen a Copec.

**CDQ (2024).** `cdq2024dedup`. Archivo: `2024 CDQ Deduplication Before S4HANA Migration.pdf`. White paper de proveedor, 13 páginas.

> «This whitepaper outlines the process of deduplicating customer and vendor master data [...] before migrating to SAP S/4HANA.» (p. 2 del PDF)

> «Master data, such as business partner information, is often collected and stored in various systems across an organization. A systematic approach to identify and manage duplicate records within a dataset is particularly critical during significant system changes.» (p. 2 del PDF)

En la p. 8 el documento dice que los umbrales de coincidencia se configuran, y que las reglas de consolidación permiten distintas estrategias de *golden record*. En la p. 11 describe el registro consolidado como un producto posterior al informe de coincidencias.

Sirve como práctica de industria: identificar duplicados de clientes y proveedores antes de la migración, y tratar el umbral como configuración. El desarrollo se detiene en el candidato. No genera un registro definitivo ni resuelve si Salesforce es el maestro.

No citar como resultado de Copec el recuadro de la p. 2 («On average, 16% of business partner records [...] are unintended duplicates» ni el costo de «1,000 Euros») ni el caso de la p. 5 (regiones con «up to 30% duplication rate», 740.000 duplicados potenciales, 660.000 resueltos). Son cifras del proveedor y de sus clientes.

---

## 6. Migración a S/4HANA y captura de cambios

**SAP (2026).** `sap2026mdg`. Archivo: `SAP Master Data Governance on SAP S4HANA product overview.pdf`. Documento de producto 50041enUS (26/05).

> «Using clean data for a smooth migration. Before you undertake a major migration and populate a new system with master data, you want to free data of the errors that can accumulate over time.» (p. 8 del PDF)

> «Migrating to SAP S/4HANA [...] depend[s] on complete and reliable data.» (p. 3 del PDF)

Sirve para reconocer que la industria trata la calidad del maestro como parte de la preparación del sistema de destino. La memoria no adopta SAP Master Data Governance. No describir consolidación continua, gobernanza central ni carga al sistema de destino como funciones configuradas en Copec.

**Andreakis y Papapanagiotou (2020).** `andreakis2020dblog`. Archivo: `2020 Andreakis Papapanagiotou DBLog Change Data Capture.pdf`. arXiv:2010.12597.

> «DBLog utilizes a watermark based approach that allows interleaving of transaction log events with rows that we directly select from tables in order to capture the full state of a database.» (p. 1 del PDF)

> «Selects can be triggered at any time on all tables, a specific table, or for specific primary keys of a table.» (p. 1 del PDF)

Sirve para el concepto de captura de cambios: una lectura del estado y, además, los eventos del registro de cambios. En el procedimiento de Copec eso corresponde a la carga inicial y al delta posterior. `CDHDR` y `CDPOS` conservan eventos (Append). Las demás tablas identificadas conservan el estado vigente (Merge).

No sirve para atribuir a AecorSoft el método de marcas de agua, la ausencia de bloqueos ni el uso en Netflix. El artículo no describe SAP ni BigQuery.

---

## 7. Qué afirmación de la memoria sostiene cada fuente

| Afirmación que sí se puede sostener | Fuente |
|---|---|
| La calidad es aptitud para un uso, y la completitud es contextual | Strong et al. 1997; NPL 2026; Mohammed et al. 2025 |
| «100 % completo» lo definen reglas de negocio; un vacío no crítico puede no ser un defecto | DAMA UK 2013, pp. 8–9 del PDF |
| Completitud, validez, exactitud, consistencia y unicidad no son la misma medida | DAMA UK 2013, pp. 8–14 del PDF |
| El mismo nombre de dimensión cambia de significado según la definición adoptada | DAMA NL, dimensiones, p. 54 del PDF |
| No todas las dimensiones aplican a maestros y a documentos de cambio | DAMA NL, selección, p. 10 y Tabla 4 |
| La evaluación objetiva puede ser independiente de la tarea o depender de reglas de negocio, y una forma de métrica es la razón simple | Pipino et al. 2002 |
| Definir, evaluar y mejorar son momentos distintos | Cichy y Rass 2019 |
| Perfilar, medir y monitorear de forma continua son funciones distintas | Ehrlinger y Wöß 2022 |
| Un repositorio de maestros admite una evaluación repetible | Gualo et al. 2023 |
| La calidad del maestro depende también de gobierno, política y evaluación, no solo del sistema | Ibrahim et al. 2021 |
| La similitud produce candidatos; la identidad es una decisión posterior | Christophides et al. 2020, pp. 1–2 de la prepublicación; DAMA UK 2013, unicidad |
| Conviene identificar duplicados de clientes y proveedores antes de S/4HANA, con umbral configurable | CDQ 2024, como práctica de proveedor |
| La industria trata el maestro limpio como parte de la migración | SAP 2026, documento de producto |
| La captura de cambios combina lectura del estado y eventos posteriores | Andreakis y Papapanagiotou 2020 |

| Afirmación que estas fuentes no sostienen | Por qué |
|---|---|
| Porcentaje de completitud, reducción de duplicados o mejora pre/post en Copec | Ningún paper mide los datasets de la memoria |
| 16 % de duplicados o 1.000 euros por duplicado | Cifra comercial de CDQ |
| El desarrollo resolvió la identidad o construyó un *golden record* | CDQ lo describe como paso posterior; el código se detiene en candidatos |
| Hay monitoreo continuo de calidad | Ehrlinger separa esa función; el cron documentado es de réplica |
| Se contrastó una matriz de roles | No hay fuente, ni interna ni bibliográfica, de esa matriz |
| Se adoptó SAP MDG o DAMA-DMBOK | MDG es contexto de producto; DMBOK no está en la carpeta |
| La latencia CDC está medida | Andreakis habla de demora baja en otro sistema; aquí no hay métrica |
