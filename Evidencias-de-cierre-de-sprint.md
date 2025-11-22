## Burndown chart

A continuación se encuentra el burndown chart generado por Jira, en donde cerramos cada una de las historias propuestas para el Sprint 3:

<img width="1211" height="588" alt="image" src="https://github.com/user-attachments/assets/437d4526-71c3-4a48-9792-dc213fa298cc" />

<!--
<img width="1216" height="626" alt="image" src="https://github.com/user-attachments/assets/9ae12d6b-0385-44bd-8f4a-32e62f84521b" />
-->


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



# Retrospectiva Sprint 3

## Información general

**Equipo:** Proyecto Final MISO 202520 - G2  
**Sprint:** Sprint 3
**Fecha de Retrospectiva:** 19 de noviembre  

**Participantes:**
- Aaron — a.nievesj@uniandes.edu.co  
- Francisco — f.roblesl@uniandes.edu.co  
- Javier — j.estupinano@uniandes.edu.co  
- Nicolás — n.carvajalc@uniandes.edu.co  
- Miguel — ma.parrat@uniandes.edu.co  

---

## Resumen del sprint

El **Sprint 3** marcó la etapa final del proyecto, en el cual se centro casi exclusivamente en el desarrollo y cierre de las **HU's para la aplicación móvil**. El equipo logró integrar las vistas finales con el backend y estabilizar el producto para la entrega.

A diferencia de la fase anterior, el flujo de trabajo fue mucho más fluido gracias a la resolución previa de los conflictos de integración. Se logró tener un producto funcional sin deuda técnica y un cierre con mejor ritmo de trabajo.

---

## Objetivos cumplidos

### 1. Finalización de la aplicación móvil
Se completó el desarrollo de las funcionalidades restantes de la aplicación móvil. La integración con el backend fue exitosa, permitiendo flujos planeados para el sprint 3.

### 2. Estabilización y Pruebas
Se ejecutaron las pruebas unitarias y E2E planificadas, asegurando que la aplicación no solo funcionara en aislamiento, sino dentro del flujo completo del sistema. La estabilidad de la rama `main` se mantuvo alta.

### 3. Cumplimiento de la "Definition of Done" (DoD)
Todos los ítems del backlog seleccionados para este sprint fueron cerrados cumpliendo con los criterios de aceptación y calidad de código establecidos.

---

## Logros principales

- **Historias de usuario listas:** La aplicación móvil está terminada según el alcance del proyecto.
- **Integración Continua Exitosa:** El pipeline de CI/CD procesó las pruebas E2E sin los bloqueos experimentados en el Sprint 2.
- **Entrega a tiempo:** Se finalizó el desarrollo a tiempo, gracias a la esperiencia de anteriores sprints y mejor conocimiento de los lenguajes de programación.

---

## Lecciones aprendidas

1. **La inversión en automatización ahorra tiempo al final:** Haber arreglado el pipeline de pruebas en el sprint pasado nos permitió hacer *deployments* rápidos y seguros en este último sprint.

2. **Dividir para vencer:** La estrategia de realizar entregas parciales y pequeñas durante la semana fue efectiva para evitar conflictos de fusión (merge conflicts) grandes al final.

3. **Foco en la calidad sobre la cantidad:** Priorizar la estabilidad de las funcionalidades existentes sobre agregar nuevas características no planeadas aseguró un producto final robusto.

---

## Revisión de Compromisos (Sprint 2 → Sprint 3)

En este sprint final, se validó el cumplimiento de los compromisos adquiridos en la retrospectiva anterior:

* **Mejorar la comunicación asertiva:** - **Cumplido.** La comunicación en los canales de trabajo fue fluida y los bloqueos se resolvieron rápidamente.
* **Integrar las pruebas E2E de forma controlada:** - **Cumplido.** Las pruebas se integraron en el pipeline y sirvieron como red de seguridad para los cambios en la app móvil.
* **Planificar entregas parciales:** - **Cumplido.** Se realizaron *merges* constantes durante la semana, evitando la acumulación de trabajo para el ultimo momento.
* **Mantener el ritmo en la app móvil:** - **Cumplido.** Se finalizó el desarrollo móvil con las HU's que se habian planeado.

---

## Cierre del Proyecto

Al ser este el último sprint, no se generan nuevos compromisos de desarrollo. El equipo da por finalizado el ciclo de construcción del proyecto.

**Estado final:** Proyecto completado y listo para demo.
