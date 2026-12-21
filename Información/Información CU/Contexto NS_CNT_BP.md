**Gestión de contactos:** En el nuevo modelo de BP de SAP S4HANA, las personas de contacto asociadas a los deudores pasar a ser también business partners. Lo cual genera una oportunidad de reducir duplicidades de datos cuando estos representan a una misma persona natural. En esa línea se pretende unificar estos datos y realizar limpiezas masivas para las distintas funciones de contacto de manera paulatina para no afectar la operación.  Actualmente la fuente de información es un sistema legado lo cual será reemplazado por un CRM (Salesforce) por lo cual se deberá usar esta como Golden record y adaptarlo al modelo de datos de SAP para que el CRM pueda consumir esta información.



**Tablas involucradas:** KNVK y ADR6

&#x20; - KNVK:

&#x20; - ADR6:



**Procedimiento:**

============================================================================================================================

**01 - Data Profiling**

Para la tabla KNVV:



RangeIndex: 340982 entries, 0 to 340981

Data columns (total 6 columns):

&#x20;#   Column  Non-Null Count   Dtype

\---  ------  --------------   -----

&#x20;0   KUNNR   340982 non-null  object

&#x20;1   PARNR   340982 non-null  object

&#x20;2   NAMEV   340982 non-null  object

&#x20;3   NAME1   340982 non-null  object

&#x20;4   TELF1   340982 non-null  object

&#x20;5   PRSNR   340982 non-null  object

dtypes: object(6)

memory usage: 15.6+ MB

KUNNR     98423

PARNR    340982

NAMEV     27571

NAME1     41051

TELF1     50266

PRSNR    340982



Para la tabla ADR6:



RangeIndex: 2290414 entries, 0 to 2290413

Data columns (total 4 columns):

&#x20;#   Column      Dtype

\---  ------      -----

&#x20;0   ADDRNUMBER  object

&#x20;1   PERSNUMBER  object

&#x20;2   SMTP\_ADDR   object

&#x20;3   SMTP\_SRCH   object

dtypes: object(4)

memory usage: 69.9+ MB

ADDRNUMBER    1600800

PERSNUMBER     653673

SMTP\_ADDR      446358

SMTP\_SRCH      422785



============================================================================================================================

**02 - Data Pre-Cleaning**

Para la tabla KNVV se seleccionaron las columnas KUNNR, PARNR, NAMEV, NAME1, TELF1 y PRSNR

&#x20; -  340982 registros



Para la tabla ADR6 se seleccionaron las columnas ADDRNUMBER, PERSNUMBER, SMTP\_ADDR y SMTP\_SRCH

&#x20; - 2290414 registros



============================================================================================================================

**03 - Data Blending**

Se cruzaron los datos de las tablas KNVK y ADR6

&#x20; - Left Join de tablas KNVK y ADR6

&#x20;   - 340982 registros

Curiosamente se generan más datos, no se puede hacer el merge con 2 campos importantes



============================================================================================================================

**04 - Data Post-Cleaning**

Se estandarizan los valores faltantes con nan

Se estandarizan los nombres de las columnas NAMEV y NAME1

Se reordenan las columnas



============================================================================================================================

**05 - Data Transformation**

No se hizo Data Transformation



============================================================================================================================

**06 - Data Quality**

INCONSISTENCIA 1: Registros de teléfono con el formato incorrecto

&#x20; -  510 registros con diferente formato de número de teléfono



INCONSISTENCIA 2: Registros de correo con el formato incorrecto

&#x20; - 42477 registros



INCONSISTENCIA 3: Registros con NaN en teléfono y correo

&#x20; - 22569 registros



INCONSISTENCIA 4: Duplicados en correo

&#x20; - 220352 registros



INCONSISTENCIA 5: Duplicados en teléfono

&#x20; - 59065 registros



INCONSISTENCIA 6: Duplicados en código contacto

&#x20; - 5733 registros



En total son 270606 registros los que tienen inconsistencias y son 76109 los registros que se mantienen



============================================================================================================================

