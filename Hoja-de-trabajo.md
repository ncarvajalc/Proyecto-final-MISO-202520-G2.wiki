# Hoja de Trabajo

## Objetivos

- Incrementar en al menos un 10% anual los ingresos totales durante los próximos 4 años, mediante la optimización de compras, reducción de pérdidas y aumento de la eficiencia operativa en la cadena de suministros médicos.

- Reducir en un 60% las pérdidas por vencimiento de productos y en un 30% los pedidos rechazados en un plazo máximo de 24 meses, gracias a la visibilidad en tiempo real de inventarios, control de cadena de frío y optimización de rutas.

- Aumentar en un 5% anual la base de clientes institucionales activos y en un 12% anual el número de pedidos procesados, en los próximos 4 años, mediante el fortalecimiento del canal digital y la implementación de la aplicación móvil para autogestión de pedidos.

- Garantizar tiempos de entrega ≤ 24 horas para instituciones críticas y ≤ 48 horas para zonas intermedias, manteniendo un nivel de satisfacción del cliente institucional ≥ 90%, a partir del primer año de operación del nuevo sistema.

# Atributos de Calidad del Sistema (ASRs)

## Introducción

Este documento describe los Atributos de Calidad del Sistema (Architecture Significant Requirements - ASRs) definidos para el proyecto de gestión de pedidos e inventario. Estos requisitos especifican las características no funcionales críticas que el sistema debe cumplir.

---

## ASR-001: Disponibilidad 99.95% en Pedidos e Inventario

### Información General
- **ID:** ASR-001
- **Prioridad:** Medium
- **Etiquetas:** Disponibilidad
- **Estado:** Tareas por hacer

### Descripción

**Como** administrador del sistema, **cuando** el sistema se encuentra en operación normal, **cuando** ocurre una falla total en una instancia, **quiero** que el módulo de gestión de pedidos e inventario redirija automáticamente el tráfico a una instancia funcional sin pérdida de servicio. Esto debe suceder por ≥ 99.95% del tiempo al mes (downtime máximo de 21m 55s).

### Escenario de Atributo de Calidad

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Administrador del sistema |
| **Estímulo** | Falla total en una instancia |
| **Artefacto** | Módulo de gestión de pedidos e inventario |
| **Ambiente** | Operación normal del sistema |
| **Respuesta** | El sistema redirige automáticamente el tráfico a una instancia funcional sin pérdida de servicio |
| **Medida de Respuesta** | Disponibilidad ≥ 99.95% mensual (downtime máximo de 21m 55s) |

### Historias de Usuario Relacionadas
- **HUP-016:** Creación de pedido móvil
- **HUP-021:** Creación de pedido por cliente
- **HUP-022:** Consulta de estado de pedidos

---

## ASR-005: Confidencialidad de Datos Sensibles

### Información General
- **ID:** ASR-005
- **Prioridad:** Medium
- **Etiquetas:** Confidencialidad
- **Estado:** Tareas por hacer

### Descripción

**Como** administrador del sistema, **cuando** el sistema se encuentra en operación normal, **cuando** un usuario no autorizado intenta visualizar datos de proveedores y productos, **quiero** que el módulo de gestión de proveedores prevengan el acceso mediante encriptación de datos sensibles. Esto debe cumplirse en el 100% de las veces.

### Escenario de Atributo de Calidad

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Administrador del sistema |
| **Estímulo** | Usuario no autorizado intenta visualizar datos de proveedores y productos |
| **Artefacto** | Módulos de gestión de proveedores |
| **Ambiente** | Operación normal del sistema |
| **Respuesta** | El acceso se previene mediante encriptación de datos sensibles |
| **Medida de Respuesta** | Confidencialidad garantizada en el 100% de los intentos |

### Historias de Usuario Relacionadas
- **HUP-019:** Registro de cliente institucional
- **HUP-020:** Validación automática de identidad

---

## ASR-012: Alerta ante Operaciones Sospechosas

### Información General
- **ID:** ASR-012
- **Prioridad:** Medium
- **Etiquetas:** Seguridad
- **Estado:** Tareas por hacer

### Descripción

**Como** administrador del sistema, **cuando** el sistema se encuentra en operación normal, **cuando** un usuario no autorizado hace una consulta sobre el estado de un pedido, **quiero** que el módulo de monitoreo y auditoría detecte automáticamente la operación y genere una alerta dirigida al administrador del sistema. Esto debe suceder en menos de 2 segundos.

### Escenario de Atributo de Calidad

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Administrador del sistema |
| **Estímulo** | Usuario no autorizado hace una consulta sobre el estado de un pedido |
| **Artefacto** | Módulo de monitoreo y auditoría |
| **Ambiente** | Operación normal del sistema |
| **Respuesta** | El sistema detecta automáticamente la operación y genera una alerta al administrador del sistema |
| **Medida de Respuesta** | Alerta generada en menos de 2 segundos |

### Historias de Usuario Relacionadas
- **HUP-022:** Consulta de estado de pedidos

---

## ASR-019: Disponibilidad en Picos de Pedidos

### Información General
- **ID:** ASR-019
- **Prioridad:** Medium
- **Etiquetas:** Seguridad
- **Estado:** Tareas por hacer

### Descripción

**Como** cliente institucional, **cuando** el sistema se encuentra en picos de demanda (400 pedidos/minuto), **cuando** envío pedidos simultáneos, **quiero** que el módulo de procesamiento de pedidos e inventario procese las solicitudes. Esto debe suceder por ≥ 99.95% del tiempo al mes (downtime máximo de 21m 55s).

### Escenario de Atributo de Calidad

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Cliente institucional |
| **Estímulo** | Envío simultáneo de pedidos (400 por minuto) |
| **Artefacto** | Módulo de procesamiento de pedidos e inventario |
| **Ambiente** | Picos de demanda (400 pedidos/minuto) |
| **Respuesta** | El sistema procesa las solicitudes sin rechazar ni interrumpir pedidos |
| **Medida de Respuesta** | Disponibilidad ≥ 99.95% mensual (downtime máximo de 21m 55s) |

### Historias de Usuario Relacionadas
- **HUP-016:** Creación de pedido móvil
- **HUP-021:** Creación de pedido por cliente
- **HUP-022:** Consulta de estado de pedidos

---

## Análisis de Atributos de Calidad

### Categorización por Tipo

| Categoría | ASRs | Descripción |
|-----------|------|-------------|
| **Disponibilidad** | ASR-001, ASR-019 | Garantizan la operación continua del sistema bajo diferentes condiciones |
| **Seguridad** | ASR-005, ASR-012 | Protegen la confidencialidad de datos y detectan actividades sospechosas |

### Métricas Clave

| Métrica | Valor | ASRs Aplicables |
|---------|-------|----------------|
| **Disponibilidad** | ≥ 99.95% mensual | ASR-001, ASR-019 |
| **Confidencialidad** | 100% de efectividad | ASR-005 |
| **Tiempo de Alerta** | < 2 segundos | ASR-012 |
| **Carga de Picos** | 400 pedidos/minuto | ASR-019 |

### Módulos del Sistema Afectados

- **Módulo de gestión de pedidos e inventario** (ASR-001)
- **Módulos de gestión de proveedores** (ASR-005)
- **Módulo de monitoreo y auditoría** (ASR-012)
- **Módulo de procesamiento de pedidos e inventario** (ASR-019)

### Consideraciones Arquitectónicas

#### Integración de Atributos de Calidad
Los ASRs definidos requieren una arquitectura que balancee:

- **Performance vs. Seguridad:** El sistema debe mantener encriptación y monitoreo incluso durante picos de 400 pedidos/minuto
- **Disponibilidad Multi-escenario:** Tolerancia a fallos (ASR-001) y escalabilidad (ASR-019)
- **Seguridad en Capas:** Prevención (ASR-005) y detección (ASR-012)

#### Patrones Arquitectónicos Sugeridos
- **Load Balancing y Failover** para ASR-001 y ASR-019
- **Encryption at Rest y in Transit** para ASR-005
- **Event-Driven Architecture** para ASR-012
- **Auto-scaling** para ASR-019

---

## Trazabilidad

### Historias de Usuario Más Críticas

| Historia de Usuario | ASRs Relacionados | Impacto |
|-------------------|------------------|---------|
| **HUP-022: Consulta de estado de pedidos** | ASR-001, ASR-012, ASR-019 | Alto - Afecta 3 de 4 ASRs |
| **HUP-016: Creación de pedido móvil** | ASR-001, ASR-019 | Medio - Afecta disponibilidad |
| **HUP-021: Creación de pedido por cliente** | ASR-001, ASR-019 | Medio - Afecta disponibilidad |

---

*Documento generado para el Proyecto final MISO - 202520 - Grupo 2*

## Restricciones de negocio

- **Tiempo de entrega del prototipo no negociable:** el sistema debe estar diseñado y desarrollado en un máximo de 16 semanas (8 semanas para arquitectura y 8 semanas para desarrollo) para cumplir con la presentación a inversionistas.

- **Capacidad limitada de personal:** el equipo de arquitectura estará compuesto por un máximo de 4 personas y el equipo de desarrollo por un máximo de 4 personas, ambos dedicados solo durante su fase correspondiente de 8 semanas.

- **Cumplimiento estricto de normativas sanitarias y regulatorias** aplicables en los países de operación, lo que puede condicionar flujos de trabajo y diseño de datos.

## Restricciones tecnológicas

### Disponibilidad

- La solución (web, móvil, API y base de datos) debe operar con un **SLA mensual ≥ 99.95%**, con tolerancia a fallos y despliegues sin interrupciones (*zero-downtime*).
- Disponibilidad **7x24x365** para todos los módulos administrativos, logísticos y de consulta, sin ventanas de inactividad programadas que afecten procesos críticos.
- Los servicios críticos deben estar distribuidos en al menos **dos zonas de disponibilidad por país/región**.

### Escalabilidad

- El sistema debe soportar **100 usuarios concurrentes por país** y **picos de 400 transacciones por minuto** durante campañas sanitarias o emergencias.
- Auto escalado horizontal en la nube y *sharding* geográfico en la base de datos para soportar proyecciones de aumento de SKUs y transacciones.
- Integración obligatoria con sistemas externos ya definidos: módulos móviles, sensores IoT de temperatura, sistemas regulatorios nacionales y plataformas bancarias. 

### Latencia

- Consultas críticas deben resolverse en ≤ **2 segundos**.
- Generación de rutas en ≤ **3 segundos**. 
- Registro y activación de un nuevo cliente en menos de **1 minuto**.
- Consulta de inventario con respuestas en ≤ **2 segundos**.
- Estado de pedido por cliente institucional con respuesta ≤ **1 segundo**.
- Cálculo de tiempo de entrega y notificación al vendedor en ≤ **2 segundos**.
- Generación de rutas logísticas (hasta 20 camiones) en ≤ **5 segundos**.
- Generación de rutas de entrega en ≤ **3 segundos**.
- Actualización del mapa y cada camión refresco en ≤ **500 ms**.
- Solución óptima de cumplimiento de orden de compra en ≤ **2 segundos**.
- Localización de producto en bodega en ≤ **1 segundo**.
- Registro y carga inicial de datos en < **1 segundo**.
- Respuesta a consultas de estado en < **1 segundo**.
- Actualización de condiciones legales y tributarias en ≤ **10 horas/hombre**.

### Seguridad

- Consultas críticas deben resolverse en ≤ **2 segundos**.
- Backups automatizados con pruebas regulares de recuperación.
- Actualización de condiciones legales y tributarias de un producto en ≤ **10 horas/hombre**.
- Alertas automáticas por operaciones sospechosas, con capacidad de análisis en ≤ **2 segundos**.

## Requisitos de calidad priorizados

### Disponibilidad

La solución tecnológica de MediSupply debe estar siempre disponible, ya que la operación de la compañía no puede detenerse sin generar consecuencias graves para hospitales, clínicas y pacientes.  

Esto implica que, si una parte de la infraestructura falla (por ejemplo, un centro de datos o un servidor), el sistema debe seguir funcionando gracias a mecanismos de redundancia y tolerancia a fallos.  
De esta forma se asegura que la creación y consulta de pedidos —el corazón del negocio— nunca se interrumpan.

### Seguridad

La información que gestiona MediSupply es altamente sensible: incluye datos de instituciones de salud, medicamentos controlados y condiciones logísticas críticas (como la temperatura de vacunas).  
Por lo tanto, el sistema debe proteger estos datos en todo momento.

Esto significa aplicar medidas para que únicamente las personas autorizadas puedan acceder a la plataforma y a la información que les corresponde, evitando accesos indebidos.  
También implica contar con registros de todas las operaciones realizadas, de manera que cualquier actividad sospechosa se pueda detectar rápidamente.

En términos prácticos, esto asegura la confianza de los clientes institucionales, el cumplimiento de las regulaciones sanitarias internacionales y la protección de la reputación de la empresa.

## Backlog de arquitectura

A continuación se encuentra el backlog de arquitectura en Jira (https://proyecto-final-miso-202520-g2.atlassian.net/jira/software/c/projects/PFM2G2/boards/2/backlog). Los ASRs se encuentran con el prefijo ASR- y fueron detallados con los siguientes elementos, como fue indicado en la clase de la semana.


Atributo de calidad | Estímulo | Respuesta y medida de respuesta |
-- | -- | -- |

