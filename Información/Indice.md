# Índice de la memoria

> **Nota de uso para un LLM (no forma parte del índice académico):** este archivo organiza la redacción; sus títulos son temas previstos, no evidencia de que cada análisis o resultado exista. Los contextos de `Nelson` establecen los hechos confirmados. En particular, no se realizó un cruce con matriz de permisos; la migración a SAP S/4HANA es el destino del proyecto, no una fuente ya confirmada para los desarrollos; y no se dispone de métricas verificadas de latencia CDC ni de una comparación general pre/post. Si un título presupone alguno de esos resultados, señalar la discrepancia antes de redactar esa sección y no inventar datos.

## Capítulo 1: Introducción y Definición del Problema

- 1.1 Contexto Organizacional: Copec S.A.
- 1.2 Entorno Tecnológico y Antecedentes (Plataforma SAP)
- 1.3 Descripción de la Problemática
  - 1.3.1 Inconsistencias operacionales en Holdings y Centros de Beneficio
  - 1.3.2 Desafíos en la transición al modelo de Business Partners
  - 1.3.3 Deficiencias en la auditoría y completitud de datos de materiales en vistas SAP
  - 1.3.4 Discrepancias y vulnerabilidades en la asignación de perfiles y ejecución de transacciones críticas en SAP
  - 1.3.5 Brechas de gobernanza y falta de visibilidad en las modificaciones sobre la tabla maestro de clientes (KNA1)
  - 1.3.6 Ineficiencia e inoportunidad en la transferencia automatizada de datos desde S/4HANA hacia BigQuery
- 1.4 Justificación de la Memoria
- 1.5 Objetivos de la Memoria
  - 1.5.1 Objetivo General
  - 1.5.2 Objetivos Específicos
- 1.6 Alcances y Delimitación del Estudio

## Capítulo 2: Estado del Arte y Marco Conceptual

- 2.1 Estado del Arte: Análisis Comparativo y Referentes de la Industria
  - 2.1.1 Análisis crítico de soluciones y trabajos similares en la industria
  - 2.1.2 Lecciones aprendidas y buenas prácticas extraídas de la literatura técnica
- 2.2 Gestión y Calidad de Datos
  - 2.2.1 Fundamentos y dimensiones de calidad de datos (DAMA-DMBOK / Handbook of Data Quality)
    - 2.2.1.1 Completitud y Consistencia
    - 2.2.1.2 Unicidad y Validez
    - 2.2.1.3 Trazabilidad y Oportunidad
  - 2.2.2 Gobierno de datos y Gestión de Datos Maestros (MDM) en entornos corporativos
- 2.3 Ecosistema Tecnológico y Arquitectura de Integración
  - 2.3.1 Arquitectura de SAP S/4HANA y modelo unificado de Business Partner
  - 2.3.2 Modelamiento de datos maestros de clientes y materiales en SAP
  - 2.3.3 Documentos de cambio, trazabilidad transaccional y auditoría de usuarios en SAP
  - 2.3.4 Mecanismos de integración e ingesta: AecorSoft Data Integrator (ADI), CDC y ETL/ELT
- 2.4 Metodología de Trabajo para la Calidad y Auditoría de Datos
  - 2.4.1 Fases del ciclo de vida para el tratamiento de datos (Profiling, Cleaning, Blending y Transformation)
  - 2.4.2 Marcos metodológicos para la auditoría de accesos, roles y gobierno del datos

## Capítulo 3: Propuesta de Solución

- 3.1 Descripción General del Flujo e Ingesta de Datos
- 3.2 Contexto de Implementación y Preparación del Entorno
  - 3.2.1 Configuración del entorno en GCP y almacenamiento de fuentes de origen
  - 3.2.2 Arquitectura de Software
- 3.3 Fase 0: Data Profiling
- 3.4 Fase 1: Data Pre-Cleaning
- 3.5 Fase 2: Data Blending
- 3.6 Fase 3: Data Post-Cleaning
- 3.7 Fase 4: Data Transformation
- 3.8 Fase 5: Data Quality

## Capítulo 4: Desarrollo e Implementación de Solución

- 4.1 Configuración de la Infraestructura y Entorno de Ejecución
  - 4.1.1 Especificaciones de Hardware/Software
  - 4.1.2 Estructura y Estandarización modular de los Jupyter Notebooks
- 4.2 Pipeline de Automatización e Ingesta de Datos
  - 4.2.1 Configuración de AecorSoft Data Integrator (ADI) para la conexión con SAP y BigQuery
  - 4.2.2 Diseños de tareas de replicación por captura de datos modificados (Change Data Capture - CDC)
  - 4.2.3 Orquestación del flujo ETL para la actualización continua de datos hacia Google BigQuery
- 4.3 Implementación de Casos de Uso para la Calidad de Datos y Auditoría
  - 4.3.1 Caso de Uso 1: Homologación y Centralización de Holdings
  - 4.3.2 Caso de Uso 2: Rediseño de Estructuras y Centros de Beneficios
  - 4.3.3 Caso de Uso 3: Auditoría de Completitud y Consistencia Estructural de Vistas de Materiales
  - 4.3.4 Caso de Uso 4: Unificación y Transición del Modelo de Gestión de Contactos
  - 4.3.5 Caso de Uso 5: Auditoría de Transacciones y Permisos Ejecutados vs. Matriz de Roles en SAP
  - 4.3.6 Caso de Uso 6: Monitoreo y Trazabilidad de Modificaciones en el Maestro de Clientes (Tabla KNA1)
- 4.4 Generación de Reportes y Dashboards de Salida
  - 4.4.1 Exportación de matrices de datos e inconsistencias a reportes en Excel
  - 4.4.2 Integración y diseño de dashboards ejecutivos/operativos en Looker Studio

## Capítulo 5: Resultados y Conclusiones

- 5.1 Validación del Pipeline de Ingesta Automatizada (CDC)
  - 5.1.1 Resultados de carga inicial, volumen y paralelismo en AecorSoft Data Integrator
  - 5.1.2 Justificación operativa de la captura incremental y alcance respecto del monitoreo de calidad
- 5.2 Validación Funcional del Procedimiento Común en los Casos de Uso
  - 5.2.1 Aplicabilidad del ciclo de seis fases y cobertura de dimensiones de calidad
  - 5.2.2 Trazabilidad y aporte diagnóstico de las salidas analíticas
- 5.3 Evaluación del Cumplimiento de la Hipótesis y Objetivos
- 5.4 Conclusiones y Trabajo Futuro
  - 5.4.1 Conclusiones generales y aportes a Copec S.A.
  - 5.4.2 Limitaciones del estudio
  - 5.4.3 Recomendaciones y líneas de trabajo futuro
