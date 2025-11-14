# Despliegue Multi-Región de Warehouse en Cloud Run

## Resumen

El servicio **`warehouse`** fue configurado para operar en **alta disponibilidad (HA)** mediante un **despliegue multi-región** y un **balanceador de carga global**.  
Esto permite mantener la continuidad del servicio incluso si una región falla parcial o totalmente.

---

## Componentes Creados

| Componente | Descripción | Región |
|-------------|--------------|--------|
| **Cloud Run Service (warehouse)** | Servicio principal desplegado sobre infraestructura serverless | `us-central1` y `us-east1` |
| **Network Endpoint Groups (NEGs)** | Puntos de conexión que representan las instancias serverless del servicio en cada región | `warehouse-neg-us-central1`, `warehouse-neg-us-east1` |
| **Backend Service (warehouse-backend)** | Agrupa los endpoints regionales y gestiona el enrutamiento del tráfico | Global |
| **Health Check (warehouse-health-check)** | Verifica la salud de cada región y decide si puede recibir tráfico | Global |
| **Load Balancer (HTTP Global)** | Distribuye solicitudes entrantes a la región disponible más cercana y saludable | Global |
| **Global Static IP (warehouse-ip)** | IP pública global asignada al balanceador | Global |

---

## Flujo de Despliegue

1. **Se desplegaron dos instancias del servicio `warehouse`** en las regiones:
   - `us-central1` (primaria)
   - `us-east1` (secundaria / respaldo)

2. **Se crearon NEGs (Network Endpoint Groups)** para cada región, apuntando al servicio de Cloud Run correspondiente.

3. **Se definió un backend service global**, que agrupa ambos NEGs y recibe las solicitudes del balanceador.

4. **Se configuró un health check HTTP**, que consulta el endpoint raíz (`/`) del servicio cada pocos segundos.

5. **Se implementó un HTTP Load Balancer global**, que enruta el tráfico entrante hacia la región más saludable y cercana.

---

## Comportamiento de Alta Disponibilidad

- **Normal operation**:  
  El tráfico se enruta principalmente hacia la región más cercana al usuario o con menor latencia (por ejemplo, `us-central1`).

- **Regional failure**:  
  Si `us-central1` deja de responder (por caída de zona, despliegue con error o timeout),  
  el **health check detecta la falla** y el **Load Balancer redirige automáticamente** todo el tráfico hacia `us-east1`.

- **Recovery**:  
  Una vez `us-central1` vuelve a responder correctamente, el balanceador vuelve a distribuir tráfico entre ambas regiones.

- **Sin intervención manual**:  
  Todo el proceso de failover y recuperación es automático. No se requiere redeploy ni cambios en DNS.

---

## Beneficios del Enfoque

Alta disponibilidad entre regiones (multi-AZ / multi-region failover)  
Balanceo de carga global administrado por Google Cloud  
Reducción del tiempo de inactividad por fallas regionales  
Escalabilidad independiente por región  
IP global estática para un único punto de acceso público  

---

<img width="2396" height="226" alt="image" src="https://github.com/user-attachments/assets/e58e5ca1-47b9-45b5-9c9b-770e60c2e3c8" />

<img width="2376" height="1184" alt="image" src="https://github.com/user-attachments/assets/74133269-c6b0-4332-8108-0f3a86ebb439" />



 🚀 Escalado Vertical del Módulo de Pedidos e Inventario
### Alta disponibilidad y procesamiento en picos de carga

## 🧩 ¿Qué se implementó?
Se habilitó **escalado vertical** en el servicio crítico responsable del procesamiento de pedidos e inventario.  
Cada instancia ahora opera con **2 vCPUs y 1 GiB de memoria**, permitiendo manejar más solicitudes simultáneas antes de requerir nuevas réplicas.


**Yo como cliente institucional**, cuando el sistema enfrenta **picos de demanda (400 pedidos/minuto)** y envío pedidos simultáneos, quiero que el módulo procese todas las solicitudes correctamente, manteniendo:

- Continuidad operativa
- Tiempos de respuesta estables
- Tolerancia a carga elevada
- Una disponibilidad mensual **≥ 99.95%**

 Esto implica un máximo de **21m 55s de indisponibilidad mensual**.

##  Configuración Aplicada
Para aumentar la capacidad de cómputo por instancia en Cloud Run se ejecutó:

```bash
gcloud run services update warehouse \
  --region=us-central1 \
  --cpu=2 \
  --memory=1Gi \
  --timeout=300
