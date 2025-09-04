## Modelos de Arquitectura

### Vista de Componentes (o Funcional)
<img width="1705" height="772" alt="modelo componentes-2 drawio-2" src="https://github.com/user-attachments/assets/dc491005-d981-42d0-a6aa-0270efa044e5" />

#### Mecanismo de Monitoreo en el gateway

Un mecanismo de **"Monitoreo"** en el Gateway es esencial para el proyecto **MediSupply**, principalmente por las siguientes razones:

##### 1. Alta Disponibilidad 
Es crucial para que toda la solución (aplicativo web, API, base de datos y aplicación móvil) alcance una **disponibilidad mensual ≥ 99.95%**.  
Un *Monitor* permite la **detección temprana de fallas**, facilitando la redirección del tráfico a instancias funcionales y asegurando la continuidad operativa.

Si el backend no está disponible, el frontend puede informarlo proactivamente, evitando que el usuario intente acciones que fracasarán.

### Vista de Información (Modelo de Datos)
Las vistas de información se han separado por las épicas del proyecto priorizadas:
#### 1. Compras y proveedores

![informacion_compras_proveedores](https://github.com/user-attachments/assets/3e2a9fe8-7be4-4611-8c87-a70b4dcd7193)

---
---

#### 2. Logística e inventario

<img width="1445" height="684" alt="Informacion logistica" src="https://github.com/user-attachments/assets/4aea713a-354f-4658-a609-85443b221ac6" />

---
---

#### 3. Fuerza de Ventas

![informacion_fuerza_ventas](https://github.com/user-attachments/assets/6f765ce0-c426-4655-a81a-3bb5350983ba)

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
Se definen las acciones específicas que se pueden realizar en el sistema (ej., crear_documento, editar_perfil, eliminar_usuario).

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

---
---

#### 6.Transparencia de clientes institucionales (Francisco Semana 5)

//TODO: incluir grafico aquí

### Vista de Despliegue
<img width="1297" height="2102" alt="modeloDespliegueSemana3 drawio" src="https://github.com/user-attachments/assets/a1ebb814-31b0-44f9-b610-fb260c8155e0" />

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

### Experimento seguridad

- [EA-001.pdf](https://github.com/user-attachments/files/22015995/EA-001.pdf)

### Experimento disponibilidad

- [EA-002.pdf](https://github.com/user-attachments/files/22016671/EA-002.pdf)