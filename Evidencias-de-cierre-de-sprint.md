## Burndown chart

A continuación se encuentra el burndown chart generado por Jira, en donde cerramos cada una de las historias propuestas para el Sprint 2:

https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/pull/148

## Velocity chart, Value chart y Releaseburndown chart

Estos gráficos que no son generados por Jira se generan mediante un script automatizado. Los resultados de la ejecución del script se encuentran a continuación:

https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/blob/develop/scripts-entregas/CHARTS.md

## Codecoverage chart

### Front (Web)

<img width="773" height="425" alt="image" src="https://github.com/user-attachments/assets/636e7bba-1e7f-484f-990a-8354518f0da6" />

### Backend (PurchasesAndSuppliers)

<img width="577" height="781" alt="image" src="https://github.com/user-attachments/assets/3f721296-f475-4f14-903c-5b2aaf5a22c4" />

### Backend (SalesForce)

<img width="582" height="744" alt="image" src="https://github.com/user-attachments/assets/1e7806c5-4196-45e3-b247-b86ada478395" />

### Backend (Tracking)

<img width="549" height="851" alt="image" src="https://github.com/user-attachments/assets/43de0961-3ad1-4a7a-8d34-ba4aff08083f" />

### Backend (Warehouse)

<img width="541" height="827" alt="image" src="https://github.com/user-attachments/assets/035d6cea-bd64-467c-8e9e-f8dfa1702805" />


### E2E

De estos se puede ver el detalle del reporte en los artefactos de los runs de github actions. A continuación una imagen del reporte generado por Playwright:

<img width="1022" height="671" alt="image" src="https://github.com/user-attachments/assets/baa4dd80-e1f5-4cdb-83a2-d3835689456f" />



## Retrospectiva Sprint 2

### Información general

**Equipo:** Proyecto Final MISO 202520 - G2  
**Sprint:** Sprint 1  
**Fecha de Retrospectiva:** 19 octubre
**Participantes:** 
* Aaron [a.nievesj@uniandes.edu.co](mailto:a.nievesj@uniandes.edu.co) 
* Francisco [f.roblesl@uniandes.edu.co](mailto:f.roblesl@uniandes.edu.co)
* Javier [j.estupinano@uniandes.edu.co](mailto:j.estupinano@uniandes.edu.co) 
* Nicolás [n.carvajalc@uniandes.edu.co](mailto:n.carvajalc@uniandes.edu.co) 
* Miguel [ma.parrat@uniandes.edu.co](mailto:Ma.parrat@uniandes.edu.co)

---

### Resumen del sprint

#### Objetivos cumplidos

Durante el Sprint 1, el equipo logró avances significativos en la implementación de la infraestructura base del proyecto, estableciendo las bases para el desarrollo continuo de la aplicación.



---

### Logros principales

#### 1. Parametrización de CI/CD

Se implementó exitosamente la integración y despliegue continuo para el proyecto, estableciendo una base sólida para la automatización de pruebas y despliegues.

**Video explicativo:** https://youtu.be/rTlmC8QOUfE?si=pP_eEBg0FrO5Kgfu

**Características implementadas:**
- Pipeline de integración continua en GitHub Actions
- Ejecución automatizada de pruebas unitarias
- Ejecución automatizada de pruebas funcionales
- Ejecución automatizada de pruebas de integración
- Estrategia de despliegue en la nube definida

**Ejemplo de pipeline:** https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/actions/workflows/backend-tests.yml

#### 2. Gestión del Sprint Backlog

Se mantuvo una gestión ordenada y transparente del Sprint Backlog con asignaciones claras por integrante.

**Sprint Backlog:** https://proyecto-final-miso-202520-g2.atlassian.net/jira/software/c/projects/PFM2G2/boards/2/backlog

#### 3. Control de versiones

Se estableció un flujo de trabajo robusto con commits y pull requests bien documentados.

**Enlaces:**
- **Pull Requests:** https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/issues?q=is:pr
- **Commits:** https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/commits/develop/

#### 4. Revisión de código (Peer Review)

Se implementó un proceso efectivo de revisión por pares, donde todos los PRs fueron comentados y aprobados por los demás integrantes del equipo.

**Ejemplo de peer review:** https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/pull/69

#### 5. Revisión automática de código

Se incorporó la generación automática de reportes de revisión de código para ambos proyectos (frontend y backend).

**PR de implementación:** https://github.com/ncarvajalc/Proyecto-final-MISO-202520-G2/pull/86

#### 6. Estrategia de ambientes

Se definieron e implementaron múltiples ambientes:
- **Desarrollo:** Para pruebas y desarrollo activo
- **Pruebas:** Para validación de funcionalidades
- **Producción:** Para el ambiente definitivo

---




### Lecciones aprendidas

1. **La sincronización temprana previene retrabajo:** Es crucial definir contratos e interfaces antes de comenzar implementaciones paralelas en microservicios.

2. **La automatización desde el inicio es valiosa:** Tener CI/CD implementado desde el Sprint 1 nos ha permitido detectar problemas tempranamente y mantener la calidad del código.

3. **El peer review mejora la calidad:** La revisión por pares no solo mejora el código, sino que también facilita la transferencia de conocimiento entre el equipo.

4. **La comunicación es clave en arquitecturas distribuidas:** Trabajar con microservicios requiere una comunicación más intensa y estructurada que aplicaciones monolíticas.

---

### Compromisos para el Sprint 2

Como equipo, nos comprometemos a:

1. Implementar al menos 3 de las acciones de mejora propuestas
2. Realizar sesiones de diseño técnico para historias que involucren múltiples microservicios
3. Documentar contratos de API antes de comenzar la implementación
4. Mejorar la comunicación en los daily standups enfocándonos en dependencias e integraciones
5. Reducir el retrabajo relacionado con sincronización

---



### Próxima retrospectiva

**Fecha:** 2 de noviembre
**Responsable de facilitación:** Miguel Parra

---



