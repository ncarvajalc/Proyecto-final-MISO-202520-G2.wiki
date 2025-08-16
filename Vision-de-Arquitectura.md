# Visión de Arquitectura

## Problema de negocio a resolver

MediSupply necesita unificar y digitalizar la operación de compras, inventarios, ventas y logística en 4 países para:

- Anticipar la demanda y reducir pérdidas (vencimientos, cadena de frío, reprocesos).
- Aumentar ventas y mejorar la experiencia de clientes institucionales con tiempos de respuesta y entrega exigentes.
- Operar 7x24x365 con métricas estrictas de latencia, disponibilidad y escalabilidad.
- Cumplir regulaciones sanitarias y tributarias multi-país.

La solución debe ser una plataforma web y móvil con información en tiempo real, algoritmos de optimización (compras, rutas, recomendaciones) e integración con IoT (temperatura), sistemas regulatorios y plataformas de pago, diseñada para un entorno altamente exigente en **disponibilidad, rendimiento, seguridad y capacidad de evolución**.

## Objetivos de los Stakeholders

### Dirección General
- Crecer mínimo un 10% anual en ingresos por 4 años.
- Elevar satisfacción del cliente sobre el 90%.

### Gerencia Comercial
- Aumentar clientes activos en +5% anual.
- Incrementar pedidos mensuales en +12% anual.
- Procesar hasta 400 pedidos por minuto hasta por 1 hora.
- Registro y activación de un cliente en < 1 minuto.
- Consulta de inventario en ≤ 2 segundos (web y móvil).
- Estado de pedido en ≤ 1 segundo.
- Generación de informes por comercial, producto o zona.
- Consulta historial de pedidos con entregas, devoluciones y cumplimiento.
- Sugerencias de productos a ofrecer al cliente.
- Consulta de ruta de visitas programada, con tiempos y optimización.
- Registro de visitas y creación de pedidos en línea con inventario en tiempo real.
- Notificación de fecha de entrega en ≤ 2 segundos.
- Reducir pedidos rechazados en 30% en ≤ 2 años.

### Gerencia de Logística y Operaciones
- Entregas en < 24 horas a instituciones críticas.
- Generación de rutas logísticas (20 camiones) en ≤ 5 segundos.
- Rutas de entrega óptimas en ≤ 3 segundos.
- Actualización del mapa y camiones en ≤ 500 ms.
- Cumplimiento de orden de compra en ≤ 2 segundos.
- Localización de producto en ≤ 1 segundo.
- Reducir pérdidas por vencimiento en 60% en ≤ 2 años.

### Gerencia de Experiencia Clientes
- Superar 90% en satisfacción de clientes institucionales.

### Clientes institucionales
- Registro y carga inicial en < 1 segundo.
- Respuesta a consultas de estado en < 1 segundo.
- Interfaz intuitiva y multilenguaje.

### Dirección de Sistemas y Tecnología
- Operación 7x24x365 con acceso seguro multi-país.
- Escalado automático, observabilidad y seguridad (MFA, cifrado, auditoría).
- Mantenimientos sin afectar la operación.
- Servicios críticos distribuidos en ≥ 2 zonas de disponibilidad por país/región.
- Backups automatizados con pruebas de recuperación.

### Dirección de Seguridad, Auditoría y Regulaciones
- Control de acceso por roles.
- Actualización legal/tributaria en ≤ 10 horas/hombre.
- Registro detallado de transacciones y acciones.
- Auditoría de operaciones sensibles.
- Alertas automáticas por operaciones sospechosas (análisis ≤ 2 segundos).
- Trazabilidad completa de cada producto.
- Seguridad reforzada para instituciones públicas o de alto riesgo.
- Segregación de datos por país y trazabilidad de cambios.

## Riesgos identificados

- **Plazo no negociable para prototipo**: 16 semanas (8 arquitectura + 8 desarrollo); cualquier retraso impacta financiamiento.
- **Capacidad limitada**: 4 personas en arquitectura y 4 en desarrollo → requiere priorización estricta.
- **Integración con sistemas regulatorios/tributarios**: FDA, EMA, INVIMA, DIGEMID, COFEPRIS; riesgo de incompatibilidad o cambios normativos.
- **Calidad y consistencia de datos**: riesgo de pedidos erróneos, proyecciones imprecisas y rutas subóptimas.
- **Pérdidas por fallos en cadena de frío**: riesgo millonario por productos deteriorados.
- **Rendimiento en picos de demanda**: hasta 400 transacciones/minuto → riesgo de latencias altas o fallos.
- **Alta exigencia de disponibilidad**: SLA ≥ 99.95%, despliegues sin downtime; cualquier falla impacta clientes clínicos.
- **Cumplimiento de seguridad y privacidad**: vulnerabilidades → sanciones, pérdida de confianza, daño reputacional.
- **Adopción por usuarios**: falta de capacitación o curva de aprendizaje elevada limita beneficios.
- **Dependencia de terceros**: plataformas bancarias, geolocalización e IoT.

## Restricciones

### De negocio
- Tiempo de entrega del prototipo: 16 semanas (8 arquitectura + 8 desarrollo).
- Capacidad máxima: 4 personas en arquitectura y 4 en desarrollo.
- Cumplimiento estricto de normativas sanitarias y regulatorias.

### De tecnología

#### Disponibilidad
- SLA mensual ≥ 99.95%, tolerancia a fallos y **zero-downtime**.
- Disponibilidad 7x24x365 sin ventanas de inactividad en procesos críticos.
- Servicios críticos distribuidos en al menos 2 zonas de disponibilidad por país/región.

#### Escalabilidad
- 100 usuarios concurrentes por país.
- 400 transacciones por minuto en campañas sanitarias/emergencias.
- Auto-escalado en la nube y *sharding* geográfico en BD.
- Integración obligatoria con móviles, IoT de temperatura, sistemas regulatorios y bancarios.

#### Latencia
- Consultas críticas en ≤ 2s.
- Rutas en ≤ 3s (logística 20 camiones en ≤ 5s).
- Registro cliente < 1 min.
- Inventario ≤ 2s, estado de pedido ≤ 1s.
- Notificación entrega ≤ 2s.
- Actualización mapa/camiones ≤ 500 ms.
- Cumplimiento de orden ≤ 2s.
- Localización en bodega ≤ 1s.
- Registro inicial de datos < 1s.
- Consultas de estado < 1s.
- Actualización legal/tributaria ≤ 10 horas/hombre.

#### Seguridad
- Consultas críticas ≤ 2s.
- Backups automatizados con pruebas de recuperación.
- Actualización legal/tributaria ≤ 10 horas/hombre.
- Alertas automáticas por operaciones sospechosas (análisis ≤ 2s).

## Esfuerzo estimado para construir la aplicación

El proceso de estimación se llevó a cabo en sesiones de coordinación entre los integrantes del equipo. Durante estas reuniones, se revisaron las funcionalidades críticas definidas en el Backlog.  

Cada equipo aportó su experiencia para dimensionar la complejidad, los riesgos y las dependencias de las distintas tareas. Se utilizó un enfoque iterativo, validando los supuestos con base en experiencias previas y ajustando las estimaciones según el impacto en la integración con sistemas externos, la criticidad de los flujos de negocio y los niveles de disponibilidad y seguridad exigidos.  

Como resultado de este proceso, se consensuó un esfuerzo total de **110 puntos de historia**, que refleja tanto la complejidad técnica como el trabajo de coordinación requerido para entregar un prototipo funcional en el plazo de 16 semanas. Este valor permite establecer una línea base para la planificación y seguimiento del avance, asegurando que los equipos puedan priorizar funcionalidades críticas y mantener un ritmo sostenible de desarrollo.


## Modelo de Dominio

<img width="1042" height="1079" alt="Modelo de dominio drawio" src="https://github.com/user-attachments/assets/869ddc71-308a-40ac-a879-6b6de3e57bdc" />

## Modelo de Componentes

<img width="1790" height="571" alt="ModeloComponentes" src="https://github.com/user-attachments/assets/2e854d31-5eba-4526-a032-c8a7abf93dd9" />

## Modelo de Despliegue

<img width="1245" height="1883" alt="DiagranaDespliegue3 drawio" src="https://github.com/user-attachments/assets/2dc71a32-2c3d-4314-85cb-a31d53b4351e" /> 

## Modelo contexto 

<img width="2264" height="434" alt="contexto drawio" src="https://github.com/user-attachments/assets/005f26bb-1764-41be-be2e-9d2d48e4a87c" />
