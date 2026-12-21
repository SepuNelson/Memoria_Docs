**Auditoría de transacciones y roles en SAP:** El esquema de autorizaciones en el ERP requiere asegurar que las acciones ejecutadas por los usuarios se alineen estrictamente con sus perfiles de acceso asignados. El desafío técnico radica en extraer, unificar y agregar la información proveniente de las tablas de logs de modificaciones en SAP, acotando el procesamiento de datos a un grupo específico de usuarios y un conjunto predeterminado de transacciones críticas. Mediante este consolidado de datos, se busca cruzar las modificaciones efectivamente realizadas con la matriz teórica de permisos para detectar perfiles que ejecutaron acciones o cambios que teóricamente no deberían tener habilitados.



**Tabas involucradas:** CDHDR, CDPOS, ADCP y USR21



Consideraciones: Se extrae un Join de CDHDR + CDPOS por fecha para no explotar la vm de BigQuery



**Procedimiento:**

============================================================================================================================

**01 - Data Profiling**

Para la tabla CDHDR + CDPOS (*Todos estos datos están filtrados por usuario y transacciones*):



Index: 1216051 entries, 15 to 23972742

Data columns (total 9 columns):

&#x20;#   Column          Non-Null Count    Dtype

\---  ------          --------------    -----

&#x20;0   Usuario         1216051 non-null  object

&#x20;1   Transacción     1216051 non-null  object

&#x20;2   ID Objeto       1216051 non-null  object

&#x20;3   Tabla           1216051 non-null  object

&#x20;4   Campo           1216051 non-null  object

&#x20;5   Valor Anterior  1216051 non-null  object

&#x20;6   Valor Nuevo     1216051 non-null  object

&#x20;7   Fecha           1216051 non-null  dbdate

&#x20;8   Hora            1216051 non-null  dbtime

dtypes: dbdate(1), dbtime(1), object(7)

memory usage: 92.8+ MB

Usuario               1

Transacción           3

ID Objeto         46372

Tabla                12

Campo                30

Valor Anterior    31747

Valor Nuevo           5

Fecha                 6

Hora              20784



Para la tabla ADCP:



Data columns (total 5 columns):

&#x20;#   Column      Non-Null Count   Dtype

\---  ------      --------------   -----

&#x20;0   PERSNUMBER  734143 non-null  int64

&#x20;1   DEPARTMENT  734143 non-null  object

&#x20;2   FUNCTION    734143 non-null  object

&#x20;3   BUILDING    734143 non-null  object

&#x20;4   FLOOR       734143 non-null  object

dtypes: int64(1), object(4)

memory usage: 28.0+ MB

PERSNUMBER    726462

DEPARTMENT      2948

FUNCTION        5487

BUILDING         804

FLOOR             47



Para la tabla USR21:



RangeIndex: 2445 entries, 0 to 2444

Data columns (total 2 columns):

&#x20;#   Column      Non-Null Count  Dtype

\---  ------      --------------  -----

&#x20;0   BNAME       2445 non-null   object

&#x20;1   PERSNUMBER  2445 non-null   int64

dtypes: int64(1), object(1)

memory usage: 38.3+ KB

BNAME         2445

PERSNUMBER    2445



============================================================================================================================

**02 - Data Pre-Cleaning**

Para la tabla CDHDR + CDPOS se seleccionaron las columnas USERNAME, TCODE, OBJECTID, TABNAME, FNAME, VALUE\_OLD, VALUE\_NEW, UDATE y UTIME

Se mapearon los nombres de las columnas



Para la tabla ADCP se seleccionaron las columnas PERSNUMBER, DEPARTMENT, FUNCTION, BUILDING y FLOOR

Se pasa la columna PERSNUMBER a int



Para la tabla USR21 se seleccionaron las columnas BNAME y PERSNUMBER

Se pasa la columna PERSNUMBER a int



============================================================================================================================

**03 - Data Blending**

Se cruzaron los datos de las tablas ADCP y USR21

&#x20; - Inner Join de tablas ADCP y USR21

&#x20;   - 1980 registros

&#x20;   - 1980 Usuarios diferentes



============================================================================================================================

**04 - Data Post-Cleaning**

Se hizo un strip al nombre de usuarios de los dataframes df\_cdhdr\_x\_cdpos y df\_usr21\_x\_adcp



============================================================================================================================

**05 - Data Transformation**

Para la tabla df\_usr21\_x\_adcp se mapearon los nombres de las columnas



============================================================================================================================

**06 - Data Quality**

Se guarda el movimiento de SAP de un grupo de usuarios en un grupo de transacciones en una tabla final que identifica el

usuario, transacción, fecha, hora, cambios, jefatura, rol, etc.

La idea es que se pueda identificar quienes modifican en SAP y se tenga una auditoria de esto, además de atrapar posibles

futuros problemas.



============================================================================================================================

