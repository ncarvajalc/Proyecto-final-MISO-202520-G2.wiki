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