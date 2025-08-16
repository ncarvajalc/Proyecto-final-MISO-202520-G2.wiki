# Hoja de Trabajo

## Objetivos

- Incrementar en al menos un 10% anual los ingresos totales durante los próximos 4 años, mediante la optimización de compras, reducción de pérdidas y aumento de la eficiencia operativa en la cadena de suministros médicos.

- Reducir en un 60% las pérdidas por vencimiento de productos y en un 30% los pedidos rechazados en un plazo máximo de 24 meses, gracias a la visibilidad en tiempo real de inventarios, control de cadena de frío y optimización de rutas.

- Aumentar en un 5% anual la base de clientes institucionales activos y en un 12% anual el número de pedidos procesados, en los próximos 4 años, mediante el fortalecimiento del canal digital y la implementación de la aplicación móvil para autogestión de pedidos.

- Garantizar tiempos de entrega ≤ 24 horas para instituciones críticas y ≤ 48 horas para zonas intermedias, manteniendo un nivel de satisfacción del cliente institucional ≥ 90%, a partir del primer año de operación del nuevo sistema.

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

