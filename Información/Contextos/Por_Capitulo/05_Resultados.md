# Guía de redacción — Capítulo 5: Resultados

**Destino de escritura futuro:** `tex-thesis-template/contenido/05_resultados.tex`. Este capítulo queda reservado hasta que Nelson solicite desarrollarlo. Los resultados dependían de los datasets y cortes utilizados; los notebooks no se ejecutan nuevamente. El archivo LaTeX actual contiene solo la estructura, no resultados.

**Lectura mínima:** `Indice.md`, `Contextos/01_Reglas_de_Escritura.md`, `Contextos/03_Casos_de_Uso.md`, `Contextos/04_Contexto_Pipeline_CDC.md`, `Contextos/05_Pendientes.md` y `Resultados/00_Registro_Provisional.md`. Los `.ipynb` solo pueden leerse para comprender la lógica que generó una salida; las salidas guardadas no sustituyen los metadatos del dataset, fecha, ambiente y filtros. El documento CDC describe creación de tareas, no métricas de su operación.

**Orientación de la plantilla:** validar significa demostrar la adecuación de una solución al entorno donde se planteó. La plantilla admite pruebas técnicas, aplicación a casos reales, revisión por especialistas o comparación antes/después, según la naturaleza del trabajo. Elegir solo un medio sustentado por evidencia disponible; la existencia de seis desarrollos y tareas CDC no demuestra automáticamente su eficacia operacional ni reemplaza métricas ausentes.

## Regla de admisión de resultados

Una cifra entra al capítulo únicamente si se conoce su fuente o extracto, período, ambiente, filtros, unidad de análisis y definición del cálculo. Si falta esa información, mantenerla en el registro provisional o señalar `[PENDIENTE DE VALIDACIÓN]`; no reconstruirla ejecutando notebooks ni mezclar cortes distintos. Distinguir **dato observado**, **interpretación** y **validación por negocio**. La detección de un problema no demuestra su corrección.

## Instrucciones por sección

| Sección | Qué se puede afirmar y qué debe revisarse |
|---|---|
| 5.1 Ingesta CDC | Se implementaron varias tareas CDC desde SAP hacia BigQuery. Puede explicarse el alcance y la diferencia Merge/Append desde el contexto CDC, pero no presentarlo como validación cuantitativa de operación. |
| 5.1.1 Rendimiento, latencia y consistencia | No hay métricas verificadas de duración, latencia, errores o reconciliación. El título inmutable promete una evaluación que hoy no puede entregarse; delimitar el alcance sin inventar mediciones cuando se trabaje este capítulo. No supeditar el cierre de la memoria a recuperar acceso a la VM. |
| 5.1.2 Monitoreo automatizado | La ejecución programada de controles de calidad no está demostrada. La programación CDC no equivale a orquestar los notebooks. No afirmar alertas, controles continuos ni monitoreo productivo. |
| 5.2 Métricas pre/post | No existe una comparación global pre/post validada. Separar diagnósticos por caso y no usar «mejora», «reducción» o «variación» sin dos mediciones comparables de la misma población. El título inmutable no autoriza a inventar esa comparación. |
| 5.2.1 Materiales | El diccionario de letras y las matrices de vistas describen el método de evaluación; no equivalen a un porcentaje final de completitud. Los conteos de materiales pendientes de reconciliación no se presentan como definitivos. |
| 5.2.2 Holdings y contactos | El registro provisional contiene hallazgos por regla, pero no prueba reducción de duplicados ni resolución de identidad. Las categorías pueden superponerse. No usar totales históricos de contactos que no reconcilian con el universo inicial sin aclaración de su procedencia. |
| 5.2.3 Huérfanos y atributos | Se puede describir la capacidad de los cruces para señalar ausencias, pero no afirmar un conteo de huérfanos confirmados si no está documentado. |
| 5.2.4 Seguridad y transacciones | No hubo matriz de permisos ni cruce de actividad contra perfiles. No existen desviaciones de seguridad ni transacciones «fuera de perfil» demostradas. Bajo el título inmutable, limitar el resultado a la trazabilidad de modificaciones observadas. |
| 5.2.5 Cambios en `KNA1` | Se desarrolló la preparación de una vista de cambios. No hay medición validada de tiempo de respuesta, frecuencia de dashboard o mejora de visibilidad cuantificada. Bajo el título inmutable, explicitar el alcance cualitativo. |

## Comprobación antes de cerrar el capítulo

- Revisar cada cifra que se proponga incorporar; ninguna entra solo por aparecer en una salida guardada o en una nota previa.
- La falta de métricas CDC, matriz de permisos o comparación pre/post no se disfraza de resultado.
- Las conclusiones se limitarán a lo efectivamente documentado. No modificar `Indice.md`; cualquier futura revisión de estructura requiere una solicitud explícita de Nelson.
