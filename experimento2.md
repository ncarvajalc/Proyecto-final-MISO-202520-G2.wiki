# Construcción y Ejecución del Experimento
- Repositorio experimento : https://github.com/maparrat/mediSupply-disponibility-experiment-
- Video experimento:https://youtu.be/TjM7GLKGS5I
## 1. Construcción de la Imagen

Se creó una aplicación FastAPI simple con un endpoint `/` y un health check `/health`.  
La imagen se construyó y publicó en Google Container Registry:

```bash
cd fastapi-app
docker buildx build --platform linux/amd64 -t gcr.io/$PROJECT_ID/fastapi-experiment:v1 . --push
```

## 2. Creación de Templates e Instance Groups

Se definieron dos plantillas de VM con contenedor:

### Healthy:
```bash
gcloud compute instance-templates create-with-container fastapi-template-healthy \
  --machine-type=e2-micro \
  --image-family=cos-stable --image-project=cos-cloud \
  --tags=http-server \
  --container-image=gcr.io/$PROJECT_ID/fastapi-experiment:v1 \
  --container-env=SIMULATE_ERROR=false
```

### Faulty:
```bash
gcloud compute instance-templates create-with-container fastapi-template-faulty \
  --machine-type=e2-micro \
  --image-family=cos-stable --image-project=cos-cloud \
  --tags=http-server \
  --container-image=gcr.io/$PROJECT_ID/fastapi-experiment:v1 \
  --container-env=SIMULATE_ERROR=true
```

### Creación de los MIGs:
```bash
gcloud compute instance-groups managed create mg-fastapi-healthy \
  --base-instance-name=fastapi-healthy \
  --template=fastapi-template-healthy \
  --size=1 --zone=us-central1-a

gcloud compute instance-groups managed create mg-fastapi-faulty \
  --base-instance-name=fastapi-faulty \
  --template=fastapi-template-faulty \
  --size=1 --zone=us-central1-a
```

## 3. Configuración del Load Balancer

- Se definió un health check en `/health` puerto 8080
- Se creó un backend service global y se añadieron los dos MIGs
- Se configuró un URL map y forwarding rule con IP estática

## 4. Prueba del Experimento

### Requests con curl:
```bash
LB_IP=$(gcloud compute addresses describe lb-ip --global --format="get(address)")
curl http://$LB_IP/
curl http://$LB_IP/health
```

**Resultado:** El LB devolvió respuestas 200 desde el backend healthy.

## 5. Validación con JMeter

Se creó un plan de prueba con 50 usuarios concurrentes durante 2 minutos contra `/` y `/health`.

### Resultados:
- **Throughput:** ~200 req/s
- **Latencia media:** ~100 ms
- **Errores:** ~0.2% (debido a checks iniciales)

## Conclusión

El experimento demuestra que el Load Balancer de GCP redirige automáticamente tráfico a instancias sanas, logrando alta disponibilidad.