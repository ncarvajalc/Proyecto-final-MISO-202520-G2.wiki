## Modelos de Arquitectura

### Vista de Componentes (o Funcional)
<img width="1789" height="772" alt="modelo componentes-2 drawio" src="https://github.com/user-attachments/assets/e79c8900-5724-4e8b-b049-6a1851445cc2" />
# Mecanismo de Heartbeat en el Frontend

Un mecanismo de **"heartbeat"** en el frontend es esencial para el proyecto **MediSupply**, principalmente por las siguientes razones:

## 1. Alta Disponibilidad 
Es crucial para que toda la solución (aplicativo web, API, base de datos y aplicación móvil) alcance una **disponibilidad mensual ≥ 99.95%**.  
Un *heartbeat* permite la **detección temprana de fallas**, facilitando la redirección del tráfico a instancias funcionales y asegurando la continuidad operativa.

## 2. Detección y Monitoreo de Fallas
El frontend puede actuar como un **componente monitor** para:
- **Validar el estado de salud de los microservicios** del backend.  
- **Evaluar periódicamente** su funcionamiento.  

Esto es clave para la **tolerancia a fallos** y la **resiliencia ante caídas parciales** de módulos críticos.  
Por ejemplo: si una bodega específica está inactiva, el sistema puede detectarlo y reaccionar a tiempo.


Un *heartbeat* ayuda a verificar que el backend está respondiendo dentro de los tiempos requeridos para cumplir estas estrictas latencias.

## 4. Visibilidad del Estado del Sistema y Prevención de Errores
El *heartbeat* proporciona **retroalimentación** al usuario sobre el estado del sistema, alineándose con principios de usabilidad como:
- **Visibilidad del estado del sistema**.  
- **Prevención de errores**.  

Si el backend no está disponible, el frontend puede informarlo proactivamente, evitando que el usuario intente acciones que fracasarán.

### Vista de Información (Modelo de Datos)

### Vista de Despliegue
<img width="1297" height="2102" alt="modeloDespliegueSemana3 drawio" src="https://github.com/user-attachments/assets/a1ebb814-31b0-44f9-b610-fb260c8155e0" />

# Tácticas de Arquitectura 

## 1. Load Balancing (Balanceador de Carga)

### Descripción
El Load Balancing es una táctica de disponibilidad que distribuye las solicitudes entrantes entre múltiples instancias de servidores o servicios para evitar que una sola instancia se sobrecargue.


- **Componentes**: 
  - Balanceador de carga principal que distribuye tráfico hacia los servidores de aplicación
  - Load Balancer interno para servicios backend
  - Distribución entre múltiples instancias de servidores web

### Beneficios
- **Alta disponibilidad**: Si un servidor falla, el tráfico se redirige automáticamente a servidores sanos
- **Escalabilidad horizontal**: Permite agregar más servidores para manejar mayor carga
- **Mejor rendimiento**: Distribuye la carga evitando cuellos de botella
- **Mantenimiento sin interrupciones**: Permite actualizar servidores individualmente

### Justificación
Esencial para sistemas con alta demanda donde una sola instancia no puede manejar todo el tráfico. Mejora significativamente la tolerancia a fallos y la capacidad de respuesta del sistema.

---

## 3. Caching Estratificado

### Descripción
El Caching es una táctica de rendimiento que almacena temporalmente datos frecuentemente accedidos en ubicaciones de acceso rápido para reducir la latencia y la carga en los sistemas backend.


- **Cache de Aplicación**: Ubicado en la capa de servicios para almacenar resultados de operaciones costosas
- **Cache de Almacenamiento**: En la capa de datos para reducir accesos a la base de datos
- **Cache Distribuido**: Implementado como componente independiente (Redis Cache/Sesiones Cache)

### Beneficios
- **Reducción de latencia**: Acceso ultra-rápido a datos frecuentemente solicitados
- **Menor carga en BD**: Reduce las consultas directas a la base de datos principal
- **Mejor experiencia de usuario**: Respuestas más rápidas en la aplicación
- **Escalabilidad mejorada**: Permite manejar más usuarios concurrentes

### Justificación
Crítico para aplicaciones con patrones de acceso repetitivos. El caching estratificado en múltiples niveles maximiza el rendimiento al capturar diferentes tipos de datos en las ubicaciones más apropiadas.

---

## 4. Database Replication

### Descripción
La Database Replication es una táctica de disponibilidad y rendimiento que mantiene copias sincronizadas de los datos en múltiples servidores de base de datos.


- **Base de Datos Principal**: PostgreSQL Server como fuente primaria de datos
- **Base de Datos Réplica**: PostgreSQL Server configurado para replicación
- **Configuración**: Réplica de solo lectura para distribución de carga

### Beneficios
- **Alta disponibilidad**: Si la BD principal falla, la réplica puede asumir el rol primario
- **Distribución de carga de lectura**: Las consultas de lectura se pueden dirigir a la réplica
- **Backup en tiempo real**: La réplica sirve como respaldo actualizado constantemente
- **Mejora en rendimiento**: Separación de operaciones de lectura y escritura

### Justificación
Fundamental para sistemas críticos que no pueden permitirse tiempo de inactividad. La replicación asegura continuidad del negocio y mejora el rendimiento al distribuir las operaciones de base de datos entre múltiples servidores.

---

## Sinergia entre las Tácticas

Estas tres tácticas trabajan en conjunto para crear un sistema robusto:

- **Load Balancing + Caching**: El balanceador puede dirigir tráfico considerando el estado de los caches
- **Caching + Database Replication**: Reduce la carga en ambas BDs al servir datos desde cache
- **Load Balancing + Database Replication**: Permite distribuir consultas entre la BD principal y réplicas

---

## Patrones Detallados

van los los estilos y tácticas y asociaciones con los patrones de diseño

---

## Diseño del Experimento

Se determinó que se realizarían 2 experimentos. Uno por cada atributo priorizado: seguridad y disponibilidad. A continuación se encuentran los artefactos que detallan el diseño de cada uno de los experimentos:

### Experimento seguridad

- [EA-001.pdf](https://github.com/user-attachments/files/22015995/EA-001.pdf)

### Experimento disponibilidad

- TODO

