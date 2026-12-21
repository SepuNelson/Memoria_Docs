**Homologar holdings en SAP:** El maestro de clientes es compartido por todos los negocios de la compañía lo que ha dado espacio a que cada línea desarrolle su propio modelo de datos. Esto ha generado una arquitectura descentralizada y desordenada la cual pretendemos redefinir y centralizar. El desafío implica recolectar y unificar todos los datos asociados a los grupos económicos o holdings que hay actualmente en el sistema y unificarlos en un nuevo atributo.  El estudiante debe entregar de manera limpia y unificada el holding de cada deudor en base a la información que puedan tener sus solicitantes o cada negocio en específico.



**Tablas involucradas:** KNA1, KNB1, KNVV, TVV1T

&#x20; - KNA1:  340437 registros

&#x20; - KNB1:  356637 registros

&#x20; - KNVV: 1315983 registros

&#x20; - TVV1T:    850 registros



**Procedimiento:**

============================================================================================================================

**01 - Data Profiling**

Para la tabla KNA1:

\----------------------------------

Column | Non-Null Count  | Dtype

\----------------------------------

KUNNR  | 340437 non-null | object

NAME1  | 340437 non-null | object

\----------------------------------



Para la tabla KNB1:

\----------------------------------

Column | Non-Null Count  | Dtype

\----------------------------------

KUNNR  | 327774 non-null | object

KNRZE  | 327774 non-null | object

\----------------------------------



Para la tabla KNVV:

\----------------------------------

Column | Non-Null Count   | Dtype

\----------------------------------

KUNNR  | 1315983 non-null | object

VKORG  | 1315983 non-null | object

VTWEG  | 1315983 non-null | object

SPART  | 1315983 non-null | object

KVGR1  | 1315983 non-null | object

\----------------------------------



Para la tabla TVV1T:

\----------------------------------

Column | Non-Null Count | Dtype

\----------------------------------

KVGR1  | 850 non-null   | object

BEZEI  | 850 non-null   | object

\----------------------------------



============================================================================================================================

**02 - Data Pre-Cleaning**

Para la tabla KNA1 solo se seleccionaron las columnas KUNNR, NAME1, NAME2

&#x20; - 340437 registros

&#x20; - 340437 KUNNR diferentes



Para la tabla KNB1 solo se seleccionaron los valores BURKS = 1000 y posteriormente se tomaron solo las columnas KNRZE y KUNNR

&#x20; - 327774 registros

&#x20; - 327774 KUNNR diferentes

&#x20; -  88431 KNRZE diferentes



Para la tabla KNVV solo se seleccionaron las columnas KUNNR,VKORG, VTWEG, SPART y KVGR1

&#x20; - 1315983 registros

&#x20; -  338172 KUNNR diferentes

&#x20; -     542 KVGR1 diferentes



Para la tabla TVV1T se aplicó la nueva lógica del negocio:

&#x20; - 850 registros

&#x20; La columna BEZEI (Denominación) se dividió en BEZEI\_01 y BEZEI\_02

&#x20;  - BEZEI\_01 contiene valores como: LU, TA, IN, ...

&#x20;  - BEZEI\_02 contiene la denominación con valores duplicados o mal ingresados

&#x20; Limpieza de BEZEI\_02 y estandarización de valores

&#x20; Se aplicó un algoritmo de distancia entre caracteres el cuál entregó una tabla con registros posiblemente mal ingresados

&#x20; Re-estructuración de TVV1T con 9,4% \~ 10% de valores eliminados del original => TVV1T = 770 registros



============================================================================================================================

**03 - Data Blending**

Se cruzaron los datos de las tablas KNVV y TVV1T

&#x20; - Left Join de tablas KNVV y TVV1T

&#x20;   - 1315983 registros

&#x20;   -  338172 KUNNR diferentes

&#x20;   -     508 BEZEI diferentes



Se cruzaron los datos de las tablas KNVV\_TVV1T, KNB1 y KNA1

(Solo se agregan los KNRZE y NAME1 a sus respectivos KUNNR y KNRZE a la tabla KNVV)

&#x20; - Left Join de la tabla anterior (resultante de KNVV\_x\_TVV1T) y KNB1

&#x20;   - 1315983 registros

&#x20;   -   24154 KNRZE diferentes

&#x20;   -  338172 KUNNR diferentes



&#x20; - Left Join de la tabla anterior (KNVV\_TVV1T\_KNB1) y KNA1

&#x20;   - 1315983 registros

&#x20;   -   24154 KNRZE diferentes

&#x20;   -  338172 KUNNR diferentes



============================================================================================================================

**04 - Data Post-Cleaning**

No fue necesario hacer otro Data Cleaning



============================================================================================================================

**05 - Data Transformation**

Se decide hacer el Data Transformation de la tabla TVV1T en el Data Pre-Cleaning ya que de ese modo se editaban menos datos



============================================================================================================================

**06 - Data Quality**

INCONSISTENCIA 1: Verificar cuando un mismo KUNNR tiene 2 BEZEI diferentes

&#x20; - 55226 registros calculados

&#x20; - 11836 KUNNR diferentes

&#x20; -   448 BEZEI diferentes



INCONSISTENCIA 2: Verificar cuando un KNRZE tiene más de un KUNNR con diferentes BEZEI

&#x20; - 2456 registros calculados

&#x20; -  901 registros de KNRZE con posibles varios KUNNR en BEZEI diferentes

&#x20; -  357 KNRZE diferentes

&#x20; - 2447 KUNNR diferentes



============================================================================================================================

