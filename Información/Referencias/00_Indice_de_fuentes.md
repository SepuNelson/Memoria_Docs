# Índice de fuentes para el estado del arte

Archivo de trabajo. No es texto de la memoria. Cada PDF de esta carpeta fue abierto y contrastado con su título, salvo `2013 The Handbook of Data Quality.pdf`, que ya estaba en la carpeta. El libro DAMA-DMBOK no está aquí: es una obra de pago y no circula como PDF abierto. Lo que sí está son los documentos públicos de los grupos de trabajo de DAMA UK y DAMA NL, que son la fuente habitual de las seis dimensiones.

Ninguna de estas fuentes demuestra lo que se hizo en Copec. Sirven para definir conceptos, comparar métodos y situar la migración ECC–S/4HANA.

## Cómo se relacionan con la memoria

| Tema de la memoria | Fuentes más directas |
|---|---|
| Dimensiones de calidad: completitud, consistencia, unicidad, validez, trazabilidad y oportunidad | DAMA UK 2013; DAMA NL 2020 (los dos); Strong, Lee y Wang 1997; Pipino, Lee y Wang 2002; NPL 2025; Cichy y Rass 2019 |
| Perfilado, reglas y monitoreo | Ehrlinger y Wöß 2022; Papastergios y Gounaris 2024; Pipino, Lee y Wang 2002 |
| Datos maestros, duplicados y gobierno | Gualo et al. 2023; Ibrahim, Mohamed y Satar 2021; Sadiq 2013; Christophides et al. 2020 |
| Business Partner, materiales y migración a SAP S/4HANA | CDQ 2024; panorama de producto SAP MDG |
| Captura de cambios hacia BigQuery | Andreakis y Papapanagiotou 2020 |
| Evaluación: dato, fuente, sistema, tarea y persona | Mohammed, Ehrlinger, Harmouch, Naumann y Srivastava 2025 |

## Fuentes ya verificadas

### DAMA y dimensiones

**DAMA UK Working Group (2013).** *The Six Primary Dimensions for Data Quality Assessment.* Documento del grupo de trabajo. Define completitud, unicidad, oportunidad, validez, exactitud y consistencia, con una medida para cada una. Es la referencia práctica que después recogen marcos como el del gobierno del Reino Unido. No es el DMBOK.

Archivo: `2013 DAMA UK The Six Primary Dimensions for Data Quality Assessment.pdf`

**Black, A. y van Nederpelt, P. (2020).** *Dimensions of Data Quality (DDQ). Research Paper*, versión 1.2, 3 de septiembre de 2020. DAMA NL. Recoge y normaliza definiciones publicadas de decenas de dimensiones, entre ellas las de DAMA UK 2013 y DAMA 2017. Útil para no tratar como sinónimos completitud, validez y consistencia.

Archivo: `2020 DAMA NL Dimensions of Data Quality Research Paper v1.2.pdf`  
Origen: <https://www.dama-nl.org/wp-content/uploads/2020/09/DDQ-Dimensions-of-Data-Quality-Research-Paper-version-1.2-d.d.-3-Sept-2020.pdf>

**Black, A. y van Nederpelt, P. (2020).** *How to Select the Right Dimensions of Data Quality*, versión 1.1, 14 de noviembre de 2020. DAMA NL. Indica qué dimensiones aplican a datos maestros, de referencia y transaccionales. Sirve para justificar por qué no todas las dimensiones se miden en los seis casos.

Archivo: `2020 DAMA NL How to Select the Right Dimensions of Data Quality.pdf`

### Artículos de calidad de datos

**Strong, D. M., Lee, Y. W. y Wang, R. Y. (1997).** Data quality in context. *Communications of the ACM, 40*(5), 103–110. Copia pública del programa TDQM del MIT. Presenta las cuatro categorías del marco de Wang y Strong (1996): intrínseca, contextual, representacional y de accesibilidad. La completitud queda en la categoría contextual, junto con la oportunidad. El artículo de 1996 en *Journal of Management Information Systems* no tiene PDF abierto verificado; este de 1997 es la vía citable que reproduce el marco.

Archivo: `1997 Strong Lee Wang Data Quality in Context.pdf`  
Origen: <https://web.mit.edu/tdqm/www/winter/StrongLeeWangCACMMay97.pdf>

**Pipino, L. L., Lee, Y. W. y Wang, R. Y. (2002).** Data quality assessment. *Communications of the ACM, 45*(4), 211–218. Copia pública del programa TDQM del MIT. Distingue evaluación subjetiva y objetiva, y propone tres formas de métrica: razón simple, mínimo o máximo, y promedio ponderado. La completitud como proporción de valores presentes es la razón simple. Encaja con las marcas de los notebooks, sin convertir esas marcas en un porcentaje de la memoria.

Archivo: `2002 Pipino Lee Wang Data Quality Assessment.pdf`  
Origen: <https://web.mit.edu/tdqm/www/tdqmpub/PipinoLeeWangCACMApr02.pdf>

**Cichy, C. y Rass, S. (2019).** An overview of data quality frameworks. *IEEE Access, 7*, 24634–24648. <https://doi.org/10.1109/ACCESS.2019.2899751> Acceso abierto. Compara marcos de definición, evaluación y mejora, incluido TDQM. Sirve para el estado del arte metodológico y para la guía de selección de un marco.

Archivo: `2019 Cichy Rass An Overview of Data Quality Frameworks.pdf`

**Ehrlinger, L. y Wöß, W. (2022).** A survey of data quality measurement and monitoring tools. *Frontiers in Big Data, 5*, 850611. <https://doi.org/10.3389/fdata.2022.850611> Acceso abierto. Revisa perfilado, medición por dimensiones y monitoreo continuo. Útil para separar lo que hace un notebook de un monitoreo productivo.

Archivo: `2022 Ehrlinger Woess Survey of Data Quality Measurement and Monitoring Tools.pdf`

**Papastergios, V. y Gounaris, A. (2024).** A survey of open-source data quality tools: shedding light on the materialization of data quality dimensions in practice. arXiv:2407.18649. Prepublicación. Relaciona funciones de herramientas abiertas con las 15 dimensiones de ISO/IEC 25012.

Archivo: `2024 Papastergios Gounaris Survey of Open-Source Data Quality Tools.pdf`  
Origen: <https://arxiv.org/pdf/2407.18649>

**Gregório, J. y Duncan, P. (2026).** *Data Quality Good Practice Guide* (NPL Report MS 63, marzo de 2026). National Physical Laboratory. Guía abierta apoyada en ISO/IEC 25012, con dimensiones inherentes y dependientes del sistema.

Archivo: `2025 NPL Good Practice Guide Data Quality MS63.pdf`  
Origen: <https://eprintspublications.npl.co.uk/10337/1/MS63.pdf>

### Datos maestros

**Gualo, F., Caballero, I., Rodríguez, M. y Piattini, M. (2023).** A data quality model for master data repositories. *Informatica, 34*(4), 795–824. <https://doi.org/10.15388/23-INFOR534> Acceso abierto, CC BY. Modelo para evaluar repositorios de datos maestros con ISO/IEC 25012, ISO/IEC 25024 e ISO 8000-100. Es el artículo más cercano a holdings, materiales y contactos como maestros, no como transacciones.

Archivo: `2023 Gualo Caballero Rodriguez Piattini Data Quality Model for Master Data Repositories.pdf`

**Ibrahim, A., Mohamed, I. y Satar, N. S. M. (2021).** Factors influencing master data quality: A systematic review. *International Journal of Advanced Computer Science and Applications, 12*(2). <https://doi.org/10.14569/IJACSA.2021.0120224> Acceso abierto. Revisión de factores de gobierno, evaluación, integración y arquitectura. Sirve para la parte organizacional, no para describir el código.

Archivo: `2021 Ibrahim Mohamed Satar Factors Influencing Master Data Quality.pdf`

**Sadiq, S. (Ed.). (2013).** *Handbook of Data Quality: Research and Practice.* Springer. Ya estaba en la carpeta. Es un libro compilado de investigación, distinto del manual de practitioner de Sebastian-Coleman que a veces lleva un título parecido.

Archivo: `2013 The Handbook of Data Quality.pdf`

### Migración SAP y captura de cambios

**CDQ (2024).** *Migrating to SAP S/4HANA with duplicate-free master data.* White paper de proveedor, no artículo revisado por pares. Trata la deduplicación de business partners como paso previo a la migración y el modelo unificado de interlocutor comercial. Usarlo como práctica de industria, no como resultado de Copec ni como cifra aplicable al caso.

Archivo: `2024 CDQ Deduplication Before S4HANA Migration.pdf`

**SAP.** *SAP Master Data Governance on SAP S/4HANA.* Panorama de producto oficial. Describe consolidación, reglas de calidad y el uso de datos limpios antes de cargar S/4HANA. Es material de fabricante: distingue la capacidad del producto de lo configurado en la memoria. El desarrollo de la memoria no usa SAP MDG.

Archivo: `SAP Master Data Governance on SAP S4HANA product overview.pdf`  
Origen: portal público de documentos de SAP.

**Andreakis, A. y Papapanagiotou, I. (2020).** DBLog: A watermark based change-data-capture framework. arXiv:2010.12597. Prepublicación de Netflix. Explica la captura de cambios con una copia inicial y un registro de deltas, sin releer la tabla completa. Sirve para el concepto de CDC del capítulo de ingesta. No describe AecorSoft ni SAP.

Archivo: `2020 Andreakis Papapanagiotou DBLog Change Data Capture.pdf`  
Origen: <https://arxiv.org/pdf/2010.12597>

**Christophides, V., Efthymiou, V., Palpanas, T., Papadakis, G. y Stefanidis, K. (2020).** End-to-end entity resolution for big data: A survey. *ACM Computing Surveys, 53*(6), artículo 127. <https://doi.org/10.1145/3418896> El PDF guardado es la prepublicación arXiv:1905.06397v3. Distingue bloqueo de candidatos y comparación por similitud de la decisión de identidad. Sirve para los umbrales de holdings y contactos.

Archivo: `2020 Christophides Efthymiou Palpanas Papadakis Stefanidis End-to-End Entity Resolution.pdf`  
Origen: <https://arxiv.org/pdf/1905.06397>

**Mohammed, S., Ehrlinger, L., Harmouch, H., Naumann, F. y Srivastava, D. (2025).** The five facets of data quality assessment. *ACM SIGMOD Record, 54*(2), 18–27. Evaluación de calidad con cinco facetas: dato, fuente, sistema, tarea y persona. Sirve para no tratar una marca de notebook como evaluación cerrada.

Archivo: `2025 Mohammed Ehrlinger Harmouch Naumann Srivastava Five Facets of Data Quality Assessment.pdf`  
Origen: <https://sigmodrecord.org/publications/sigmodRecord/2506/pdfs/04_Vision_Mohammed.pdf>

Los extractos cortos, con página y con el uso que admiten en la memoria, están en `01_Extractos_citables.md`.

## Citables que no quedaron en PDF

**Abedjan, Z., Golab, L. y Naumann, F. (2015).** Profiling relational data: a survey. *The VLDB Journal, 24*(4), 557–581. <https://doi.org/10.1007/s00778-015-0389-y> El manuscrito de autor está declarado en DSpace del MIT (<https://dspace.mit.edu/handle/1721.1/106176>), pero el repositorio rechazó la descarga. Conviene bajarlo a mano: es la revisión de referencia sobre perfilado de columnas, unicidad y dependencias, que es la fase 0 de los notebooks.

**Wang, R. Y. y Strong, D. M. (1996).** Beyond accuracy: What data quality means to data consumers. *Journal of Management Information Systems, 12*(4), 5–34. No hay copia abierta verificada. Citarlo a través de Strong, Lee y Wang (1997), que está en la carpeta, o conseguir el PDF por la biblioteca de la universidad.

**DAMA International.** *DAMA-DMBOK.* No se incorporó. Para las seis dimensiones, usar el documento de DAMA UK 2013 y los dos de DAMA NL 2020.
