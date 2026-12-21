# Guía de redacción — Capítulo 1: Introducción y definición del problema

**Destino de escritura:** `tex-thesis-template/contenido/01_introduccion_y_problema.tex`. Esta guía instruye la redacción; no es texto para copiar en la memoria.

**Lectura mínima:** `Indice.md`, `Contextos/00_Contexto_General.md`, `Contextos/01_Reglas_de_Escritura.md` y `Contextos/03_Casos_de_Uso.md`. El archivo LaTeX de trabajo contiene por ahora la estructura del capítulo, no afirmaciones verificadas. Los títulos del índice son una pauta, no evidencia.

**Orientación de la plantilla:** la introducción debe dar al lector una síntesis del contexto, alcance, método general y recorrido del documento; el resumen responde más directamente qué se hizo y con qué resultados. La definición del problema debe describir la situación previa, los actores, sus dificultades y las consecuencias de no intervenir, sin adelantar la solución como si fuera el problema. En este índice ambas funciones conviven en el capítulo 1: mantenerlas distinguibles dentro del texto.

## Instrucciones por sección

| Sección | Qué desarrollar y de dónde obtenerlo |
|---|---|
| 1.1 Contexto organizacional | Explicar solo la relación entre la operación de Copec y la necesidad de datos maestros coherentes. Para datos corporativos concretos, comprobar una fuente institucional o bibliográfica antes de citarlos; los contextos internos no sustituyen esa fuente. |
| 1.2 Entorno tecnológico | Presentar SAP ECC como origen de los análisis y SAP S/4HANA como destino de la migración. Describir GCP, BigQuery, Jupyter y ADI según los contextos técnico y CDC. Se usaron varios datasets y también extractos; no afirmar que todas las actividades leyeron BigQuery ni que los datos ya provenían de S/4HANA. |
| 1.3 Descripción de la problemática | Formular el problema común de completitud, consistencia, duplicidad, reglas de negocio y trazabilidad antes de desglosar los seis frentes. Tomar los hechos específicos de `Contextos/03_Casos_de_Uso.md`. |
| 1.3.1 Holdings y centros de beneficio | Distinguir la homologación de grupos económicos del análisis de estructuras de medios de pago. No presentar una clasificación final aprobada ni un rediseño aplicado en producción sin confirmación. |
| 1.3.2 Business Partner | Describir el diagnóstico de contactos `KNVK`–`ADR6` y su relación con la transición. El papel de Salesforce como fuente maestra sigue abierto; no decidirlo por inferencia. |
| 1.3.3 Materiales | Explicar que las letras de estado se interpretan con el diccionario de vistas descrito en el caso de uso 3. La ausencia de una letra no prueba un defecto si esa vista no es aplicable al material. |
| 1.3.4 Transacciones | Enmarcar el problema como falta de visibilidad de modificaciones por usuario, transacción, tabla y campo. El título inmutable del índice presupone perfiles, vulnerabilidades y permisos; no se contó con matriz de roles ni se realizó ese contraste. No convertir esa parte del título en un resultado de seguridad. |
| 1.3.5 Maestro de clientes | Explicar la necesidad de reconstruir modificaciones sobre `KNA1` mediante `CDHDR` y `CDPOS`. Distinguir trazabilidad preparada de monitoreo productivo comprobado. |
| 1.3.6 Transferencia de datos | Describir las tareas CDC implementadas desde SAP hacia BigQuery con base en `Contextos/04_Contexto_Pipeline_CDC.md`. El título inmutable dice «desde S/4HANA», pero esa fuente no está confirmada para el desarrollo realizado; no repetirla como hecho en el cuerpo del texto. |
| 1.4 Justificación | Explicar por qué importa resolver el problema y qué ocurriría si no se abordara, desde la perspectiva de las áreas usuarias y la migración. No atribuir ahorro, disminución de errores ni mejora de tiempos sin medición. |
| 1.5 Objetivos | Presentar los objetivos que Nelson considera adecuados y mantener coherencia entre el objetivo general y los específicos. |
| 1.5.1 Objetivo general | Tomar la formulación vigente de `Contextos/00_Contexto_General.md`; comprobar su coherencia con el desarrollo cuando se redacte el capítulo. |
| 1.5.2 Objetivos específicos | La lista acordada anteriormente no quedó conservada en los materiales actuales. Recuperarla con Nelson al trabajar este capítulo; no reconstruirla por inferencia. Verificar que cada objetivo corresponda a una actividad efectivamente realizada. |
| 1.6 Alcances y delimitación | Declarar las seis actividades analíticas y las tareas CDC; los notebooks se leen para estudiar el desarrollo, no se ejecutan. Separar diagnóstico de corrección en SAP, implementación CDC de métricas operativas y datasets usados durante la memoria de futuros datasets S/4HANA. |

## Comprobación antes de cerrar el capítulo

- El texto no afirma que se haya contrastado una matriz de permisos.
- No presenta SAP S/4HANA como fuente ya utilizada ni exige acceso futuro a la VM.
- Las fuentes corporativas y técnicas externas citadas están verificadas; los números no validados quedan fuera de la introducción.
