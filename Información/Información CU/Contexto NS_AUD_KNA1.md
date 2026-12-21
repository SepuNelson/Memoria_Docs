**Auditoría y monitoreo de modificaciones en la tabla KNA1:** En la transición hacia el modelo de Business Partner (BP) en SAP S/4HANA, la tabla maestro de deudores (KNA1) sufre constantes alteraciones que impactan directamente la facturación, crédito y cobranza al ser un maestro compartido por diversas áreas. El desafío consiste en extraer y transformar los registros crudos de auditoría del historial de modificaciones (CDHDR y CDPOS vinculadas al objeto de cliente) para detectar patrones desordenados de edición y campos críticos alterados. El estudiante debe entregar un dashboard analítico de monitoreo en tiempo real (o con refresco programado) que consolide el status quo de las modificaciones sobre KNA1, permitiendo parametrizar y visualizar a los usuarios modificadores, los clientes impactados, los campos alterados y el rango de fechas para la gobernanza del maestro de clientes.



**Tabas involucradas:** CDHDR, CDPOS y KNA1



**Procedimiento:**

============================================================================================================================

**01 - Data Profiling**

Varía según las fechas de como se extrae la tabla CDHDR y CDPOS



Para la tabla KNA1:



Data columns (total 8 columns):

&#x20;#   Column  Non-Null Count   Dtype 

\---  ------  --------------   ----- 

&#x20;0   KUNNR   348842 non-null  object

&#x20;1   NAME1   348842 non-null  object

&#x20;2   NAME3   348842 non-null  object

&#x20;3   STRAS   348842 non-null  object

&#x20;4   LZONE   348842 non-null  object

&#x20;5   LOEVM   348842 non-null  object

&#x20;6   SPERR   348842 non-null  object

&#x20;7   KTOKD   348842 non-null  object

dtypes: object(8)

memory usage: 21.3+ MB

KUNNR    348842

NAME1    120223

NAME3    154007

STRAS    168902

LZONE      1066

LOEVM         2

SPERR         2

KTOKD        19



============================================================================================================================

**02 - Data Pre-Cleaning**

Para la tabla CDHDR + CDPOS se seleccionaron las columnas USERNAME, TCODE, OBJECTID, TABNAME, FNAME, VALUE\_OLD, VALUE\_NEW,

UDATE y UTIME

Se limpian los ceros a la izquierda dela columna OBJECTID (Código de Cliente)

Se hace un strip a la columna TABNAME



Para la tabla KNA1 se seleccionaron las columnas KUNNR, NAME1, NAME3, STRAS, LZONE, LOEVM,SPERR y KTOKD

Se limpian los ceros a la izquierda dela columna KUNNR (Código de Cliente)



============================================================================================================================

**03 - Data Blending**

Se cruzaron los datos de las tablas CDHDR + CDPOS y KNA1

&#x20; - Left Join de tablas CDHDR + CDPOS y KNA1

&#x20;   - 609002 registros desde 01-01-2020 hasta hoy



============================================================================================================================

**04 - Data Post-Cleaning**

No se realizó Data Post-Cleaning



============================================================================================================================

**05 - Data Transformation**

Se mapearon los nombres de las columnas del dataframe df\_aud\_sap\_x\_kna1



============================================================================================================================

**06 - Data Quality**

Se debe generar un dashboard con la tabla final resultante de todo el proceso anterior, buscando que se filtre por usuarios,

fechas, petición de borrado, bloqueo central y grupo de cuentas.



============================================================================================================================

