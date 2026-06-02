<<<<<<< HEAD
# Arquitectura Medallion sobre Datos SAP - Examen Práctico - Data Engineer

**Autor: Willie García Aquino**

Este repositorio contiene la resolución técnica para el modelado y estandarización de datos provenientes de extracciones transaccionales y catálogos de SAP. El diseño del pipeline obedece a los principios de la Arquitectura Medallion (Bronze, Silver, Gold), priorizando la integridad referencial, la inmutabilidad histórica y la escalabilidad del código.

---

## 1. Capa Bronze: Ingesta y Exploración (EDA)

### 1.0 Funciones de auditoría
Dado que no contamos con un diccionario de datos completo, el primer paso fue hacer una inspección visual de los datos crudos y contrastar contra la documentación entregada para inferir las reglas de negocio. Se generaron funciones genéricas (`perfilador_tabla` , `validar_formato_fecha` e `identificar_tipo_numerico`) para extraer cifras de control, evaluar la salud estructural de los 7 archivos Parquet y dictaminar la calidad de los campos críticos.

### 1.1. Exploración: MARA (Datos generales del material)
#### **Contexto y Cifras de Control:** Catálogo maestro de materiales. La muestra contiene 124 registros totales, con 120 valores únicos en el número de material.
#### **Decisiones de Diseño:** El campo llave requiere estructura de ceros a la izquierda, por lo que se forzará como texto. La marca de borrado lógico se mantendrá como texto para respetar la integridad del origen.
#### **Hallazgos:** 
- Llave primaria: **MATNR**
- Columnas de estados: **LVORM**
- Columnas float contienen entre 2-3 decimales
- Columna de fecha **ERSDA** cuenta con formato YYYYMMDD y todos los registros son fechas válidas.
- Se detectaron 4 registros duplicados exactos que se deberán descartar para evitar complicaciones en los JOINS.
- La columna de borrado lógico "LVORM" contiene 117 valores vacíos (que a nivel negocio se asumen como materiales activos). Los que cuentan con una marca de X deberán filtrarse.

### 1.2. Exploración: MAKT (Descripciones por idioma)
#### **Contexto y Cifras de Control:** Tabla de descripciones ligada al maestro de materiales. Contiene 191 registros totales frente a 115 materiales únicos.
#### **Decisiones de Diseño:** Se mantendrá el número de material como texto estandarizado. Al ser una tabla de categorización por idioma, es esperado y correcto el comportamiento de "uno a muchos". 
#### **Hallazgos:** 
- Llave primaria: **MATNR**.
- Columnas de categorización: **SPRAS**.
- Se detectaron 115 valores únicos vs 191 totales en el campo llave (**MATNR**), por lo que se infiere que existen múltiples registros (descripciones del material) basados en la categorización del idioma (**SPRAS**) para un mismo material.
- Para evitar duplicación de datos en joins futuros se garantizará un único registro por **MATNR**, se conservarán únicamente las descripciones en español ya que estas cubren el total de materiales únicos.

### 1.3. Exploración: MARM (Unidades alternas y factores)
#### **Contexto y Cifras de Control:** Tabla de factores de conversión logística. Contiene 253 registros con un 100% de completitud y 120 materiales únicos.
#### **Decisiones de Diseño:** Las columnas de factores de conversión representan operaciones matemáticas, por lo que se castearán a float para habilitar cálculos de volumen en capas posteriores. Se validará que los denominadores no contengan ceros.
#### **Hallazgos:** 
- Se detectaron 120 valores únicos en **MATNR** para un total de 253 registros, lo que confirma la relación de uno a muchos y valida que la llave primaria debe ser compuesta (**MATNR + MEINH**).
- La tabla presenta un 100% de completitud. No existen valores nulos, campos vacíos, ni registros duplicados exactos.
- El catálogo de unidades alternas está limpio y estandarizado, conteniendo únicamente 4 valores válidos correspondientes a la logística del negocio: **EA** (Pieza), **CS** (Caja), **PAL** (Tarima) y **KG** (Kilogramo), ningún valor anómalo o "sucio" detectado.
- Se revisaron los factores de conversión y se confirma que el denominador **UMREN** contiene exclusivamente el valor **1** en toda la muestra, esto mitiga por completo el riesgo de errores de división por cero en transformaciones posteriores.

### 1.4. Exploración: KNA1 (Datos generales del cliente)
#### **Contexto y Cifras de Control:** Catálogo maestro de clientes. Contiene 80 registros totales y 80 valores únicos en el número de cliente.
#### **Decisiones de Diseño:** El número de cliente y el código postal se mantendrán como texto para evitar la pérdida de ceros a la izquierda. La fecha de alta se convertirá a tipo datetime.
#### **Hallazgos:** 
- El campo **KUNNR** no presenta duplicados (80 valores únicos de 80 registros), confirmando que es la llave primaria de la tabla.
- Excelente nivel de completitud. No hay valores nulos en los datos demográficos ni fiscales del cliente.
- Se detectó que el campo **NAME1** solo cuenta con 51 valores únicos frente a los 80 clientes totales, esto infiere la existencia de sucursales o franquicias (múltiples **KUNNR** asociados a una misma Razón Social o corporativo pero con diferente código de país, ciudad o RFC).
- Analizando el campo **LOEVM**, existen 76 registros vacíos (clientes activos) y 4 registros con marca de borrado lógico que deberán filtrarse.
- El campo **ERDAT** es un campo de fecha con formato YYYYMMdd que deberá convertirse a su correspondiente dato datetime.

### 1.5. Exploración: KNVV (Datos de ventas por organización)
#### **Contexto y Cifras de Control:** Tabla de condiciones comerciales y multi-canalidad. Contiene 105 registros para los 80 clientes identificados en KNA1.
#### **Decisiones de Diseño:** Las llaves foráneas hacia catálogos de SAP (organizaciones, canales, zonas) se mantendrán como texto con longitud estandarizada. La moneda se respetará bajo el estándar ISO 4217 de 3 caracteres.
#### **Hallazgos:** 
- Se confirma que la llave primaria de esta tabla es compuesta: **KUNNR + VKORG (Cliente + Org. de Ventas). Esto significa que un mismo cliente puede operar bajo diferentes filiales internacionales, con condiciones de pago y monedas diferentes para cada combinación.
- La columna de moneda **WAERS** se mantendrá como texto de 3 caracteres cumpliendo el estándar ISO 4217, lista para futuros cruces con tablas de tipos de cambio.
- Las columnas de categorización **VKORG, VTWEG, KDGRP y ZTERM** se mantendrán como tipo texto para preservar los ceros a la izquierda, ya que operan como llaves foráneas hacia catálogos de configuración de SAP, no como valores métricos.
- Se omitirá la evaluación de la marca de borrado lógico **LOEVM** para esta tabla en específico, dado que el 100% de la muestra se encuentra activa (vacía).

### 1.6. Exploración: VBRK (Cabecera de factura)
#### **Contexto y Cifras de Control:** Registro transaccional de ingresos. Contiene 350 registros totales y 350 folios únicos.
#### **Decisiones de Diseño:** El folio comercial y la organización se protegen como texto. El monto neto se castea explícitamente a numérico para agregaciones financieras. La fecha de factura pasa a datetime para habilitar modelos de series de tiempo.
#### **Hallazgos:** 
- El campo **VBELN** (Número de factura) cuenta con 350 valores únicos sobre 350 registros totales, confirmando que es la llave primaria unica de esta tabla.
- La validación de la columna **FKDAT** fue exitosa en el 100% de la muestra. No se detectaron fechas inválidas ni corruptas.
- La validación de los campos de categorización confirma operaciones multi-región y multi-moneda. Se facturó bajo 3 organizaciones de ventas (1000, 2000, 3000) y en 3 divisas distintas (MXN, USD, BRL).
- La impresión de valores únicos en la clase de factura **FKART** reveló la existencia exclusiva de documentos tipo **F2** (Facturas de deudor) y **G2** (Notas de crédito). 
- Se comprobó que el indicador de anulación **FKSTO** contiene explícitamente los valores **vacío** y **X**. El perfilador indica que hay 335 facturas válidas y 15 anuladas. Las anuladas deberán ser filtradas en la capa gold para evitar la duplicación o inflación de los ingresos reportados.

### 1.7. Exploración: VBRP (Líneas de factura)
#### **Contexto y Cifras de Control:** Registros a nivel detalle de la transacción. Contiene 1078 registros, sin nulos y sin duplicados exactos.
#### **Decisiones de Diseño:** El monto cobrado y la cantidad facturada por línea se castean a numérico. Esta tabla fungirá como el "Hecho Central" (Fact Table) de la granularidad más fina.
#### **Hallazgos:** 
- El perfilador revela 1078 registros totales frente a 351 valores únicos en el campo **VBELN** (Número de factura). Esto confirma la relación "1 a muchos" con la tabla de cabecera **VBRK** (en promedio, cada factura contiene ~3 líneas de productos distintos).
- Se detectaron 120 valores únicos en el campo de material **MATNR**, lo que hace un match perfecto con los 120 materiales perfilados previamente en el catálogo **MARA**.
- La columna **VRKME** contiene 2 valores únicos EA y CS, confirmando que la facturación se realiza exclusivamente en piezas y cajas, omitiendo unidades de peso KG o tarimas PAL a este nivel transaccional.
- La columna **NETWR** (valores neto de moneda) requiere limpieza ya que cuenta con registros que dividen decimales usando coma (,) en lugar de punto (.).
- El total de facturas únicas **VBELN** es mayor por 1 en referencia a la tabla de cabecera de factura por lo que hay registros que no cuentan con su correspondiente cabecera y deberán descartarse para mantener la integridad de los datos.

---

## 2. Capa Silver: Estandarización y Calidad de Datos

El objetivo de la Capa Silver es establecer una "Fuente Única de Verdad" limpia, tipada y validada para toda la organización, manteniendo una relación estructural 1:1 con las tablas de origen. La lógica de transformación se aisló en un motor dinámico (`procesar_capa_silver`) alimentado por reglas de configuración específicas.

### 2.1 Criterios Globales de Limpieza
1. **Deduplicación:** Se implementó un escudo global al inicio del pipeline para neutralizar los duplicados descubiertos en la extracción y proteger el modelo.
2. **Protección de Nulos:** Los valores nulos en columnas de texto se normalizaron a cadenas vacías (`""`) antes del casteo, previniendo la mutación a cadenas literales de error ("nan").
3. **Estandarización de Texto (Padding):** Se aplicó el relleno de ceros a la izquierda en todas las claves primarias y foráneas para cumplir con la longitud estricta de SAP y garantizar la integridad en cruces posteriores.
4. **Estandarización de Texto (Mayus):** Se aplicó una estandarización de conversión a mayúsculas en campos de clave país y monedas.

### 2.2 Justificación de Decisiones Arquitectónicas
Durante el diseño, se evaluó filtrar los registros con marcas de borrado lógico en catálogos y las facturas anuladas, así como consolidar la tabla de idiomas a un único valor. Se determinó **no aplicar estos filtros destructivos en la Capa Silver** bajo las siguientes premisas:
* **Inmutabilidad del Historial:** Eliminar catálogos inactivos corrompe la integridad referencial al intentar auditar ventas históricas.
* **Flexibilidad:** Reducir los idiomas restringe la usabilidad del Data Lake para requerimientos internacionales de otras áreas.
* **Resolución:** La Capa Silver conserva las entidades íntegras. El tratamiento financiero (multiplicadores para notas de crédito, exclusión de anuladas y selección de idioma) se gestiona mediante reglas de negocio analíticas en la Capa Gold.

### 2.3 Esquema Silver (Diccionarios de Datos Formalizados)

Tras las transformaciones, los datasets resultantes conservan su independencia y cumplen con el siguiente esquema de validación:

#### 1. Tabla MARA (Datos generales del material)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **MATNR** | String | Número de material | Padding a 18 caracteres |
| **MTART** | String | Tipo de material | Estandarización base a String |
| **MATKL** | String | Categoría de material | Estandarización base a String |
| **MEINS** | String | Unidad base | Estandarización base a String |
| **BRGEW** | Float | Peso bruto | Casteo explícito a numérico |
| **NTGEW** | Float | Peso neto | Casteo explícito a numérico |
| **GEWEI** | String | Unidad de peso | Estandarización base a String |
| **ERSDA** | Datetime | Fecha de creación | Casteo estricto de formato YYYYMMDD |
| **LVORM** | String | Marca de borrado lógico | Estandarización base a String |

#### 2. Tabla MAKT (Descripciones por idioma)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **MATNR** | String | Número de material | Padding a 18 caracteres |
| **SPRAS** | String | Clave de idioma | Estandarización base a String |
| **MAKTX** | String | Descripción del material | Estandarización base a String |

#### 3. Tabla MARM (Unidades alternas y factores)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **MATNR** | String | Número de material | Padding a 18 caracteres |
| **MEINH** | String | Unidad alterna | Estandarización base a String |
| **UMREZ** | Float | Numerador de factor | Casteo explícito a numérico |
| **UMREN** | Float | Denominador de factor | Casteo explícito a numérico |

#### 4. Tabla KNA1 (Datos generales del cliente)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **KUNNR** | String | Número de cliente | Padding a 10 caracteres |
| **NAME1** | String | Nombre o Razón Social | Estandarización base a String |
| **LAND1** | String | Clave país | Estandarización base a String |
| **ORT01** | String | Ciudad | Estandarización base a String |
| **PSTLZ** | String | Código postal | Estandarización base a String |
| **STCD1** | String | RFC / ID Fiscal | Estandarización base a String |
| **ERDAT** | Datetime | Fecha de creación | Casteo estricto de formato YYYYMMDD |
| **LOEVM** | String | Marca de borrado lógico | Estandarización base a String |

#### 5. Tabla KNVV (Datos de ventas por organización)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **KUNNR** | String | Número de cliente | Padding a 10 caracteres |
| **VKORG** | String | Org. de ventas | Padding a 4 caracteres |
| **VTWEG** | String | Canal de distribución | Estandarización base a String |
| **WAERS** | String | Moneda del cliente | Estandarización base a String |
| **KDGRP** | String | Grupo de clientes | Padding a 2 caracteres |
| **ZTERM** | String | Términos de pago | Padding a 4 caracteres |
| **LOEVM** | String | Marca de borrado lógico | Estandarización base a String |

#### 6. Tabla VBRK (Cabecera de factura)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **VBELN** | String | Folio de factura | Padding a 7 caracteres |
| **FKDAT** | Datetime | Fecha de factura | Casteo estricto de formato YYYYMMDD |
| **KUNAG** | String | Número de cliente | Padding a 10 caracteres |
| **VKORG** | String | Org. de ventas | Padding a 4 caracteres |
| **WAERK** | String | Moneda del documento | Estandarización base a String |
| **NETWR** | Float | Monto total | Casteo explícito a numérico |
| **FKART** | String | Clase de factura | Estandarización base a String |
| **FKSTO** | String | Indicador de anulación | Estandarización base a String |

#### 7. Tabla VBRP (Líneas de factura)
| Campo | Tipo Silver | Descripción | Regla de Transformación |
| :--- | :--- | :--- | :--- |
| **VBELN** | String | Folio de factura | Padding a 7 caracteres |
| **POSNR** | String | Posición de línea | Padding a 6 caracteres |
| **MATNR** | String | Número de material | Padding a 18 caracteres |
| **FKIMG** | Float | Cantidad de línea | Casteo explícito a numérico |
| **VRKME** | String | Unidad de medida | Estandarización base a String |
| **NETWR** | Float | Monto de línea | Casteo explícito a numérico |
| **WAERK** | String | Moneda del documento | Estandarización base a String |
| **VKORG** | String | Org. de ventas | Padding a 4 caracteres |

---

## 3. Capa Gold: Construcción de tablas de dimensiones y hechos

### 3.1 Tabla fact_facturacion

La capa **Gold** representa el estado final de los datos, aplicando reglas de negocio complejas, estandarización monetaria y validación de integridad referencial.

### Tratamiento y Limpieza de Datos
Durante la consolidación de la tabla de hechos, se aplicaron los siguientes criterios técnicos:

* **Descarte de Registros Huérfanos:** Se descartaron 5 registros de línea de factura que no contaban con su correspondiente cabecera. Esta decisión se tomó para garantizar la integridad analítica, evitando la distorsión de KPIs financieros en el datamart final.
* **Gestión de Signos Financieros:** Las notas de crédito (clase `G2`) se normalizaron con signo negativo y las facturas anuladas (`FKSTO == 'X'`) se ajustaron a 0, asegurando la precisión contable.
* **Integridad de Referencia:** Tras la limpieza, se validó la ausencia total de nulos en campos clave, confirmando un universo consistente de 1,073 registros operativos incluyendo aquellas facturas anuladas para tener trazabilidad de la operación.


### Esquema de la tabla `FACT_FACTURACION`
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `ID_FACTURA` | String | Identificador único unificado (Llave de cabecera). |
| `ID_MAT` | String | ID del material estandarizado (FK a DIM_PRODUCTO). |
| `FECHA_FACTURA` | Date | Fecha de contabilización del documento. |
| `ID_CLIENTE` | String | ID del cliente (FK a DIM_CLIENTE). |
| `ORG_VENTAS` | String | Organización de ventas. |
| `ESTATUS_REGISTRO` | String | Auditoría: 'OK' o 'Anulada'. |
| `IMPORTE_NETO_LOCAL` | Float | Valor neto con signo contable (G2 negativo, anuladas 0). |
| `IMPORTE_USD` | Float | Valor normalizado a USD (API Frankfurter). |
| `CANTIDAD_ESTANDARIZADA` | Float | Cantidad total convertida a unidad base de inventario. |
| `UNIDAD_MEDIDA` | String | Unidad de medida de venta. |
| `MONEDA_ORIGEN` | String | Moneda usada en la transacción de la factura. |
| `CLASE_FACTURA` | String | Tipo de documento original (ej. F2, G2). |
| `DESC_CLASE_FACTURA` | String | Etiqueta de negocio: Venta o Nota de Crédito. |

### 3.2 Tabla dim_producto

### Tratamiento y Limpieza de Datos
Durante la consolidación de la tabla dimensión de productos, se descartaron los registros de descripción del material en idiomas distintos a español (ES), para mantener un único registro por material y evitar multiplicación de registros.

### Esquema de la tabla `DIM_PRODUCTO`
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `ID_MAT` | String | Identificador único del material (PK). |
| `DESCRIPCION` | String | Descripción breve del producto. |
| `TIPO` | String | Tipo del producto. |
| `GRUPO` | String | Grupo del producto. |
| `UNIDAD` | String | Unidad base del producto. |
| `PESO_BRUTO_KG` | String | Peso bruto del producto. |
| `PESO_NETO_KG` | String | Peso neto del producto. |
| `ESTADO_MATERIAL` | String | Estatus del producto (Activo/Inactivo). |

### 3.3 Tabla dim_cliente

### Tratamiento y Limpieza de Datos
Durante la consolidación de la tabla dimensión de datos, se conservaron los registros de clientes "Inactivos" para no afectar la trazabilidad de la operación en transacciones anteriores a su borrado lógico.

### Esquema de la tabla `DIM_CLIENTE`
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `ID_CLIENTE` | String | Identificador único del cliente (PK). |
| `RAZON_SOCIAL` | String | Razón social o nombre del cliente. |
| `ORG_VENTAS` | String | Identificador de organización de ventas. |
| `CLAVE_PAIS` | String | Clave del país de residencia comercial. |
| `CIUDAD` | String | Ciudad de residencia comercial. |
| `MONEDA` | String | Moneda usada por el cliente. |
| `CONDICION_PAGO` | String | Términos de pago del cliente. |
| `ESTADO_CLIENTE` | String | Estatus del cliente (Activo/Inactivo). |

---

## 4. Enriquecimiento con Fuente Externa: Conversión a USD

Para asegurar la comparabilidad de las ventas a nivel global, se integró una fuente de datos externa (API Frankfurter) que permite normalizar los importes de facturación a una moneda base común (USD).

### Flujo de Enriquecimiento (API Pipeline)
1.  **Ingesta (Capa Silver):** Se realiza una petición HTTP al endpoint histórico de la API para el rango de fechas detectado en el dataset de facturación.
2.  **Limpieza y Normalización (Silver):**
    * Conversión de tipos de datos (`datetime`, `float`).
    * **Imputación de series de tiempo:** Aplicación de *Forward Fill* (`ffill`) agrupado por moneda. Esta técnica asegura que, en días sin cotización bursátil (fines de semana/festivos), se utilice la última tasa conocida, evitando huecos de información en el modelo.
3.  **Integración (Capa Gold):** Se realiza un *Left Join* entre la tabla de hechos y la tabla de tasas normalizada, utilizando la fecha (`FKDAT`) y la moneda (`WAERK`) como llaves compuestas.
4.  **Cálculo Final:** El campo `IMPORTE_USD` se calcula mediante la división del monto local entre la tasa histórica correspondiente.

### Justificación Técnica
La integración de esta API resuelve el reto de negocio de consolidar estados financieros multimoneda. El uso de una estrategia de *Forward Fill* garantiza que el pipeline sea resiliente y que los cálculos financieros no se vean afectados por la falta de datos en fechas no hábiles, manteniendo la integridad referencial del 100%.

---
=======
# arquitectura_medallion_sap
Este repositorio contiene la resolución técnica para el modelado y estandarización de datos provenientes de extracciones transaccionales y catálogos de SAP. El diseño del pipeline obedece a los principios de la Arquitectura Medallion (Bronze, Silver, Gold).
>>>>>>> 19b25a846a3f422b126c9836357fc588e08f89be
