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
Yo como usuario del sistema quiero que se garantice la protección de la información mediante control de acceso por roles, autenticación multifactor y cifrado de datos sensibles, para asegurar la integridad, confidencialidad y disponibilidad de los datos.

#### HU-S01: Auditar operaciones sensibles  
| Campo                   | Detalle                                                                                                                                                                                                                                                                                       |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-S01                                                                                                                                                                                                                                                                                        |
| **Nombre**              | Auditar operaciones sensibles                                                                                                                                                                                                                                                                |
| **Descripción**         | Como auditor de TI, quiero consultar un log detallado de cambios en inventario, pedidos y rutas con filtros por usuario y fecha, para cumplir con la normativa vigente.                                                                                                                                 |
| **Criterios de aceptación** | - Permite filtrar registros por usuario, rol, tipo de operación (inventario, pedido, ruta), rango de fechas y estado previo/posterior.<br>- Cada entrada incluye: timestamp (UTC), ID de usuario, rol, dirección IP, operación realizada, valores antes y después.<br>- Búsqueda y paginación en ≤ 2 s para conjuntos de hasta 100 000 registros.<br>- Exportación de resultados a CSV y PDF manteniendo la estructura de campos.<br>- Logs cifrados en repositorio con retención mínima de 365 días y respaldo automático.<br>- Solo roles con permiso “Auditor” o “Dirección” pueden acceder al módulo de auditoría.<br>- Todas las consultas al log quedan registradas con usuario y timestamp para trazabilidad.<br>- Cumple con normativas de seguridad relevantes (ISO 27001, GDPR, regulaciones locales). |

## EP-M01: Potenciación de la Gestión Comercial en Campo  
**Descripción épica:**  
Yo como gerente de cuenta de MediSupply quiero contar con acceso a inventario en tiempo real, herramientas que integren alertas sanitarias y pronósticos epidemiológicos, y una mejor sistematización de la información de campo, para evitar promesas incumplidas, reprocesos en pedidos y mejorar mis recomendaciones de productos

---

### FEAT-09: Consulta y toma de pedidos  
**Descripción feature:**  
Yo como gerente de cuenta quiero crear pedidos en línea desde la aplicación móvil, consultando el inventario en tiempo real y obteniendo el tiempo de entrega estimado en menos de 2 segundos, para brindar un mejor servicio al cliente.

#### HU-M01: Consultar disponibilidad en tiempo real  
| Campo                   | Detalle                                                                                              |
|-------------------------|------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-M01                                                                                               |
| **Nombre**              | Consultar disponibilidad en tiempo real                                                              |
| **Descripción**         | Como vendedor, quiero consultar disponibilidad por bodega, para confirmar ventas con certeza.         |
| **Criterios de aceptación** | - Muestra stock disponible y fecha de vencimiento de cada lote por bodega.<br>- Tiempo de respuesta ≤ 2 s al consultar cualquier SKU (hasta 5 500 referencias).<br>- Datos sincronizados en tiempo real con el sistema central (< 1 s de latencia de actualización).<br>- Permite filtrar por bodega, SKU y rango mínimo de unidades.<br>- Soporta hasta 800 consultas simultáneas sin degradar rendimiento. |

#### HU-M02: Crear pedido en línea  
| Campo                   | Detalle                                                                                              |
|-------------------------|------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-M02                                                                                               |
| **Nombre**              | Crear pedido en línea                                                                                 |
| **Descripción**         | Como vendedor, quiero registrar un pedido durante la visita y obtener tiempo de entrega < 2 s, para agilizar cierre. |
| **Criterios de aceptación** | - Valida disponibilidad en todas las bodegas antes de aceptar el pedido.<br>- Calcula y muestra tiempo de entrega estimado en ≤ 2 s.<br>- Registra pedido con: cliente, artículos (SKU y cantidad), vendedor, fecha, bodega de origen.<br>- Confirma registro con número de pedido y notificación push al cliente.<br>- Sincroniza offline (cache local) y resuelve conflicto si cambia stock (< 5 s al reconectar).<br>- Soporta picos de hasta 100 pedidos/min sin fallos. |

---

### FEAT-10: Rutas y visitas  
**Descripción feature:**  
Yo como miembro de la fuerza de ventas quiero registrar detalladamente cada visita con geolocalización, contactos, hallazgos clínicos o técnicos, y evidencia visual, para asegurar la trazabilidad y calidad de la información recolectada en campo.

#### HU-M03: Consultar ruta del día  
| Campo                   | Detalle                                                                                              |
|-------------------------|------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-M03                                                                                               |
| **Nombre**              | Consultar ruta del día                                                                               |
| **Descripción**         | Como vendedor, quiero ver mi ruta optimizada para el día con tiempos de desplazamiento.             |
| **Criterios de aceptación** | - Genera ruta para hasta 20 visitas diarias, considerando prioridad clínica y distancia.<br>- Tiempo de cálculo y visualización ≤ 3 s.<br>- Muestra mapa con puntos de visita, orden óptimo y tiempo estimado entre paradas.<br>- Actualiza dinámicamente si hay incidencias (tráfico, cambios de última hora).<br>- Permite marcar visitas completadas y recalcular ruta restante en ≤ 2 s. |

#### HU-M04: Registrar visita  
| Campo                   | Detalle                                                                                              |
|-------------------------|------------------------------------------------------------------------------------------------------|
| **Identificador**       | HU-M04                                                                                               |
| **Nombre**              | Registrar visita                                                                                      |
| **Descripción**         | Como vendedor, quiero registrar geolocalización, contacto y hallazgos, para alimentar el CRM.        |
| **Criterios de aceptación** | - Captura GPS automático al inicio y fin de la visita.<br>- Registro obligatorio de: cliente, contacto, hora de inicio/fin, hallazgos y recomendaciones.<br>- Permite adjuntar hasta 5 fotos o videos como evidencia.<br>- Sincronización automática en ≤ 5 s cuando hay conectividad; modo offline con reintento.<br>- Genera resumen automático en CRM con fecha, usuario y datos clínicos/técnicos recogidos.<br>- Permite agregar etiquetas de alerta sanitaria (p.ej. pronóstico epidemiológico) para recomendaciones de producto. |

### FEAT-11: CRM móvil  
**Descripción feature:**  
Yo como gerente comercial regional quiero gestionar las relaciones con las instituciones de salud desde dispositivos móviles para maximizar la efectividad comercial del equipo de representantes y reducir los pedidos reprogramados por falta de información actualizada.
#### HU-M05: Consultar historial del cliente  
| Campo                       | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**           | HU-M05                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Nombre**                  | Consultar historial del cliente                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Descripción**             | Como vendedor, quiero ver las compras de los clientes para personalizar la asesoría dada al cliente.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Criterios de aceptación** | - Filtros: **fechas (12/24 meses)**, **SKU** y **estado** (entregado/devuelto/backorder).<br>- KPIs por cliente: **frecuencia**, **ticket promedio**, **última compra** y **productos frecuentes**.<br>- Respuesta de consulta **≤ 2 s**.<br>- Acceso por rol: **vendedor asignado** y **gerente**; todas las consultas quedan **auditadas**.<br>- **Modo offline**: cache de **90 días** y **sincronización** automática al reconectar.<br>- Acción rápida: **Reordenar** / **Agregar a pedido** desde el historial. |


---

### FEAT-12: Evidencia y recomendación  
**Descripción feature:**  
Como representante de ventas, registro evidencia visual (fotos o videos) del uso y condiciones de los productos durante mis visitas a clientes, y recibo recomendaciones automáticas basadas en el análisis de esa evidencia para ofrecer soluciones más precisas y retroalimentar a las áreas técnica y logística.
#### HU-M06: Capturar video y obtener recomendación  
| Campo                       | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**           | HU-M06                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Nombre**                  | Capturar video y obtener recomendación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Descripción**             | Como vendedor, quiero recibir recomendaciones de producto basadas en IA, para retroalimentar compras y soporte.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Criterios de aceptación** | - Captura **fotos** y **video (≤ 60 s)** con **cliente, GPS y timestamp**.<br>- **Offline**: encola y **sube automáticamente** al recuperar conexión.<br>- Entrega **recomendación** (SKU sugeridos y acciones) en **≤ 15 s**.<br>- Incluye **justificación** breve y **confianza** del modelo.<br>- Permite **aceptar/descartar** y **agregar al pedido** en un toque.<br>- Si detecta incidentes (cadena de frío/almacenamiento/uso), **crea ticket** para Soporte/Logística con enlace a la evidencia.<br>- **Privacidad**: consentimiento del cliente institucional y **cifrado** en tránsito y reposo. |







## EP-W06: Autogestión y Transparencia para Clientes Institucionales
**Descripción épica:**  
Yo como cliente de MediSupply quiero registrarme y gestionar mis pedidos directamente desde la plataforma para tener autonomía en mis procesos de compra.

---

### FEAT-01: Portal de pedidos y seguimiento 
**Descripción feature:**  
Como cliente institucional o gerente de cuenta, accedo a un portal centralizado donde puedo registrar pedidos, consultar el estado de cada orden en tiempo real, visualizar entregas programadas y acceder al historial de compras, lo que me permite gestionar mis solicitudes de manera autónoma, reducir tiempos de espera y mejorar la trazabilidad y satisfacción en el proceso de abastecimiento

#### HU-M07: Autogestión de pedidos 
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-M07                                                                                                                                                                                                                               |
| **Nombre**                | Autogestión de pedidos                                                                                                                                                                                                   |
| **Descripción**           | Como cliente institucional, quiero crear pedidos para gestionar mis compras 24/7.                                                                          |
| **Criterios de aceptación** |  •  El cliente institucional puede acceder al portal web o app móvil en cualquier momento (24/7) para crear nuevos pedidos.
 •  El sistema permite seleccionar productos, cantidades y fechas de entrega deseadas desde un catálogo actualizado.
 •  La creación del pedido es confirmada de inmediato y el cliente recibe un número de orden y resumen de la solicitud.
 •  El sistema valida la disponibilidad de productos en tiempo real y notifica si algún producto no está disponible o requiere ajuste.
 •  El cliente puede consultar el historial de pedidos y repetir compras frecuentes de forma ágil.
 •  La interfaz es intuitiva, multilenguaje (español/inglés) y cumple con estándares de seguridad y confidencialidad.
 •  El proceso de creación de pedido responde en menos de 2 segundos y está disponible sin interrupciones (alta disponibilidad). |

#### HU-M08: Rastrear estado del pedido  
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-M08                                                                                                                                                                                                                               |
| **Nombre**                | Rastrear estado del pedido                                                                                                                                                                                                  |
| **Descripción**           | Como cliente, quiero rastrear mi pedido en tiempo real, para planificar recursos.                                                              |
| **Criterios de aceptación** | 
 •  El cliente puede consultar el estado actual de su pedido (recibido, en preparación, en tránsito, entregado o devuelto) desde el portal o la app en cualquier momento.
 •  El sistema muestra la ubicación en tiempo real del vehículo asignado para la entrega en un mapa, con actualización automática al menos cada 500 milisegundos.
 • El cliente visualiza el tiempo estimado de llegada del pedido y recibe notificaciones ante cambios relevantes en el estado o ruta.
 • La consulta del estado y ubicación del pedido responde en menos de 2 segundos.
 • El historial de pedidos y entregas previas está disponible para consulta y comparación.
 • El sistema es accesible desde dispositivos móviles y web, con interfaz intuitiva y segura. |

---



### FEAT-01: Catálogo y documentación 
**Descripción feature:**  
Como cliente quiero acceder a un catálogo digital centralizado que incluya información técnica, precios y documentación regulatoria actualizada de cada producto, con el fin de tomar decisiones informadas y garantizar el cumplimiento normativo en todos los países donde opera MediSupply.

#### HU-W01: Visualizar inventario vs. demanda  
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-M09                                                                                                                                                                                                                              |
| **Nombre**                | Consultar catálogo y fichas                                                                                                                                                                                                   |
| **Descripción**           | Como cliente, quiero ver fichas técnicas, precios y certificaciones, para decidir compras.                                                                          |
| **Criterios de aceptación** | • El cliente puede consultar la ficha técnica de cada producto desde el portal web o la app móvil antes de realizar una compra.
 • La ficha técnica muestra información detallada: descripción, especificaciones, condiciones de almacenamiento y fabricante.
 • El sistema presenta el precio actualizado de cada producto, incluyendo impuestos y condiciones especiales si aplican.
 • El cliente puede visualizar las certificaciones sanitarias y regulatorias vigentes asociadas a cada producto.
 • Toda la información se muestra de forma clara, organizada y accesible en menos de 2 segundos tras la consulta.
 • La interfaz permite comparar productos por ficha técnica, precio y certificaciones para facilitar la toma de decisiones.
 • El acceso a la información cumple con estándares de seguridad y confidencialidad. |


### FEAT-01: Histórico
**Descripción feature:**  
Yo como cliente quiero acceder al historial completo de transacciones y documentación de mi institución para optimizar las decisiones de reabastecimiento y mantener trazabilidad completa de los pedidos mensuales procesados.

#### HU-M10: Ver historial de compras 
| Campo                     | Detalle                                                                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**         | HU-M10                                                                                                                                                                                                                            |
| **Nombre**                | Ver historial de compras                                                                                                                                                                                                  |
| **Descripción**           | Como cliente, quiero revisar mis anteriores pedidos para obtener información inmediata de interés.                                                                          |
| **Criterios de aceptación** | • El cliente puede acceder a un historial completo de pedidos previos desde el portal web o la app móvil.
 • El historial muestra detalles de cada pedido: fecha, productos solicitados, cantidades, estado, entregas, devoluciones y observaciones asociadas.
 • El cliente puede filtrar y buscar pedidos por rango de fechas, estado o producto.
 • La consulta del historial responde en menos de 2 segundos y permite visualizar información de manera clara y organizada.
 • El sistema permite descargar o exportar el historial de pedidos en formato estándar (ej. PDF, Excel).
 • La información está protegida bajo estándares de seguridad y solo es accesible para usuarios autorizados. |


---