**Rediseño de estructuras de centros de beneficio para canal de medios de pago:** Se requiere extraer, analizar y simplificar la estructura contable al cual se imputan los ingresos de cada negocio de tarjetas. Para esto se debe realizar un análisis de los datos que actualmente están. El desafío se encuentra en adaptar el modelo de datos a la estructura que el negocio tiene y necesita donde la segmentación no va de la manera estándar que provee el ERP (a través de áreas de venta) si no que todos los negocios comparten estas unidades organizativas en base a los productos o servicios que dan.  El estudiante debe entregar el consolidado del status quo de la asociación entre los clientes y las estructuras de imputación de ventas para todos los negocios de medios de pago que tiene copec para poder limpiar los datos actuales y redefinirlos con las nuevas estructuras. El entregable debe ser escalable ya que se requiere realizar este cambio en primera instancia en un ambiente de calidad (QA) y luego en el ERP (PRD).



**Tablas involucradas:** KNA1, KNB1 y KNVV

&#x20; - KNA1: 328574 registros

&#x20; - KNB1: 209291 registros

&#x20; - KNVV: 695847 registros (1200,08,01 ; 1200,08,02 ; 1300,08,03 ; 1300,08,04 ; 1600,08,08)



**Procedimiento:**

============================================================================================================================

**01 - Data Profiling**





============================================================================================================================

**02 - Data Pre-Cleaning**





============================================================================================================================

**03 - Data Blending**

En primer lugar se unificaron las tablas KNVV y KNB1

&#x20;  - Left Join de las tablas KNVV y KNB1

&#x20;    - 695342 registros

&#x20;    - 208122 KUNNR diferentes

&#x20;    -     10 KVGR2 diferentes

&#x20;    -      2 KVGR3 diferentes



============================================================================================================================

**04 - Data Post-Cleaning**





============================================================================================================================

**05 - Data Transformation**





============================================================================================================================

**06 - Data Quality**



En segundo lugar, se detectaron las siguientes inconsistencias

* INCONSISTENCIA 1: registros que tengan valor en KVGR2 y KVGR3 a la vez

&#x20; - 508 registros



* INCONSISTENCIA 2: KNRZE que tienen un valor en KVGR2

&#x20; - 1 registro



* INCONSISTENCIA 3: KUNNR que tienen un valor en KVGR3

&#x20; - 0 registros



Solicitantes que se encuentran de manera correcta en el df

&#x20; - 361460 registros

&#x20; -  68253 KNRZE diferentes

&#x20; - 108508 KUNNR diferentes



Solicitantes identificados como TCT Premium

&#x20; - 7777 registros

&#x20; - 1225 KNRZE diferentes

&#x20; - 2411 KUNNR diferentes



A la tabla KNVV\_X\_KNB1 se le agregó al tabla KNA1 para añadirle aún más valor

&#x20; - 361464 registros

&#x20; -  68253 KNRZE diferentes

&#x20; - 108508 KUNNR diferentes



* INCONSISTENCIA 4: Identificar un mismo KUNNR con valores diferentes de KVGR2

&#x20; - 40 registros

&#x20; - 11 KNRZE diferentes

&#x20; - 13 KUNNR diferentes



============================================================================================================================

