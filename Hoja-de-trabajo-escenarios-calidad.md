# Atributos priorizados: Disponibilidad y seguridad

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
