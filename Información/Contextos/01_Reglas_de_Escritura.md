---
id: CTX-01
version: 2.2
fecha_actualizacion: 2026-09-25
---

# Reglas de escritura

## Estilo

- Escribir en español formal, claro y directo.
- Explicar la relación entre problema, procedimiento y aporte.
- Preferir expresiones como `se analizó`, `se implementó` y `se identificó` cuando corresponda.
- Definir las siglas en su primera aparición.
- Evitar afirmaciones promocionales o absolutas.
- Presentar los notebooks como registro del desarrollo de un procedimiento común, no como tareas aisladas ni como instrucciones de ejecución actual.

## Función de las partes de la memoria

- **Resumen:** indicar brevemente qué se hizo, el método solo en lo necesario, los resultados principales que estén validados y su relevancia. No prometer resultados todavía no disponibles. La plantilla reserva como máximo media página para resumen y palabras clave, y pide un *abstract* en inglés equivalente; admite hasta cinco palabras clave.
- **Introducción:** ofrecer contexto, naturaleza y alcance del problema, tipo de solución, metodología a grandes rasgos y recorrido del documento. A diferencia del resumen, debe ayudar a entender **cómo** se desarrolló la memoria sin adelantar el detalle técnico.
- **Definición del problema:** explicar situación inicial, actores afectados, dificultades y consecuencias de no intervenir. No formular una solución como si fuese el problema.
- **Marco conceptual:** definir solo conceptos, métodos y herramientas necesarios para comprender el trabajo; relacionarlos con el caso y sustentar afirmaciones generales con bibliografía pertinente y comprobada.
- **Propuesta y desarrollo:** explicar el diseño y el aporte de Nelson; luego detallar separadamente lo que efectivamente se implementó. No confundir una capacidad de la herramienta con una función configurada en Copec.
- **Validación y resultados:** escoger una forma de validación acorde al trabajo y a la evidencia disponible (aplicación a casos, revisión funcional, pruebas o comparación de indicadores, según corresponda). No afirmar pruebas, encuestas, métricas pre/post o monitoreo que no se realizaron.
- **Conclusiones:** sintetizar logros sustentados, cumplimiento de objetivos, aportes, limitaciones y recomendaciones o trabajo futuro, sin introducir resultados nuevos.

## Terminología

Utilizar estas formas:

- Copec S.A.
- SAP ECC.
- SAP S/4HANA.
- Google Cloud Platform o GCP.
- BigQuery.
- Looker Studio.
- Jupyter Notebook.
- Business Partner o BP.
- Change Data Capture o CDC.

Los nombres de tablas y campos se escriben en mayúsculas y con formato monoespaciado, por ejemplo `KNA1` y `KUNNR`.

## Evidencia

- Distinguir hechos confirmados, interpretaciones, propuestas y pendientes.
- Aplicar los estados y el mapa de fuentes de `Contextos/06_Mapa_de_Evidencia_y_Fichas.md`. En el desarrollo, fundamentar cada descripción técnica en el notebook del caso o, para CDC, en la confirmación de Nelson y el «Manual de creación».
- No inventar tablas, campos, reglas, arquitecturas o decisiones.
- No presentar una regla técnica como regla de negocio validada sin confirmación.
- No afirmar que los datos quedaron corregidos si solo se detectaron inconsistencias.
- En la auditoría de transacciones se analizaron modificaciones observadas; no se realizó el cruce con una matriz de permisos. No describir excepciones de autorización como resultado obtenido.
- `Indice.md` y `Desarrollos/` son inmutables en esta etapa. No editar, renombrar, mover ni ejecutar esos materiales. Un título del índice organiza la redacción, pero no convierte en hecho aquello que presupone.

## Resultados variables

Los resultados cuantitativos no forman parte del contexto estable. Toda cifra debe conservar:

- Dataset utilizado.
- Fecha o período.
- Ambiente y filtros.
- Unidad de análisis.
- Versión o estado del desarrollo original, si se conoce.
- Procedencia verificable de la cifra reportada.

Si falta alguno de estos antecedentes, utilizar `[PENDIENTE DE VALIDACIÓN]`. No combinar cifras obtenidas con datasets o condiciones diferentes. No ejecutar notebooks para completar antecedentes faltantes.

## Privacidad

- No incorporar identificadores personales, credenciales ni información interna innecesaria en el texto o las figuras. Nelson retiró las salidas de la mayoría de los notebooks; aún quedan salidas en `NS_AUD_KNA1.ipynb`. Antes de compartir un extracto o imagen, comprobar que no exponga datos personales. No alterar `Desarrollos/` durante esta revisión.
- Usar datos sintéticos cuando un ejemplo no necesite valores reales.

## Convenciones de presentación y LaTeX

- La plantilla disponible indica una extensión máxima de 100 páginas para la memoria completa, incluidos los anexos; confirmar su vigencia institucional antes de la entrega. Los anexos son optativos, complementan los capítulos y se identifican por letras.
- Las figuras llevan número, título y fuente o autor **debajo**; las tablas, **encima**. Referenciarlas desde el texto y ubicarlas cerca de su primera mención cuando sea posible. «Elaboración propia» solo si Nelson produjo el elemento.
- Usar notas al pie para aclaraciones útiles, no como sustituto de una referencia bibliográfica. Escribir en cursiva los términos extranjeros no incorporados al español; mantener una grafía consistente para nombres de productos y siglas.
- Mantener un glosario de siglas en orden alfabético. Incorporar solo fuentes reales y verificadas a `tex-thesis-template/bibliografia.bib`; sus entradas de ejemplo no pertenecen a esta memoria.
- Respetar la configuración tipográfica de `tex-thesis-template/main.tex` en lugar de reescribirla al redactar capítulos. La plantilla usa página carta, 12 puntos, Calibri o Carlito y bibliografía `apalike-es`.
- La plantilla orienta a desarrollar las conclusiones en al menos cinco páginas; tratar esa extensión como indicación de la plantilla, no como permiso para repetir contenido ni como requisito institucional actualizado sin confirmación.

## Instrucciones para un LLM

1. Leer el contexto general y estas reglas.
2. Leer solo el contexto especializado necesario.
   Para desarrollar el capítulo 4, consultar también `Contextos/06_Mapa_de_Evidencia_y_Fichas.md` y verificar cada afirmación contra el notebook correspondiente mediante lectura estática.
3. No utilizar resultados históricos como valores permanentes.
4. Marcar la información faltante en lugar de completarla por inferencia.
5. Distinguir SAP ECC como contexto de origen y SAP S/4HANA como destino de la migración, salvo evidencia de otra etapa.
6. Separar lo implementado, lo validado y lo propuesto.
7. Tratar las tareas CDC como implementaciones realizadas por Nelson en AecorSoft Data Integrator para las tablas usadas en los notebooks. `CDHDR` y `CDPOS` utilizaron Append; las demás tablas identificadas utilizaron Merge. Describir las acciones realizadas en pasado. No se contará con acceso a la máquina virtual para comprobar su estado actual; no convertir esta condición automáticamente en una frase de la memoria ni inferir parámetros que no estén documentados.
8. Analizar los notebooks solo mediante lectura del código y de su documentación disponible. No ejecutarlos ni presentar una ejecución nueva como parte de esta memoria.
9. Redactar un solo capítulo por solicitud, en su archivo de `tex-thesis-template/contenido/`. El capítulo 5 permanece pendiente hasta que Nelson lo solicite. La versión final se mantiene en Overleaf.

## Uso de los materiales de Nelson

- `Indice.md` define la estructura prevista, pero sus títulos no prueban que un resultado exista.
- `Contextos/Por_Capitulo/` indica qué revisar y cómo abordar cada capítulo.
- `Contextos/06_Mapa_de_Evidencia_y_Fichas.md` relaciona capítulos y casos con sus fuentes y límites; no reemplaza la revisión de las celdas de cada notebook.
- `tex-thesis-template/contenido/` contiene los archivos LaTeX de trabajo, uno por capítulo del índice. Sus títulos son estructura, no evidencia. El texto que se escriba allí debe contrastarse con fuentes antes de considerarse definitivo.
- `Desarrollos/` contiene los notebooks para lectura estática y el procedimiento CDC. Del documento CDC se utiliza únicamente la sección de creación de tareas para describir la implementación; no se infieren métricas de operación.
- `Referencias/` y la bibliografía de trabajo en `tex-thesis-template/bibliografia.bib` sirven para sustentar conceptos y citas tras comprobar su contenido, no para demostrar que una práctica fue aplicada en Copec.
- `tex-thesis-template/` es la carpeta LaTeX de trabajo previa a Overleaf. Los `.tex` originales de ejemplo no cargados en `main.tex` y su bibliografía de muestra aportan solo formato y orientación, no hechos sobre Copec.
