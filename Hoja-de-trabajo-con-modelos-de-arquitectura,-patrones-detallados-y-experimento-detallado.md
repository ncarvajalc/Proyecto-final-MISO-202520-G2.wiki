## Resumen semana 8

Tras ejecutar los experimentos se llegó a la conclusión de que la arquitectura propuesta cumple con los ASRs con los que se experimentaron. Además se validó con el tutor y se dio el visto bueno. Por tal motivo, se muestra la arquitectura antes presentada sin ningún ajuste, dado que se validaron las hipótesis de arquitectura planteadas. A continuación se muestra el documento de arquitectura completo:

---

## Modelos de Arquitectura
<img width="1567" height="1254" alt="capas drawio" src="https://github.com/user-attachments/assets/fcb5de58-0616-42b9-8227-5595a1694e94" />

### 1. Capa Web (Capa de Presentación/Frontend)

Esta capa representa la interfaz con el usuario y es donde los clientes interactúan directamente con la aplicación. En el contexto de MediSupply:

- **Componentes:**  
  El diagrama probablemente mostraría el **Web Client (Aplicativo Web)** y el **Mobile Client (Aplicación Móvil)** como los principales puntos de acceso para los usuarios.  
  - **Aplicativo Web:** Utilizado principalmente por los equipos administrativos, operativos y directivos de MediSupply. Permite gestionar estratégicamente compras y proveedores, inventario y logística, y la fuerza de ventas.  
  - **Aplicación Móvil:** Está diseñada para la fuerza comercial en campo y para la autogestión de clientes institucionales.

- **Responsabilidades:**  
  Proporcionar una interfaz intuitiva, capturar datos del usuario, mostrar información de forma clara y organizada, y enviar solicitudes a la capa de API.  
  Ejemplos de funcionalidades:  
  - "Rastrear estado del pedido" (HU-M08)  
  - "Consultar disponibilidad en tiempo real" (HU-M01)  
  - "Localizar producto en bodega" (HU-W05)

- **Requisitos de Calidad:**  
  - Respuestas de consulta inferiores a **2 segundos** en tareas críticas.  
  - **Visibilidad del estado del sistema** para el usuario.

- **Tecnologías de Desarrollo Móvil:**  
  Para el Mobile Client, MediSupply podría optar por:  
  - **Nativo:** Kotlin (Android), Swift/Objective-C (iOS).  
  - **Multiplataforma/Híbrido:** React Native.

---

### 2. Capa API (Capa de Aplicación/Backend)

Esta capa es el "eje central de la plataforma tecnológica" de MediSupply, donde reside la lógica de negocio y se procesan las solicitudes de los clientes.

- **Componentes:**
  - **Load Balancer (Balanceador de Carga):**  
    Distribuye solicitudes entrantes entre múltiples instancias de servidores/microservicios, asegurando **alta disponibilidad** y **escalabilidad horizontal**. Maneja hasta **400 pedidos/minuto**.
  - **API Gateway (con Mecanismo de Monitoreo):**  
    Recibe solicitudes del balanceador y las enruta a los microservicios adecuados.  
    Incluye monitoreo para validar el **estado de salud de los microservicios** y detectar fallas tempranas. Meta de disponibilidad mensual ≥ **99.95%**.
  - **Microservicios (Backend Services):**  
    Cada microservicio tiene responsabilidades específicas:  
    - **Compras y Proveedores:** Gestión de proveedores, carga de productos (individual/masiva).  
    - **Logística e Inventario:** Inventario en bodegas, rutas, monitoreo de flota y cadena de frío.  
    - **Fuerza de Ventas:** Registro de vendedores y planes, visitas, creación de pedidos, recomendaciones por IA.  
    - **Clientes Institucionales:** Registro y autogestión, estado y seguimiento de pedidos, catálogo, historial de compras.  
    - **Seguridad y Auditoría:** Control de acceso, MFA, cifrado de datos sensibles, logs de transacciones, alertas por operaciones sospechosas.
  - **Caché Estratificado:**  
    - Caché de aplicación (resultados de operaciones costosas).  
    - Caché distribuido (Redis) para reducir accesos directos a la base de datos.

- **Requisitos de Calidad:**  
  - **Escalabilidad:** hasta 400 pedidos/min.  
  - **Latencia:** ≤ 2 segundos en consultas críticas.  
  - **Disponibilidad:** ≥ 99.95% mensual.  
  - **Seguridad:** confidencialidad, integridad, trazabilidad.  
  - Servicios críticos distribuidos en al menos **dos zonas de disponibilidad por región**.

---

### 3. Capa de Datos (Data Layer)

Esta capa se encarga del almacenamiento persistente y temporal de la información del sistema.

- **Componentes:**
  - **Base de Datos Principal (PostgreSQL):** Almacena datos críticos.  
  - **Base de Datos Réplica (PostgreSQL):** Copias sincronizadas para alta disponibilidad y distribución de carga de lectura.  

- **Estrategia de Replicación y Particionamiento:**  
  - Replicación para disponibilidad y balanceo de carga.  

- **Flujos de Datos:**  
  Ejemplos:  
  - "Gestión de Proveedores".  
  - "Consulta de Entregas y Seguimiento de Pedidos".

- **Integración con Sistemas Externos:**  
  - **Sensores IoT** para monitoreo de cadena de frío.  
  - **Sistemas externos** (regulatorios o bancarios).

---

### Vista de Componentes (o Funcional)
<img width="1705" height="772" alt="modelo componentes-2 drawio-2" src="https://github.com/user-attachments/assets/dc491005-d981-42d0-a6aa-0270efa044e5" />

#### Mecanismo de Monitoreo en el gateway

Un mecanismo de **"Monitoreo"** en el Gateway es esencial para el proyecto **MediSupply**, principalmente por las siguientes razones:

##### 1. Alta Disponibilidad 
Es crucial para que toda la solución (aplicativo web, API, base de datos y aplicación móvil) alcance una **disponibilidad mensual ≥ 99.95%**.  
Un *Monitor* permite la **detección temprana de fallas**, facilitando la redirección del tráfico a instancias funcionales y asegurando la continuidad operativa.

Si el backend no está disponible, el frontend puede informarlo proactivamente, evitando que el usuario intente acciones que fracasarán.


### Diagrama de componentes

<img width="100%" alt="image" alt="diagrama_general" src="https://github.com/user-attachments/assets/25062469-162d-41f0-a34c-f8b72feceacb" />

Se mostrará el detalle de cada componente principal de la operación a continuación:

![Proyecto Final](https://github.com/user-attachments/assets/efc41f2d-f09a-4e43-99fc-e88d81d93f8c)

### Descripción general

Todos los componentes se comunican entres sí para intercambiar información de la operación, especialmente lo relativo a productos. En las operaciones interviene siempre el sistema de seguridad y auditoría para regular el acceso y llevar registro de las operaciones importantes.

#### Servicio de compras y proveedores

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/9caa84fb-4998-47d4-ac0c-fdc62b0bb2cf" />

Este servicio contiene 3 componentes:

- Componente de proveedores: Es el encargado del registro y gestión de proveedores
- Componente de productos: Es el encargado de registrar los productos con su información detallada.
- Componente de procesador de archivos: Es el encargado de procesar los archivos para cargas masivas.

#### Servicio de seguridad y auditoría

<img width="100%" alt="image" alt="Servicio de Seguridad y Auditoría" src="https://github.com/user-attachments/assets/c2685490-acc3-4340-bbb6-768a6e43c927" />

Este servicio contiene 2 componentes:

- Componente de control de accesos: Es el componente que regula el control de accesos. Maneja los usuarios y el acceso a nivel de roles para cada una de las operaciones que se realicen en el sistema.
- Componente de auditoría: Es el encargado de registrar las operaciones realizadas para tener trazabilidad de las mismas.

#### Servicio de rutas y seguimiento de flotas

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/c535ff7e-1743-4d2f-9d07-f4af268e2e35" />

Este servicio contiene 3 componentes

- Componente de rutas: Es el encargado de gestionar todas las rutas de los camiones y de hacer la recomendación y optimización de rutas.
- Componente de vehículos: Gestiona las flotas disponibles con todos sus datos.
- Componente de de condiciones especiales de entrega: Es el encargado de gestionar pedidos especiales tales como los que involucran cadena de frío.

#### Servicio de logística e inventario

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e9dd8dc8-16a3-4bd0-8223-7b1d012c8f3b" />

Este servicio contiene 3 componentes:

- Componente de bodegas: Es el encargado de gestionar la información de las bodegas donde se almacenan los productos.
- Componente de inventarios: Es el encargado de registrar el inventario; los productos y sus disponibilidades respectivas.
- Componente de operaciones logísticas: Es el encargado de gestionar las acciones que se realizan con cada uno de los productos y el inventario de las bodegas.

#### Servicio de fuerza de ventas 

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6ea17eb3-d730-4362-b20b-51943ba3f3d2" />

Este servicio contiene 7 componentes:

- Componente de territorios: Gestiona la información de cada uno de los territorios a los cuales está asignado un vendedor.
- Componente de vendedores: Gestiona la información de los vendedores que hacen parte de la fuerza de ventas.
- Componente de cliente institucional: Gestiona la información de los clientes institucionales con los que puede tener contacto la fuerza de ventas.
- Reportes: Encargado de generar reportes para medir la operación de la fuerza de ventas.
- Visitas: Encargado de llevar registro de las visitas realizadas por el vendedor a los clientes.
- Ventas: Encargado del registro de ventas realizadas por la fuerza de ventas a clientes.
- Multimedia: Encargado del registro de evidencia multimedia de las visitas por parte de los vendedores.

### Vista de Información (Modelo de Datos)
Las vistas de información se han separado por las épicas del proyecto priorizadas:
#### 1. Compras y proveedores

![informacion_compras_proveedores](https://github.com/user-attachments/assets/3e2a9fe8-7be4-4611-8c87-a70b4dcd7193)

##### Flujo de Gestión de Proveedores

Un usuario o proceso puede iniciar la carga de un archivo que contiene información de proveedores. Este archivo se registra en la tabla UploadFileSupplier, que almacena detalles como el nombre del archivo, su ruta y el estado de la carga.

* El sistema procesa el archivo fila por fila, validando los datos de cada proveedor.

* Por cada fila procesada, se genera un registro en la tabla UploadLogSupplier. Este registro captura el estado del procesamiento (row_status), cualquier mensaje de error (error_message) y las referencias a las tablas UploadFileSupplier y Supplier.

* Si una fila es válida, se crea o actualiza un registro en la tabla Supplier con la información del proveedor.

* Paralelamente, la información de certificaciones relacionada se almacena en la tabla certification, vinculada al proveedor correspondiente a través de la clave foránea supplier_id.

* El estado del archivo completo se actualiza en UploadFileSupplier una vez que todas las filas han sido procesadas.

* También se tendrá activa la posibilidad de poder cargar un registro de proveedor individual.

##### Flujo de Gestión de Productos

Existe un proceso para la carga de archivos que contienen información de productos:

* Un archivo de productos se carga y registra en la tabla UploadFileProduct, almacenando su nombre, ruta y estado.

* El sistema procesa el archivo, y por cada fila, se crea un registro en la tabla UploadLogProduct. Este registro documenta el resultado del procesamiento, incluyendo el estado, mensajes de error y las referencias a las tablas UploadFileProduct y Product.

* Si los datos de una fila son válidos, se crea o actualiza un registro en la tabla Product.

* La información complementaria, como las especificaciones técnicas, se almacena en las tablas Technical_Sheet y Specification. Ambas tablas están vinculadas a la tabla Product a través de la clave foránea product_id.

* Una vez que el procesamiento del archivo ha finalizado, se actualiza el estado en UploadFileProduct.

* También se tendrá activa la posibilidad de poder cargar un registro de un producto individual.

---
---

#### 2. Logística e inventario y rutas y seguimiento de flotas

<img src="https://github.com/user-attachments/assets/4aea713a-354f-4658-a609-85443b221ac6" width="800" />


##### Flujo de Gestión de Inventario en Bodega

* Un usuario o proceso puede iniciar la carga de un archivo que contiene información de inventario en bodegas. Este archivo se registra en la tabla UploadFileInventory, que almacena datos como el nombre del archivo, su ruta y el estado de la carga.

* El sistema procesa el archivo fila por fila, validando los datos de cada registro de inventario.

* Por cada fila procesada, se genera un registro en la tabla UploadLogInventory. Este registro captura el estado del procesamiento (row_status), cualquier mensaje de error (error_message) y las referencias al archivo original (UploadFileInventory) y al inventario validado (ProductInventory).

* Si la fila es válida, se crea o actualiza un registro en la tabla ProductInventory, que mantiene la información de los productos almacenados en una bodega específica: número de lote, cantidad disponible, fecha de vencimiento, condiciones de almacenamiento y estado.

* La tabla ProductInventory está vinculada a la entidad Warehouse, que representa cada centro de distribución con su nombre, ubicación, tipo de almacenamiento (general, frío o ultrafrío) y capacidad.

* Adicionalmente, las consultas y operaciones de picking que realicen los operarios quedan registradas en la tabla PickingLog, asociada al inventario correspondiente. Allí se documenta el usuario que ejecutó la acción, la naturaleza de la operación (consulta o picking), el momento en que se realizó y los comentarios registrados.

##### Flujo de Generación y Ejecución de Rutas

* El sistema permite a los planificadores logísticos generar rutas de entrega que se almacenan en la tabla Route, la cual contiene la fecha de la ruta, la distancia total, el tiempo estimado, el nivel de prioridad y el estado.

* Cada ruta se compone de múltiples paradas registradas en la tabla RouteStop, vinculada a Route. En esta tabla se almacena el cliente a atender, la secuencia de la parada, la hora estimada de llegada y el estado de entrega.

* Las rutas se asignan a vehículos específicos registrados en la tabla Vehicle, donde se define la placa, el tipo (cadena de frío o estándar), la capacidad y el estado operativo.

##### Flujo de Monitoreo de Flota y Cadena de Frío

* Cada vehículo puede ser monitoreado en tiempo real mediante registros en la tabla VehicleTracking, que almacena su ubicación geográfica (latitud y longitud), la temperatura interna, el nivel de carga y la marca temporal del dato.

* Si se detecta que un vehículo de cadena de frío supera los rangos permitidos de temperatura, se genera un evento en la tabla ColdChainAlert. Este evento queda vinculado al vehículo afectado y contiene el tipo de alerta, el valor medido, el rango esperado, el momento de la detección y la persona o rol notificado.

* De esta forma, el sistema asegura la trazabilidad de las operaciones logísticas y de almacenamiento, permite reaccionar ante incidentes en tiempo real y garantiza que los productos sensibles lleguen en condiciones óptimas a su destino.

---
---

#### 3. Fuerza de Ventas

![informacion_fuerza_ventas](https://github.com/user-attachments/assets/6f765ce0-c426-4655-a81a-3bb5350983ba)

Para gestionar la fuerza de ventas, los territorios, los objetivos y las ventas. A continuación, se presenta un flujo general de las capacidades que el sistema podría ofrecer.

1. Gestión de Vendedores y Territorios
El sistema permite administrar a los vendedores y asignarles territorios de venta. Cada vendedor puede tener asignado uno o más territorios, y cada asignación tiene un período de vigencia definido por una fecha de inicio y una de fin. Esto facilita el control y la reestructuración de las áreas de venta a lo largo del tiempo.

1. Establecimiento de Objetivos de Venta
Se pueden crear planes de venta que contienen objetivos específicos para los vendedores. Un plan de venta define un marco temporal, mientras que los objetivos se vinculan a un vendedor en particular dentro de ese plan. Esto permite establecer metas claras y medibles para cada miembro del equipo de ventas.

1. Registro de Ventas
El sistema puede registrar las ventas realizadas. Cada venta está vinculada a un vendedor específico, lo que permite atribuir las transacciones directamente a quien las realizó. Este registro es fundamental para el seguimiento del desempeño y el cálculo de comisiones.

1. Análisis y Reportes
A partir de la información almacenada, el sistema puede generar reportes y análisis. Es posible monitorear el progreso de los vendedores hacia sus objetivos, evaluar el rendimiento de los territorios, y analizar las ventas realizadas en períodos específicos. La combinación de estos datos proporciona una visión completa del desempeño del equipo de ventas y la eficacia de las estrategias implementadas.


---
---

#### 4. Seguridad y auditoria

![informacion_seguridad_auditoria](https://github.com/user-attachments/assets/b282591a-2992-43d2-b948-50a42b70f19a)

Este diagrama de datos servirá como base para un experimento centrado en la consulta de reportes y la verificación para el atributo de seguridad. El flujo se expande en los siguientes pasos:

**Inicio del Experimento y Verificación de Permisos**

* Un usuario intenta acceder a un reporte del sistema.

* Antes de conceder el acceso, se ejecuta una verificación para confirmar que el usuario que inició la sesión tiene los permisos requeridos.

* Si el usuario no tiene los permisos, el acceso al reporte es denegado.

**Consulta de Reporte de Pedidos**

Una vez que los permisos son validados, el sistema permite al usuario acceder al reporte.

El reporte utilizará los datos de las tablas Customer y Order para generar información relevante.

**Generación de la Información**

El reporte presenta los resultados, permitiendo al usuario ver el historial de pedidos de un cliente, el monto total gastado, etc.

---

![usuario_password](https://github.com/user-attachments/assets/ec3dd997-b53b-4503-8594-97dace77f01d)

El flujo completo, incluyendo el proceso de inicio de sesión y validación, sería el siguiente:

###### Creación de Permisos:
Se definen las acciones específicas que se pueden realizar en el sistema teniendo en cuenta las relaciones entre usuarios y sus permisos.

###### Definición de Perfiles:
Se crean perfiles que agrupan los permisos. Por ejemplo, el perfil administrador podría tener permisos para crear_documento, editar_perfil, y eliminar_usuario.

###### Asignación a Usuarios:
Al crear un usuario, se le asigna uno de los perfiles definidos.

###### Paso Adicional: El Proceso de Logueo
* Validación y Autenticación:

Un usuario intenta iniciar sesión proporcionando su username y password_hash.

El sistema valida que el usuario exista en la tabla user y que la contraseña sea correcta.

Si la autenticación es exitosa, el sistema obtiene el profile_id del usuario.

A través del profile_id, el sistema consulta la tabla profile_permission para obtener todos los permisos asociados a ese perfil.

* Autorización:

Una vez que el usuario ha iniciado sesión, el sistema utiliza los permisos obtenidos para determinar qué acciones puede realizar. Por ejemplo, si el usuario tiene asignado el perfil editor, el sistema le permitirá crear y editar documentos, pero no eliminar usuarios.

---
---

#### 5. Gestión comercial de campo

![informacion_gestion_comercial_campo](https://github.com/user-attachments/assets/959148ed-ab21-4c25-9b69-559b1e14a831)

El flujo comienza con la asignación de clientes a vendedores específicos. A partir de esa asignación, los vendedores pueden realizar visitas a los clientes para documentar hallazgos y adjuntar archivos multimedia. Además, los vendedores pueden crear órdenes de compra para los clientes, las cuales contienen productos con sus respectivas cantidades. Las órdenes de compra tienen un estado que probablemente se actualiza a lo largo del proceso. El sistema también mantiene un registro del stock actual de los productos disponibles.

---
---

#### 6.Transparencia de clientes institucionales

<img src="https://github.com/user-attachments/assets/390bbe4b-d1ca-4e30-bee9-56fb87833473" width="800" />

##### Flujo de Registro de Clientes Institucionales

Un cliente institucional (hospital, clínica, laboratorio) puede iniciar el proceso de registro en la plataforma.
Los datos básicos se almacenan en la tabla ClientInstitution, incluyendo nombre, identificación tributaria, tipo de institución, dirección, contacto y estado.

Si el registro se hace de forma masiva, el archivo cargado se guarda en la tabla UploadFileClient, que conserva el nombre, la ruta y el estado de la carga.
El sistema procesa cada fila del archivo y genera un registro en la tabla UploadLogClient, que documenta el resultado de la validación (row_status), los errores encontrados y la relación con el cliente validado y el archivo de origen.

De esta forma, la identificación tributaria del cliente se valida automáticamente durante el registro y queda trazabilidad del proceso de carga.

##### Flujo de Creación y Autogestión de Pedidos

El cliente institucional puede crear pedidos en cualquier momento a través del portal web o la aplicación móvil.
Cada pedido queda registrado en la tabla Order, con datos como fecha de creación, estado (recibido, en preparación, en tránsito, entregado o devuelto) y monto total.

Los productos que conforman el pedido se guardan en la tabla OrderDetail, donde se especifican el producto, la cantidad, el precio unitario y el subtotal correspondiente.

El sistema valida la disponibilidad de inventario en tiempo real y confirma de inmediato el pedido, generando un número de orden y un resumen de la solicitud.

##### Flujo de Consulta de Entregas y Seguimiento de Pedidos

Una vez creado un pedido, se pueden programar entregas en la tabla ScheduledDelivery, donde se registra la fecha estimada, el vehículo asignado y el estado.

El seguimiento en tiempo real se gestiona a través de la tabla OrderTracking, que documenta el estado del pedido en cada momento, la ubicación del envío, el tiempo estimado de llegada (ETA) y las actualizaciones relevantes.
El cliente puede visualizar esta información desde el portal o la app, con tiempos de respuesta inferiores a 2 segundos.

##### Flujo de Catálogo y Documentación de Productos

El cliente tiene acceso a un catálogo digital centralizado, representado en la tabla CatalogProduct, que incluye nombre, descripción, precio y estado de disponibilidad.

Cada producto puede tener asociada información técnica registrada en la tabla TechnicalSheet, como especificaciones, condiciones de almacenamiento y fabricante.
Adicionalmente, las certificaciones regulatorias vigentes se documentan en la tabla Certification, vinculada a cada producto del catálogo.

Esto permite que el cliente consulte fichas técnicas, compare precios y valide la documentación antes de realizar la compra, garantizando decisiones informadas y cumplimiento normativo.

##### Flujo de Historial de Compras

Todos los pedidos realizados quedan registrados en la tabla PurchaseHistory, vinculada al cliente institucional correspondiente.

El historial permite consultar detalles de pedidos anteriores, incluyendo fechas, productos solicitados, cantidades, estados, devoluciones y observaciones.
El cliente puede filtrar y buscar información por rango de fechas, estado o producto, e incluso descargar el historial en formatos estándar como PDF o Excel.

Esto asegura trazabilidad completa de todas las transacciones y transparencia en la relación con MediSupply.


### Vista de Despliegue

<img width="1297" height="2102" alt="modeloDespliegueSemana5 drawio-2" src="https://github.com/user-attachments/assets/cb8ab024-093a-489d-9125-d55e1020bf5e" />

#### Tácticas de Arquitectura 

##### 1. Load Balancing (Balanceador de Carga)

###### Descripción
El Load Balancing es una táctica de disponibilidad que distribuye las solicitudes entrantes entre múltiples instancias de servidores o servicios para evitar que una sola instancia se sobrecargue.


- **Componentes**: 
  - Balanceador de carga principal que distribuye tráfico hacia los servidores de aplicación
  - Load Balancer interno para servicios backend
  - Distribución entre múltiples instancias de servidores web

###### Beneficios
- **Alta disponibilidad**: Si un servidor falla, el tráfico se redirige automáticamente a servidores sanos
- **Escalabilidad horizontal**: Permite agregar más servidores para manejar mayor carga
- **Mejor rendimiento**: Distribuye la carga evitando cuellos de botella
- **Mantenimiento sin interrupciones**: Permite actualizar servidores individualmente

###### Justificación
Esencial para sistemas con alta demanda donde una sola instancia no puede manejar todo el tráfico. Mejora significativamente la tolerancia a fallos y la capacidad de respuesta del sistema.

---

##### 2. Caching Estratificado

###### Descripción
El Caching es una táctica de rendimiento que almacena temporalmente datos frecuentemente accedidos en ubicaciones de acceso rápido para reducir la latencia y la carga en los sistemas backend.


- **Cache de Aplicación**: Ubicado en la capa de servicios para almacenar resultados de operaciones costosas
- **Cache de Almacenamiento**: En la capa de datos para reducir accesos a la base de datos
- **Cache Distribuido**: Implementado como componente independiente (Redis Cache/Sesiones Cache)

###### Beneficios
- **Reducción de latencia**: Acceso ultra-rápido a datos frecuentemente solicitados
- **Menor carga en BD**: Reduce las consultas directas a la base de datos principal
- **Mejor experiencia de usuario**: Respuestas más rápidas en la aplicación
- **Escalabilidad mejorada**: Permite manejar más usuarios concurrentes

###### Justificación
Crítico para aplicaciones con patrones de acceso repetitivos. El caching estratificado en múltiples niveles maximiza el rendimiento al capturar diferentes tipos de datos en las ubicaciones más apropiadas.

---

##### 3. Database Replication

###### Descripción
La Database Replication es una táctica de disponibilidad y rendimiento que mantiene copias sincronizadas de los datos en múltiples servidores de base de datos.


- **Base de Datos Principal**: PostgreSQL Server como fuente primaria de datos
- **Base de Datos Réplica**: PostgreSQL Server configurado para replicación
- **Configuración**: Réplica de solo lectura para distribución de carga

###### Beneficios
- **Alta disponibilidad**: Si la BD principal falla, la réplica puede asumir el rol primario
- **Distribución de carga de lectura**: Las consultas de lectura se pueden dirigir a la réplica
- **Backup en tiempo real**: La réplica sirve como respaldo actualizado constantemente
- **Mejora en rendimiento**: Separación de operaciones de lectura y escritura

###### Justificación
Fundamental para sistemas críticos que no pueden permitirse tiempo de inactividad. La replicación asegura continuidad del negocio y mejora el rendimiento al distribuir las operaciones de base de datos entre múltiples servidores.

---

##### Sinergia entre las Tácticas

Estas tres tácticas trabajan en conjunto para crear un sistema robusto:

- **Load Balancing + Caching**: El balanceador puede dirigir tráfico considerando el estado de los caches
- **Caching + Database Replication**: Reduce la carga en ambas BDs al servir datos desde cache
- **Load Balancing + Database Replication**: Permite distribuir consultas entre la BD principal y réplicas

---

## Diseño del Experimento

Se determinó que se realizarían 2 experimentos. Uno por cada atributo priorizado: seguridad y disponibilidad. A continuación se encuentran los artefactos que detallan el diseño de cada uno de los experimentos:


### Diagramas del Experimento:

#### Seguridad
- [Diagramas de Seguridad](https://github.com/user-attachments/files/22198271/Diseno.Estrategia.Seguridad.pdf)

#### Disponibilidad
- [Diagramas de disponibilidad](https://github.com/user-attachments/files/22198561/Diseno.estrategia.disponibilidad.pro.-.refinado.pdf)

### Experimento

#### Experimento seguridad

- [EA-001.pdf](https://github.com/user-attachments/files/22015995/EA-001.pdf)

#### Experimento disponibilidad

- [EA-002.pdf](https://github.com/user-attachments/files/22016671/EA-002.pdf)


