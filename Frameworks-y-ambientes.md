# Definición de Frameworks y Ambientes

Como parte de la planificación del proyecto y de los requisitos identificados en las fuentes, el equipo ha definido los siguientes frameworks y ambientes de trabajo:

---

## Backend
- **Framework seleccionado:** **FastAPI**  
- **Justificación:**  
  - Destaca por su **facilidad y rapidez** para generar valor.  
  

---

## Móvil
- **Framework seleccionado:** **React Native**  
- **Justificación:**  
  - Más flexible que otros frameworks.  
  - Permite escribir una aplicación **una sola vez** y tenerla lista para múltiples plataformas, reduciendo tiempos de desarrollo.  
  - React Native, al ser **cross-platform native**, compila directamente a código nativo.  

---

## Web
- **Framework seleccionado:** **React**  
- **Justificación:**  
  - Basado en la **experticia del equipo** en este framework.  

---

## Despliegues y Ambientes de Operación
- **Plataforma:** **Contenedores** y **herramientas nativas en Google Cloud Platform (GCP)**.  
- **Requerimientos técnicos:**  
  - **Cache**, **almacenamiento de blobs/files** y **base de datos Postgres**.  
- **Visión de arquitectura:**  
  - Incluirá un **diagrama de despliegue** para representar la solución.  
- **Políticas y capacidades:**  
  - **Alta disponibilidad (7x24x365)**.  
  - **Escalabilidad automática** para soportar picos de carga (autoescalado horizontal).  
  - Base de datos con soporte.


---

## Suite de Pruebas
La estrategia de pruebas contempla el uso de las siguientes herramientas:  

- **Automatización:** [Cypress](https://www.cypress.io/)  
- **Rendimiento:** [Apache JMeter](https://jmeter.apache.org/)  
- **Seguridad:** [OWASP ZAP](https://www.zaproxy.org/)  


**Ejemplo de criterio de seguridad:**  
- Protección de datos sensibles mediante **cifrado**.  
- Respuesta a alertas de operaciones sospechosas en menos de **2 segundos**.  


