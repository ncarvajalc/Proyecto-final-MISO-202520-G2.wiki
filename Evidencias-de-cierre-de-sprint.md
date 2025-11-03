## Burndown chart

A continuación se encuentra el burndown chart generado por Jira, en donde cerramos cada una de las historias propuestas para el Sprint 2:

<img width="1216" height="626" alt="image" src="https://github.com/user-attachments/assets/9ae12d6b-0385-44bd-8f4a-32e62f84521b" />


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



# Retrospectiva Sprint 2

## Información general

**Equipo:** Proyecto Final MISO 202520 - G2  
**Sprint:** Sprint 2  
**Fecha de Retrospectiva:** 2 de noviembre  

**Participantes:**  
- Aaron — a.nievesj@uniandes.edu.co  
- Francisco — f.roblesl@uniandes.edu.co  
- Javier — j.estupinano@uniandes.edu.co  
- Nicolás — n.carvajalc@uniandes.edu.co  
- Miguel — ma.parrat@uniandes.edu.co  

---

## Resumen del sprint

Durante el **Sprint 2**, el equipo logró un avance significativo en el desarrollo de la **aplicación móvil**, consolidando gran parte de las funcionalidades planificadas para esta fase.  
Aunque el progreso fue notable, se presentaron algunos **retos técnicos y de coordinación**, especialmente relacionados con la integración de las pruebas **end-to-end (E2E)** dentro del flujo de trabajo de **feature branches**.

---

## Objetivos cumplidos

### 1. Avance en la aplicación móvil
Se completó un progreso sustancial en la aplicación móvil, incluyendo la implementación de funcionalidades clave, mejoras en la interfaz y la integración con el backend.  
Esto permitió contar con una versión funcional que refleja una parte importante del producto final.

### 2. Integración de pruebas E2E
Se inició la integración de pruebas E2E para garantizar la calidad del flujo completo de usuario.  
Aunque se presentaron conflictos durante la integración en la rama principal, se logró identificar las causas y definir un proceso de resolución.

### 3. Gestión de backlog y seguimiento del sprint
Se mantuvo un seguimiento continuo de las tareas y se ajustaron las prioridades según las dependencias y bloqueos detectados, lo que permitió mantener el foco en las historias de mayor valor.

### 4. Colaboración y soporte entre equipos
El equipo trabajó de manera colaborativa en la resolución de problemas técnicos, compartiendo conocimiento y ayudando a destrabar dependencias críticas.

---

## Logros principales

- Implementación de gran parte de la lógica y vistas principales en la aplicación móvil.  
- Primeras pruebas E2E en entorno controlado.  
- Integración parcial de la automatización de pruebas en el pipeline de CI/CD.  
- Mejor coordinación en la gestión del backlog y asignación de tareas.  

---

## Lecciones aprendidas

1. **La integración continua de pruebas E2E requiere planeación temprana:**  
   Los conflictos en la rama de integración mostraron la necesidad de coordinar con antelación los cambios y dependencias entre los componentes móvil y backend.  

2. **La comunicación asertiva evita cuellos de botella:**  
   Mejorar la comunicación, especialmente al reportar bloqueos o avances, ayuda a reducir tiempos de espera y evita trabajo duplicado.  

3. **No dejar los entregables para el último día:**  
   Concentrar los esfuerzos finales en los últimos días genera presión innecesaria y reduce el margen para pruebas y validaciones.  

---

## Compromisos para el Sprint 3

Como equipo, nos comprometemos a:

- Mejorar la **comunicación asertiva** en los dailies y canales de trabajo.  
- Integrar las **pruebas E2E** de forma controlada y validada dentro del pipeline.  
- Planificar entregas parciales para evitar acumulación de trabajo en los últimos días del sprint.  
- Mantener el ritmo de avance en la aplicación móvil, priorizando estabilidad y calidad del código.  

---

## Próxima retrospectiva

**Fecha:** 16 de noviembre  
**Responsable de facilitación:** Nicolás Carvajal  
