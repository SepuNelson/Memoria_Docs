# Base de Diseño y Contenidos — Presentación Memoria Copec S.A.

Documento maestro de referencia para construir, comparar, depurar y cerrar la presentación de defensa (`Presentacion_Memoria_COPEC_S4HANA.pptx`) a partir de la plantilla oficial (`Presentacion Memoria.pptx.pptx`).

---

## 1. Reglas de diseño y contenido

1. **Duración objetivo final:** **~17–18 minutos** (margen cómodo bajo el máximo de 20–25 min). El archivo actual incluye **variantes de comparación lado a lado** para elegir el estilo preferido y luego eliminar las descartadas.
2. **Cantidad de láminas flexible:** se ajusta al contenido, manteniendo **1 solo foco visual por lámina** y **mínimo texto** (**cero párrafos**).
3. **Respetar tipografía de títulos de la plantilla:** títulos grandes y limpios (`~50–58 pt` negrita, alineados al formato de `Presentacion Memoria.pptx.pptx`) sin subtítulos pequeños superiores que reduzcan el título.
4. **Sin recuadros de resumen al pie de las láminas:** no se colocan franjas/recuadros inferiores de conclusión en cada slide; el detalle complementario va en la exposición oral y en las **Notas del Orador**.
5. **Pie de página limpio y minimalista:**
   - **Sin** texto `Copec S.A. · Migración SAP S/4HANA`.
   - **Sin** botón separado `↑ Índice`.
   - **Solo** el recuadro de numeración (`NN / TOTAL`) en la esquina inferior derecha, con el **hipervínculo de retorno al Índice integrado directamente en ese mismo recuadro**.
6. **Sobriedad visual (fiel a la plantilla):** fondos `#FFFFFF`, `#EEF3F6` y `#F4F6F9`; acento estructural `#004268` / `#006092`; tricolor institucional (`#D20121`, `#F8B101`, `#006092`) únicamente en barras y separadores propios de la plantilla.
7. **Figuras del PDF coloreadas sobriamente:** almacenadas en `Presentación/Figuras/` (`12` diagramas incluyendo `Diagrama4.2_color.png`).
8. **Sin bloque de limitaciones:** exponer únicamente los puntos clave positivos y verificables acordados.
9. **Portada y Cierre idénticas:** mismo diseño institucional con **`Memoria para optar al título de Ingeniero Civil en Informática`** ubicado **justo debajo del título**.
10. **Separación estricta de metodología (`FX`) y Resultados:** cada fase `F0`–`F5` cuenta con al menos 1 lámina dedicada (algunas con 2) **sin resultados mezclados**; todos los **Resultados** se presentan en una sección dedicada **después** de finalizar el recorrido de `F0`–`F5`.

---

## 2. Mapa actual de láminas y variantes de comparación (`44` slides en el PPTX)

*(En modo comparación no se eliminó ninguna lámina anterior; las alternativas de plantilla están ubicadas inmediatamente al lado de cada versión actual para comparar y escoger).*

| Slides | Sección | Contenido / Variante de plantilla (`Presentacion Memoria.pptx.pptx`) |
|---|---|---|
| `01` | **Portada** | Identidad UTFSM + COPEC, título, subtítulo oficial bajo el título y créditos. |
| `02` | **Índice (Actual)** | 8 tarjetas clicables (2×4) con salto directo a cada sección. |
| `03` | **Índice · Alt. `Slide 05`** | Split blanco (5 ítems) + panel marino con margen blanco derecho (3 ítems) · 8 clicables. |
| `04` | **Índice · Alt. `Slide 06`** | Igual a `Slide 05`, pero panel marino *full-bleed* hasta el borde derecho · 8 clicables. |
| `05` | **Contexto (Actual)** | Línea de tiempo SAP ECC → S/4HANA (`Diagrama1.1_color.png`). |
| `06` | **Contexto/Problema · `Slide 07`** | Comparación `ANTES · SAP ECC` vs. `DESPUÉS · SAP S/4HANA` (versiones 2027→2040, BP, CDC, auditoría). |
| `07` | **Definición del Problema** | Contexto del problema, 6 frentes y frontera de solo lectura en GCP (`Diagrama1.2_color.png`). |
| `08` | **Objetivo General e Hipótesis** | Enunciado central e hipótesis verificable. |
| `09` | **Objetivos Específicos (Actual)** | Tabla sobria `OE1–OE5` estilo `Slide 08` (espejo de Validación). |
| `10` | **Objetivos Específicos · Alt. `Slide 04`** | 5 filas limpias con barras verticales de color (`OE1–OE5`). |
| `11` | **Estado del Arte (Actual)** | 4 columnas numeradas estilo `Slide 09` + 6 dimensiones DAMA. |
| `12` | **Estado del Arte (1/2) · `Slide 03.2`** | Dos columnas: `TDQM (4 fases)` \| `DMAIC / TIQM (5 fases)`. |
| `13` | **Estado del Arte (2/2) · `Slide 03.2`** | Dos columnas: `CDQ (3 macrofases)` \| `Flujo Lineal (5 fases) y Base DAMA`. |
| `14` | **Metodología Implementada** | Ciclo de 6 fases + PDCA (`Diagrama2.4.1_color.png`) + 3 justificaciones breves. |
| `15` | **Arquitectura en GCP** | Arquitectura de 5 capas (`Diagrama3.2_color.png`). |
| `16` | **Habilitador · Ingesta CDC (ADI)** | Configuración *Table CDC Group* (`Diagrama4.2_color.png`: *Automerge/Upsert* vs. *Append*). |
| `17` | **F0 · Data Profiling (1/2)** | Modelo relacional SAP en 3 dominios (`Diagrama2.3.2_color.png`). |
| `18` | **F0 · Volúmenes Perfilados (2/2)** | Tabla `Slide 08` con registros base perfilados en BigQuery (`KNVV 1,32 M`, `ADR6 2,29 M`, `CDPOS 51,80 M`). |
| `19` | **F1 · Data Pre-Cleaning** | Tabla `Slide 08` de normalización de llaves, filtros `BUKRS=1000`/`SPRAS=S`, texto y respaldo Raw. |
| `20` | **F2 · Data Blending** | Árbol de decisión CDC y uniones *Left Join* vs. *Inner Join* (`Diagrama3.4_color.png`). |
| `21` | **F3 · Data Post-Cleaning** | `Slide 03.2`: control de expansión post-cruce (`+5.733 ADR6`) y similitud léxica (`thefuzz ≥ 80`, `RapidFuzz ≥ 98`). |
| `22` | **F4 · Data Transformation (1/2)** | Descomposición `PSTAT`/`STATM` a 16 vistas y 4 tablas `ds_dq` (`Diagrama4.3_color.png`). |
| `23` | **F4 · Salidas Analíticas (2/2)** | `Slide 03.2`: matrices Excel (`openpyxl`) vs. tablas BigQuery + Looker Studio. |
| `24` | **F5 · Reglas de Calidad (DAMA)** | Tabla `Slide 08` de reglas e indicadores `I1–I6` / `PTF` / meta `0 %` (sin resultados todavía). |
| `25` | **Resultados · Ingesta CDC (PDF)** | `Diagrama5.1_color.png` (`−80 %` tiempo paralelo, `52,88 M` filas). |
| `26` | **Resultados · Ingesta CDC · `Slide 03`** | KPIs a la izquierda + gráfico sobrio nuevo a la derecha. |
| `27` | **Resultados · Holdings y CeBe (PDF)** | `Diagrama5.2_color.png` (`TVV1T −9,41 %`, `0,08 %` excepciones, `7.777` TCT Premium). |
| `28` | **Resultados · Holdings y CeBe · `Slide 01`** | Dos tarjetas limpias lado a lado con gráficos nuevos de CU-01 y CU-02. |
| `29` | **Resultados · Contactos / BP (PDF)** | `Diagrama5.3_color.png` (`78,05 %` con marcas, `63,55 %` correos duplicados `I4`). |
| `30` | **Resultados · Contactos / BP · `Slide 03`** | KPIs a la izquierda + gráfico sobrio nuevo de CU-04 a la derecha. |
| `31` | **Resultados · Auditoría y SEC (PDF)** | `Diagrama5.4_color.png` (`2,11 %` vs. meta `0 %`, `3` usuarios, mitigación SEC). |
| `32` | **Resultados · Auditoría y SEC · `Slide 03`** | KPIs a la izquierda + gráfico sobrio nuevo de desviación vs. `0 %` a la derecha. |
| `33` | **Síntesis Global de Resultados · `Slide 08`** | Tabla ejecutiva consolidada de `CDC` y `CU-01` a `CU-06`. |
| `34` | **Validación de Objetivos** | Tabla `Slide 08` con cumplimiento 1 a 1 (`OE1–OE5`) y fila final de confirmación de Hipótesis. |
| `35` | **Conclusiones y Aportes (Actual)** | 4 tarjetas sobrias 2×2. |
| `36` | **Líneas de Trabajo Futuro (Actual)** | 3 filas con barras verticales de color (estilo `Slide 04`). |
| `37` | **Conclusiones + Futuro · `Slide 05`** | Agrupadas: 4 Conclusiones (izq.) + 3 Trabajo Futuro (der. marino con margen blanco). |
| `38` | **Conclusiones + Futuro · `Slide 06`** | Agrupadas: igual a `37`, panel marino *full-bleed*. |
| `39` | **Solo Conclusiones · `Slide 05`** | 4 Conclusiones Técnicas (izq.) + 3 Impactos Negocio (der. marino con margen). |
| `40` | **Solo Conclusiones · `Slide 06`** | Igual a `39`, panel marino *full-bleed*. |
| `41` | **Solo Trabajo Futuro · `Slide 05`** | 4 Acciones Técnicas GCP (izq.) + 3 Líneas de Continuidad (der. marino con margen). |
| `42` | **Solo Trabajo Futuro · `Slide 06`** | Igual a `41`, panel marino *full-bleed*. |
| `43` | **Líneas de Trabajo Futuro · `Slide 09`** | Otra plantilla distinta: 3 columnas limpias numeradas (`01`, `02`, `03`) con barra superior corta. |
| `44` | **Cierre** | Idéntica a Portada (`Slide 01`) + recuadro de número con enlace de retorno al Índice. |

---

## 3. Registro de revisiones

| Versión | Fecha | Cambios acordados |
|---|---|---|
| v1.0 | 2026-12-26 | Base inicial: mínimo texto, estética sobria, figuras PDF coloreadas, sin limitaciones, portada = cierre con subtítulo bajo el título. |
| v1.1 | 2026-12-26 | Cantidad de láminas declarada flexible; índice ampliado a 8 secciones clicables. |
| v1.2 | 2026-12-26 | Generadas las 11 figuras coloreadas sobriamente en `Presentación/Figuras/` y primera PPTX completa (20 láminas). |
| v1.3 | 2026-12-26 | Títulos al tamaño de la plantilla; eliminación de recuadros inferiores de resumen y del texto/botón extra del pie (solo número clicable al Índice); separación individual de cada fase `F0–F5`; separación completa de **Resultados** tras `F0–F5`; incorporación de `Diagrama4.2_color.png` y todas las variantes comparativas solicitadas (`Slide 05/06`, `Slide 07`, `Slide 04`, `2× Slide 03.2`, `Slide 03/01/08` en resultados, `6× Slide 05/06` en cierre y `Slide 09` en Trabajo Futuro). |
