# Guía de redacción — Capítulo 2: Estado del arte y marco conceptual

**Destino de escritura:** `tex-thesis-template/contenido/02_marco_conceptual.tex`. Este capítulo explica conceptos y compara enfoques; no debe transformar capacidades teóricas en resultados de Copec.

**Lectura mínima:** `Indice.md`, `Contextos/00_Contexto_General.md` y `Contextos/01_Reglas_de_Escritura.md`. Para sustento bibliográfico, consultar y comprobar `Referencias/2013 The Handbook of Data Quality.pdf` y documentación oficial pertinente. Añadir a `tex-thesis-template/bibliografia.bib` únicamente las fuentes comprobadas; sus entradas iniciales son ejemplos de la plantilla.

**Orientación de la plantilla:** el marco conceptual fija definiciones compartidas y relaciona el trabajo con soluciones anteriores. Incluir únicamente fundamentos relevantes para la propuesta y usar bibliografía pertinente, preferentemente vigente cuando el tema pueda cambiar. Los ejemplos de citas de `tex-thesis-template/` son material de demostración y no deben copiarse a este capítulo.

## Instrucciones por sección

| Sección | Qué desarrollar y de dónde obtenerlo |
|---|---|
| 2.1 Estado del arte | Comparar trabajos sobre calidad en migraciones ERP, limpieza e integración de datos. Reunir y comprobar publicaciones pertinentes antes de resumirlas. Evaluar propósito, método, ventajas y límites; no presentar herramientas diferentes como equivalentes. |
| 2.1.1 Trabajos similares | Priorizar publicaciones académicas y documentación primaria de los productos cuando se describan capacidades. Separar carga inicial, ETL/ELT, CDC y controles de calidad. |
| 2.1.2 Lecciones aprendidas | Extraer principios útiles para esta memoria: aplicabilidad de reglas, control antes y después de integrar fuentes y revisión por responsables del negocio. Indicar cuáles provienen de la literatura y cuáles son decisiones del proyecto. |
| 2.2 Gestión y calidad de datos | Definir calidad como aptitud para un uso específico. Apoyar el marco teórico con bibliografía verificada; usar los casos de `Contextos/03_Casos_de_Uso.md` solo como ejemplos de aplicación, no como fuente de definiciones universales. |
| 2.2.1 Dimensiones | Distinguir completitud, consistencia, unicidad, validez, trazabilidad y oportunidad. Para cada dimensión explicar objeto medido, regla y unidad de análisis. No equiparar un campo vacío con error sin regla de aplicabilidad. |
| 2.2.1.1 Completitud y consistencia | Definir presencia de información aplicable y ausencia de contradicciones; usar ejemplos de materiales, clientes o contactos solo para ilustrar. No mezclar ambas dimensiones en un único indicador sin explicar la regla. |
| 2.2.1.2 Unicidad y validez | Distinguir duplicados potenciales de identidad confirmada y formato correcto de dato verdadero. Relacionar los ejemplos con holdings y contactos, sin afirmar que los duplicados se resolvieron. |
| 2.2.1.3 Trazabilidad y oportunidad | Explicar reconstrucción de cambios y adecuación temporal al uso. `CDHDR`/`CDPOS` ilustran trazabilidad; la oportunidad de las tareas CDC requeriría latencia medida, hoy no disponible. |
| 2.2.2 Gobierno y MDM | Explicar responsabilidades, reglas, identidad maestra y validación de negocio. No afirmar que Salesforce sea el *golden record* de Copec: ese papel aún no se conoce. |
| 2.3 Ecosistema tecnológico | Usar documentación oficial verificable para SAP y BigQuery. `Contextos/04_Contexto_Pipeline_CDC.md` describe la implementación particular en ADI; no sustituye documentación general del fabricante. |
| 2.3.1 SAP S/4HANA y BP | Describir el modelo objetivo de Business Partner sin afirmar que los datasets analizados ya provenían de S/4HANA. |
| 2.3.2 Maestros SAP | Explicar los distintos niveles de datos de clientes, contactos y materiales. Mantener separados `KNVV` y `KNVK`; contextualizar el diccionario de letras de vistas sin extrapolar obligatoriedad universal. |
| 2.3.3 Documentos de cambio | Explicar conceptualmente `CDHDR` y `CDPOS`, y qué permite reconstruir una auditoría de modificaciones. No convertir registros de cambio en evidencia de violación de permisos. |
| 2.3.4 Integración | Distinguir CDC, ETL y ELT. Describir Merge como mantenimiento del estado y Append como conservación de eventos, sin atribuir latencias, reconciliación o calidad medida a las tareas implementadas. |
| 2.4 Metodología | Explicar las seis fases de calidad del proyecto, el ciclo PDCA y Scrum como organización secundaria del trabajo. Tomar la aplicación concreta de `Contextos/02_Contexto_Tecnico_y_Metodologia.md`. |
| 2.4.1 Ciclo de vida | Definir Profiling, Pre-Cleaning, Blending, Post-Cleaning, Transformation y Data Quality. Data Quality es transversal; las fases describen el procedimiento adoptado, no un estándar universal. |
| 2.4.2 Auditoría de accesos y roles | Es válido exponer RBAC u otros marcos como teoría si se citan correctamente. Debe quedar explícito que el caso desarrollado no tuvo matriz de permisos ni evaluación de autorizaciones; el título no autoriza a describir un cruce inexistente. |

## Comprobación antes de cerrar el capítulo

- Cada cita se ha contrastado con su fuente; una referencia bibliográfica no se usa para probar hechos internos de Copec.
- Se distingue el marco conceptual del desarrollo realizado y de los resultados todavía no verificados.
- No se atribuyen a la implementación métricas o controles que solo aparecen como posibilidad teórica.
