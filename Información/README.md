# Guía de lectura de la memoria

Esta carpeta reúne el índice, las guías de redacción, los contextos, los materiales de desarrollo y los archivos LaTeX de trabajo de la memoria de Nelson Sepúlveda. Para comprender el proyecto y planificar la redacción no es necesario consultar carpetas hermanas. Los resultados siguen separados porque requieren antecedentes sobre su procedencia.

## Archivos inmutables y forma de trabajo

`Indice.md` y todo el contenido de `Desarrollos/` son inmutables en esta etapa: se consultan, pero no se editan, renombran, mueven ni ejecutan. Los seis notebooks son registro del desarrollo; del PDF CDC se utiliza únicamente «Manual de creación» para describir el procedimiento implementado. Los demás Markdown y los archivos de trabajo de `tex-thesis-template/` pueden ajustarse de manera controlada. Se redacta **un capítulo a la vez**, por solicitud de Nelson; el capítulo 5 queda reservado para una etapa posterior.

## Orden de lectura

1. [Índice de la memoria](Indice.md): mapa de capítulos y secciones; sus títulos no prueban resultados.
2. [Contexto general](Contextos/00_Contexto_General.md): hechos y alcance del proyecto.
3. [Reglas de escritura](Contextos/01_Reglas_de_Escritura.md): cómo interpretar la evidencia y redactar.
4. La guía del capítulo que se va a trabajar, en `Contextos/Por_Capitulo/`.
5. El contexto especializado necesario: [técnico y metodología](Contextos/02_Contexto_Tecnico_y_Metodologia.md), [casos de uso](Contextos/03_Casos_de_Uso.md), [tareas CDC](Contextos/04_Contexto_Pipeline_CDC.md) o [mapa de evidencia y fichas](Contextos/06_Mapa_de_Evidencia_y_Fichas.md).
6. [Pendientes](Contextos/05_Pendientes.md) cuando una afirmación necesite confirmación.

## Guías por capítulo

Cada guía cubre también las subsecciones del capítulo y señala fuentes, límites y afirmaciones que deben revisarse antes de redactar.

| Capítulo del índice | Guía de instrucciones | Archivo LaTeX de trabajo |
|---|---|---|
| 1. Introducción y problema | [Guía 1](Contextos/Por_Capitulo/01_Introduccion_y_Problema.md) | `tex-thesis-template/contenido/01_introduccion_y_problema.tex` |
| 2. Estado del arte y marco conceptual | [Guía 2](Contextos/Por_Capitulo/02_Marco_Conceptual.md) | `tex-thesis-template/contenido/02_marco_conceptual.tex` |
| 3. Propuesta de solución | [Guía 3](Contextos/Por_Capitulo/03_Propuesta_de_Solucion.md) | `tex-thesis-template/contenido/03_propuesta_de_solucion.tex` |
| 4. Desarrollo e implementación | [Guía 4](Contextos/Por_Capitulo/04_Desarrollo_e_Implementacion.md) | `tex-thesis-template/contenido/04_desarrollo_e_implementacion.tex` |
| 5. Resultados, por desarrollar después | [Guía 5](Contextos/Por_Capitulo/05_Resultados.md) | `tex-thesis-template/contenido/05_resultados.tex` |

Los cinco archivos de `contenido/` reproducen la estructura del índice y están preparados para incorporar texto sección por sección. Los `.tex` de ejemplo originales de la plantilla no se cargan en `main.tex`. `Indice.md` no incluye conclusiones; el archivo de ejemplo `conclusiones.tex` permanece fuera de la compilación hasta que Nelson defina esa parte.

## Estructura

```text
Nelson/
├── README.md
├── Indice.md
├── Contextos/Por_Capitulo/
├── Desarrollos/
├── Resultados/
├── Referencias/
└── tex-thesis-template/
```

- `Indice.md` contiene la estructura prevista de la memoria. No debe usarse como fuente de hechos técnicos o resultados.
- `Contextos` contiene información del proyecto, reglas de escritura, asuntos pendientes y guías por capítulo.
- `Contextos/06_Mapa_de_Evidencia_y_Fichas.md` indica la fuente admisible para cada capítulo y resume lo observado estáticamente en cada notebook. Es una guía de procedencia, no resultados de una ejecución nueva.
- `Desarrollos` contiene los seis notebooks de las actividades 1 a 6 y el documento del procedimiento CDC. Los notebooks se consultan para conocer cómo se desarrolló el trabajo; no se ejecutan.
- `Resultados` contiene un registro provisional de cifras reportadas en actividades anteriores. Requieren aclarar su procedencia y las condiciones en que se obtuvieron antes de incorporarse a la memoria.
- `Referencias` contiene material bibliográfico sobre calidad de datos. Una referencia no demuestra por sí sola que una práctica se haya aplicado en el proyecto.
- `tex-thesis-template/contenido/` contiene los cinco capítulos LaTeX de trabajo; `main.tex` los integra. La versión definitiva se mantiene en Overleaf. Los ejemplos y referencias de muestra de la plantilla no son fuentes sobre Copec ni deben copiarse como contenido académico.

## Regla sobre resultados

Los resultados reportados dependen del dataset, fecha de extracción, ambiente, filtros y versión del desarrollo utilizados en su momento. Por esta razón, los contextos no contienen cifras ni conclusiones cuantitativas. El [registro provisional de resultados](Resultados/00_Registro_Provisional.md) conserva algunas cifras reportadas sin presentarlas como resultados definitivos.

Cuando se documenten resultados, cada uno deberá indicar como mínimo:

- Dataset y fuente.
- Fecha o período de extracción.
- Ambiente.
- Filtros aplicados.
- Unidad de análisis.
- Versión o estado del desarrollo que originó el resultado, si se conoce.

## Alcance de esta carpeta

Las actividades 1 a 6 se desarrollaron en notebooks Jupyter. Estos notebooks se usan únicamente para examinar cómo se construyó cada desarrollo; no se ejecutan ni se utilizarán para recalcular resultados. Su contenido funcional y técnico está resumido en los contextos de esta carpeta. En la actividad 7, Nelson implementó varias tareas CDC en AecorSoft Data Integrator sobre una máquina virtual de Copec para las tablas utilizadas en los notebooks. `CDHDR` y `CDPOS` se configuraron en Append para auditoría; las demás tablas identificadas se configuraron en Merge. Los pasos realizados se describen en el contexto CDC. No se dispone aquí de datos replicados ni métricas de esas tareas. Esta ausencia no convierte el desarrollo en una propuesta teórica.

## Uso con un LLM

Para redactar una sección, ubicarla primero en el índice, leer la guía de su capítulo, el [mapa de evidencia y fichas](Contextos/06_Mapa_de_Evidencia_y_Fichas.md), el contexto especializado y el archivo LaTeX correspondiente. Trabajar solo el capítulo solicitado. Si un título del índice presupone un hecho no confirmado, mantener el título pero delimitar el contenido sin inventarlo. Consultar el registro de resultados solo para analizarlos; no citar sus cifras hasta identificar el origen y las condiciones con que se obtuvieron. No solicitar ni intentar ejecutar los notebooks.
