## EP-W01: Gestión Estratégica de Compras y Proveedores  
**Descripción épica:**  
Como director de compras de MediSupply, quiero gestionar de forma eficiente la relación con nuestros proveedores y el proceso de adquisición de insumos médicos, con el fin de asegurar la trazabilidad, el cumplimiento normativo y una cadena de abastecimiento eficiente, todo ello facilitado por una toma de decisiones basada en información consolidada y en tiempo real.

---

### FEAT-01: Optimización de adquisiciones  
**Descripción feature:**  
Como director de compras, quiero calcular y sugerir automáticamente la cantidad óptima de productos a adquirir, con el objetivo de minimizar sobreabastecimientos, desabastecimientos y pérdidas por vencimiento, facilitando así la toma de decisiones ágiles y fundamentadas en tiempo real.

#### HU-W01: Visualizar inventario vs. demanda  
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-W01                                                                                                                                                                                                                                |
| **Nombre**                | Visualizar inventario vs. demanda                                                                                                                                                                                                     |
| **Descripción**           | Como directora de compras, quiero visualizar en tiempo real existencias y demanda proyectada, para priorizar pedidos y evitar desabastecimiento o sobrestock.                                                                          |
| **Criterios de aceptación** | • Debe mostrar niveles de inventario para las 5 500 referencias activas de producto con actualización automática cada 30 s.<br>• Proyección de demanda basada en el promedio de 15 000 pedidos mensuales de los últimos 6 meses.<br>• Destacar en rojo los SKUs cuya existencia esté por debajo del 20 % de la demanda proyectada.<br>• Permitir filtrado por país y centro de distribución (25 centros).<br>• Tiempo de respuesta de la consulta ≤ 2 s. |

#### HU-W02: Sugerir cantidades óptimas de compra  
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-W02                                                                                                                                                                                                                                |
| **Nombre**                | Sugerir cantidades óptimas de compra                                                                                                                                                                                                  |
| **Descripción**           | Como gerente de compras, quiero recibir una recomendación de cantidad óptima considerando inventario, proyección y restricciones, para negociar mejor y reducir costos.                                                              |
| **Criterios de aceptación** | • Cálculo automático basado en: inventario actual, demanda proyectada (15 000 pedidos/mes), lead time y fechas de vencimiento.<br>• Incluir alertas para productos con vencimiento a menos de 60 días.<br>• Generar sugerencias para hasta 5 500 SKUs en un solo proceso.<br>• Resultados disponibles en < 5 s con un nivel de precisión > 95 %.<br>• Incluir estimación de ahorro de costos y reducción de pérdidas por vencimiento. |

---

### FEAT-02: Administración de proveedores  
**Descripción feature:**  
Como director de compras quiero gestionar integralmente la información y documentación de los proveedores certificados para mantener una base de datos actualizada que garantice el cumplimiento regulatorio y optimice las operaciones de compra con nuestros proveedores.

#### HU-W03: Administrar ficha de proveedor  
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-W03                                                                                                                                                                                                                                |
| **Nombre**                | Administrar ficha de proveedor                                                                                                                                                                                                        |
| **Descripción**           | Como analista de compras, quiero actualizar fichas de proveedores para mantener un portafolio confiable y vigente.                                                                                                                     |
| **Criterios de aceptación** | • Campos obligatorios: razón social, identificación tributaria, país, certificaciones (FDA, EMA, INVIMA, DIGEMID, COFEPRIS).<br>• Soporte para al menos 400 proveedores certificados.<br>• Adjuntar y versionar documentos de certificación con validación de fechas de expiración.<br>• Guardado de cambios en < 1 s y registro de auditoría de modificaciones.<br>• Validar que no haya duplicados según identificación tributaria. |

---

### FEAT-03: Carga masiva de productos  
**Descripción feature:**  
Como jefe de compras quiero gestionar la importación masiva de productos al catálogo mediante diferentes formatos y fuentes de datos para mantener actualizadas las referencias de productos de manera eficiente y minimizar errores de carga manual.

#### HU-W04: Cargar productos masivamente  
| Campo                   | Detalle                                                                                                                                                                                                                               |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W04                                                                                                                                                                                                                                |
| **Nombre**              | Cargar productos masivamente                                                                                                                                                                                                          |
| **Descripción**         | Como analista de compras, quiero cargar múltiples productos mediante archivo simultáneamente para actualizar eficientemente el catálogo sin procesamiento manual individual.                                                              |
| **Criterios de aceptación** | • Aceptar archivos CSV o XLSX con hasta 5 500 filas (un SKU por fila).<br>• Validar campos obligatorios: SKU, descripción, categoría, certificaciones.<br>• Generar reporte de errores por fila y permitir descarga del informe.<br>• Completar el procesamiento de 5 500 registros en ≤ 2 min.<br>• Mostrar resumen con número de importaciones exitosas y fallidas. |

## EP-W02: Gestión de Inventario y Logística Centralizada  
**Descripción épica:**  
Como director de logística y cadena de frío de MediSupply, quiero administrar de forma centralizada y eficiente nuestro inventario en todos los centros de distribución, con el objetivo de maximizar la disponibilidad de los productos, reducir pérdidas, y mejorar la eficiencia operativa a través de la automatización y una visibilidad integral de toda la cadena logística.

---

### FEAT-04: Visibilidad y control en tiempo real  
**Descripción feature:**  
Como director de logística quiero monitorear y controlar en tiempo real la ubicación, estado y condiciones de todos los productos en los centros de distribución para optimizar las operaciones de almacenamiento y garantizar la integridad de las unidades distribuidas anualmente.

#### HU-W05: Localizar producto en bodega  
| Campo                   | Detalle                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W05                                                                                                                                                          |
| **Nombre**              | Localizar producto en bodega                                                                                                                                   |
| **Descripción**         | Como operario de bodega, quiero ver el detalle de un producto en particular para agilizar el picking.                                                         |
| **Criterios de aceptación** | - Muestra la ubicación exacta (pasillo, estante y posición) del SKU seleccionado.<br>- Presenta stock disponible y fecha de vencimiento de lotes.<br>- Tiempo de respuesta ≤ 1 s para consulta de cualquier SKU (hasta 5 500 referencias).<br>- Datos de inventario sincronizados en tiempo real con el sistema central.<br>- Soporta al menos 3,2 M de unidades distribuidas anualmente sin degradación del rendimiento. |

---

### FEAT-05: Optimización y monitoreo de entregas  
**Descripción feature:**  
Como director de logística quiero optimizar y monitorear integralmente las operaciones de entrega de la flota para cumplir con las entregas mensuales y reducir las pérdidas anuales por deterioro en cadena de frío o vencimientos.

#### HU-W08: Generar rutas óptimas  
| Campo                   | Detalle                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W08                                                                                                                                                          |
| **Nombre**              | Generar rutas óptimas                                                                                                                                            |
| **Descripción**         | Como planificador logístico, quiero generar rutas óptimas para los camiones para minimizar el tiempo y costo.                                                  |
| **Criterios de aceptación** | - Calcula rutas para hasta 20 camiones en una única ejecución.<br>- Tiempo de cálculo ≤ 5 s bajo carga normal.<br>- Considera prioridades clínicas, tipo de producto y restricciones de cadena de frío (2–8 °C, -20 °C, -80 °C).<br>- Garantiza promesa de entrega < 24 h en zonas críticas y ≤ 48 h en zonas intermedias.<br>- Minimiza distancia total y horas de conducción acumuladas. |

#### HU-W09: Monitorear flota en mapa  
| Campo                   | Detalle                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W09                                                                                                                                                          |
| **Nombre**              | Monitorear flota en mapa                                                                                                                                       |
| **Descripción**         | Como jefe de logística, quiero ver la ubicación de cada camión para reaccionar ante imprevistos.                                                                |
| **Criterios de aceptación** | - Actualiza la posición de todos los vehículos cada 500 ms.<br>- Tiempo de carga inicial del mapa y datos ≤ 2 s.<br>- Escalable hasta 90 vehículos simultáneamente.<br>- Permite filtrar por tipo de unidad (cadena de frío vs. estándar).<br>- Muestra estado de temperatura y nivel de carga de cada vehículo. |

#### HU-W10: Alertas de cadena de frío  
| Campo                   | Detalle                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W10                                                                                                                                                          |
| **Nombre**              | Alertas de cadena de frío                                                                                                                                     |
| **Descripción**         | Como jefe de cadena de frío, quiero recibir alertas si un sensor supera los rangos permitidos de temperatura para evitar pérdidas.                             |
| **Criterios de aceptación** | - Monitorea en tiempo real los rangos de temperatura: 2–8 °C, -20 °C y -80 °C.<br>- Emite alerta automática en ≤ 2 s tras detectarse temperatura fuera de rango.<br>- Envía notificaciones a jefe de logística y responsable de cadena de frío.<br>- Registra evento con timestamp y ubicación GPS del vehículo.<br>- Soporta al menos 35 unidades con cadena de frío simultáneamente. |

## EP-W03: Gestión de Fuerza de Ventas  
**Descripción épica:**  
Como gerente comercial regional de MediSupply, quiero optimizar y digitalizar la gestión de nuestro equipo comercial, con el fin de aumentar la eficiencia, trazabilidad y capacidad de respuesta de la fuerza de ventas, y así mejorar la experiencia tanto de nuestro equipo como de nuestros clientes institucionales.

---

### FEAT-06: Registro de vendedores & planes  
**Descripción feature:**  
Como gerente comercial regional quiero administrar integralmente el equipo de representantes comerciales y sus planes de venta para garantizar el cumplimiento del objetivo de crecimiento anual y optimizar la productividad de los pedidos por gerente.

#### HU-W06: Registrar vendedores y planes  
| Campo                   | Detalle                                                                                                                                                                                |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W06                                                                                                                                                                                 |
| **Nombre**              | Registrar vendedores y planes                                                                                                                                                          |
| **Descripción**         | Como administrador comercial, quiero registrar vendedores y asignarles metas trimestrales, para medir su desempeño.                                                                    |
| **Criterios de aceptación** | - Permite crear o editar ficha de vendedor con: nombre completo, ID de empleado, región y datos de contacto.<br>- Asociar al menos una meta trimestral: # pedidos (meta mínima 300/trim), ingreso ($195 000/trim) o cuentas nuevas (+5 cuentas).<br>- Valida que no exista duplicado de ID de empleado.<br>- Al guardar, refleja la asignación de metas en el panel de “Planes de venta” en ≤ 2 s.<br>- Soporta hasta 150 vendedores sin degradar rendimiento.<br>- Registra en bitácora la fecha de creación/edición y el usuario responsable. |

---

### FEAT-07: Informes de desempeño  
**Descripción feature:**  
Como gerente regional, quiero obtener reportes detallados de desempeño de mi equipo de ventas para identificar oportunidades de mejora y diseñar sesiones de coaching focalizadas.

#### HU-W07: Consultar informes de vendedores  
| Campo                   | Detalle                                                                                                                                                                                |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-W07                                                                                                                                                                                 |
| **Nombre**              | Consultar informes de vendedores                                                                                                                                                       |
| **Descripción**         | Como gerente regional, quiero consultar KPIs por vendedor, producto y zona, para tomar decisiones de coaching.                                                                         |
| **Criterios de aceptación** | - Ofrece filtros por rango de fechas, vendedor, región, categoría de producto y tipo de cliente.<br>- Muestra para cada vendedor: pedidos gestionados (meta 100/mes), ingreso generado (meta $65 000/mes), tasa de cumplimento de metas (%) y nuevas cuentas abiertas.<br>- Actualiza los datos en ≤ 3 s y soporta hasta 150 vendedores simultáneos.<br>- Permite exportar reporte a CSV y PDF con estructura: vendedor, KPI, valor actual vs. meta, variación (%).<br>- Destaca en color aquellos vendedores con cumplimiento < 80 % o > 120 %.<br>- Incluye enlace directo para agendar sesión de coaching desde cada fila de reporte. |

## EP-W04: Seguridad y Auditoría  
**Descripción épica:**  
Como director de tecnología y operaciones de MediSupply, quiero garantizar la protección de la información, el control de acceso y la trazabilidad de las operaciones en la plataforma, con el objetivo de asegurar la integridad, confidencialidad y disponibilidad de la información, además de cumplir con las normativas y poder responder de manera efectiva ante cualquier incidente de seguridad.

---

### FEAT-08: Control de acceso y trazabilidad  
**Descripción feature:**  
Busca garantizar la protección de la información, el control de acceso y la trazabilidad de las operaciones, asegurando la integridad, confidencialidad y disponibilidad de los datos. Este se implementa mediante un control de acceso estricto por roles (compras, logística, ventas, supervisión, dirección), autenticación multifactor y cifrado de datos sensibles (productos restringidos, información institucional, trazabilidad de medicamentos).

#### HU-S01: Auditar operaciones sensibles  
| Campo                   | Detalle                                                                                                                                                                                                                                                                                       |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-S01                                                                                                                                                                                                                                                                                        |
| **Nombre**              | Auditar operaciones sensibles                                                                                                                                                                                                                                                                |
| **Descripción**         | Como auditor de TI, quiero consultar un log detallado de cambios en inventario, pedidos y rutas con filtros por usuario y fecha, para cumplir con la normativa vigente.                                                                                                                                 |
| **Criterios de aceptación** | - Permite filtrar registros por usuario, rol, tipo de operación (inventario, pedido, ruta), rango de fechas y estado previo/posterior.<br>- Cada entrada incluye: timestamp (UTC), ID de usuario, rol, dirección IP, operación realizada, valores antes y después.<br>- Búsqueda y paginación en ≤ 2 s para conjuntos de hasta 100 000 registros.<br>- Exportación de resultados a CSV y PDF manteniendo la estructura de campos.<br>- Logs cifrados en repositorio con retención mínima de 365 días y respaldo automático.<br>- Solo roles con permiso “Auditor” o “Dirección” pueden acceder al módulo de auditoría.<br>- Todas las consultas al log quedan registradas con usuario y timestamp para trazabilidad.<br>- Cumple con normativas de seguridad relevantes (ISO 27001, GDPR, regulaciones locales). |