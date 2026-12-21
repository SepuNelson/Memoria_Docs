**Completitud y consistencia de datos maestros por vistas de SAP en materiales (MARA):** El maestro de materiales en SAP S/4 HANA está estructurado en base a múltiples vistas organizacionales (Datos Básicos, Compras, Ventas, Contabilidad, entre otras), las cuales determinan la operatividad del material en los distintos módulos del ERP. Un material activo en el sistema debe contar de forma mandatoria con ciertas vistas habilitadas para no bloquear los procesos logísticos y financieros de COPEC. El desafío técnico consiste en analizar a nivel de base de datos la existencia y consistencia de estas vistas para el universo completo de materiales, detectando huérfanos (por ejemplo, materiales activos sin la vista obligatoria de Datos Básicos) y midiendo el nivel de completitud general de cada vista para asegurar una transición fluida al nuevo ERP. El estudiante debe entregar un reporte analítico de consistencia estructural que sectorice el maestro de materiales según su presencia o ausencia en las vistas mandatorias de SAP.



**Tablas involucradas:** MARA, MARC y MSTA

&#x20; - MARA:   51775 registros

&#x20; - MARC:  210519 registros

&#x20; - MSTA: 1836390 registros



**Procedimiento:**

============================================================================================================================

**01 - Data Profiling**

Para la tabla MARA:



RangeIndex: 51939 entries, 0 to 51938

Data columns (total 5 columns):

&#x20;#   Column  Non-Null Count  Dtype

\---  ------  --------------  -----

&#x20;0   MATNR   51939 non-null  object

&#x20;1   MTART   51939 non-null  object

&#x20;2   VPSTA   51939 non-null  object

&#x20;3   LVORM   51939 non-null  object

&#x20;4   MSTAE   51939 non-null  object

dtypes: object(5)

memory usage: 2.0+ MB

MATNR    51939

MTART       27

VPSTA     1984

LVORM        2

MSTAE        6

&#x20;

Para la tabla MARC:



RangeIndex: 211062 entries, 0 to 211061

Data columns (total 5 columns):

&#x20;#   Column  Non-Null Count   Dtype

\---  ------  --------------   -----

&#x20;0   MATNR   211062 non-null  object

&#x20;1   WERKS   211062 non-null  object

&#x20;2   PSTAT   211062 non-null  object

&#x20;3   LVORM   211062 non-null  object

&#x20;4   MMSTA   211062 non-null  object

dtypes: object(5)

memory usage: 8.1+ MB

MATNR    51774

WERKS     1257

PSTAT     1382

LVORM        2

MMSTA        5

&#x20;

Para la tabla MSTA:



&#x20;RangeIndex: 1836390 entries, 0 to 1836389

Data columns (total 16 columns):

&#x20;#   Column  Dtype

\---  ------  -----

&#x20;0   MANDT   object

&#x20;1   MATNR   object

&#x20;2   STATM   object

&#x20;3   WERKS   object

&#x20;4   VKORG   object

&#x20;5   VTWEG   object

dtypes: dbdate(2), object(14)

memory usage: 224.2+ MB

MANDT        1

MATNR    51843

STATM       13

WERKS     1258

VKORG       26

VTWEG       20



============================================================================================================================

**02 - Data Pre-Cleaning**

Para la tabla MARA se seleccionaron las columnas MATNR, MTART, VPSTA, LVORM, MSTAE

&#x20; - 51939 registros

&#x20; - 51939 MATNR diferentes

&#x20; -    27 MTART diferentes

Se renombró la columna LVORM a LVORM\_MARA

Se reemplazan todos los valores vacíos por NaN

Se limpian los 0s a la izquierda de los códigos de la columna MATNR



Para la tabla MARC se seleccionaron las columnas MATNR, WERKS, PSTAT,LVORM y MMSTA

&#x20; - 211062 registros

&#x20; -  51774 MATNR diferentes

&#x20; -   1257 WERKS diferentes

Se renombró la columna LVORM a LVORM\_MARC

Se reemplazan todos los valores vacíos por NaN

Se limpian los 0s a la izquierda de los códigos de la columna MATNR





Para la tabla MSTA se seleccionaron las columnas MATNR, STATM, WERKS, LGORT, LGNUM, LGTYP, VKORG, VTWEG

&#x20; - 1836390 registros

&#x20; -   51843 MATNR diferentes

&#x20; -    1257 WERKS diferentes

&#x20; -      25 VKORG diferentes

&#x20; -      19 VTWEG diferentes

Se reemplazan todos los valores vacíos por NaN

Se limpian los 0s a la izquierda de los códigos de la columna MATNR



============================================================================================================================

**03 - Data Blending**

Se cruzaron los datos de las tablas MARA y MARC

&#x20; - Left Join de tablas MARA y MARC

&#x20;   - 211227 registros

&#x20;   -  51939 MATNR diferentes

&#x20;   -     27 MTART diferentes

&#x20;   -   1257 WERKS diferentes

&#x20;   -



Se cruzaron los datos de las tablas MSTA y MARA

&#x20; - Inner Join de tablas MSTA y MARA (se agregó el MTART a MSTA)

&#x20;   - 1836390 registros

&#x20;   -   51843 MATNR diferentes

&#x20;   -      27 MTART diferentes

&#x20;   -    1257 WERKS diferentes

&#x20;   -      25 VKORG diferentes

&#x20;   -      19 VTWEG diferentes



============================================================================================================================

**04 - Data Post-Cleaning**

Para el dataframe df\_msta\_x\_mara se separaron 3 dataframes, de manera que estos sean de mayor aporte en el valor final del dashboard

&#x20; - df\_general usé solo las columnas MATNR, MTART, LVORM\_MARA, MSTAE, STATM

&#x20; - df\_centro usé solo las columnas MATNR, MTART, WERKS, LVORM\_MARA, MSTAE, STATM

&#x20; - df\_grupos usé solo las columnas MATNR, MTART, VKORG, VTWEG, LVORM\_MARA, MSTAE, STATM

Eliminé valores posiblemente duplicados en cada dataframe



============================================================================================================================

**05 - Data Transformation**

**Análisis 1**

Se realizó un mapeo de los materiales en relación a las vistas que pertenecían (Combinación de VPSTA y PSTAT = 15 diferentes)

Se pivotearon las columnas de las vistas

&#x20; - 3168405 registros (210519 x 15)



**Análisis 2**

Se realizó un análisis de la tabla MSTA que contiene materiales, centros, organizaciones de venta, canales de venta y la vista que posee presencia

Se pivoteó df\_general

&#x20; - 829488 registros (51843 x 16)



Se pivoteó df\_centro

&#x20; - 4202096 registros (262631 x 16)



Se pivoteó df\_grupos

&#x20; - 2168480 registros (135530 x 16)



============================================================================================================================

