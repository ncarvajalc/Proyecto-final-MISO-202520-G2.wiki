# Reunión de sincronización, 7 de Agosto de 2025

**Fecha:** 7 de agosto de 2025

**Participantes:** Equipo de desarrollo del proyecto

**Objetivo:** Sincronizar avances y próximos entregables, alinear capacidades técnicas y cerrar lineamientos de trabajo para la entrega actual.

## Contexto y alcance

* **Sponsor/cliente:** **Medi-Supply**.
* **Problema:** baja integración y visibilidad de la cadena de suministro (compras, ventas, logística), información no disponible en tiempo real, pérdidas por vencimiento y procesos manuales.
* **Solución propuesta:** plataforma **web + móvil** para gestión integral: proveedores y catálogo, gestión comercial, clientes institucionales, pedidos y entregas, rutas/logística y registro de visitas.

## Estado del trabajo

* **Acta de constitución:** un miembro presentó avances; se definieron **problema**, **patrocinador (Medi-Supply)** y **cronograma inicial de 16 semanas**. El documento sigue en elaboración y **se compartirá con el equipo al finalizarlo**.
* **Historias de usuario:** otro miembro trabajó **localmente** en su elaboración; aún **no se han compartido** con el equipo.

## Cambio de requisitos y decisión

* La rúbrica de la próxima entrega **cambió**: ya **no** se piden historias detalladas, sino **épicas y features**.
* **Acuerdo del equipo:**

  * **Adaptar** el trabajo existente agrupando las historias ya creadas dentro de **features**.
  * **Conservar** las historias detalladas en un documento interno para fases posteriores (anticipar tareas y optimizar tiempo).

## Decisiones de trabajo

* **Entregable:** trabajar con **épicas y features**; las historias quedan como insumo interno.
* **Formato de especificación:** **rol–acción–valor** + **criterios de aceptación** (al menos a nivel de feature).
* **Atributos de calidad prioritarios:**

  * **Rendimiento:** consultas críticas **< 2 s**; registro de consultas **< 1 s** (con condiciones de carga explícitas).
  * **Escalabilidad/Capacidad:** **≥100 usuarios concurrentes por país**; picos **≥400 transacciones/min**.
  * **Disponibilidad:** **24×7** para el canal cliente.
  * **Seguridad y cumplimiento:** **MFA**, **cifrado de datos sensibles**, **auditoría** y cumplimiento normativo aplicable.
* **Herramientas:** **repositorio y tablero en GitHub Projects** por simplicidad (se migrará si la cátedra exige otra).
* **Uso de IA generativa:** apoyo con **ChatGPT**; se documentará en anexo de “uso de IA”.

## Capacidades del equipo (fortalezas y áreas a reforzar)

* **Fortalezas:**

  * **Backend:** Python (**FastAPI**), TypeScript (**NestJS**), **PHP**, **C# .NET**.
  * **Bases de datos:** experiencia en **relacionales y no relacionales**.
  * **DevOps:** prácticas para facilitar **CI/CD** e integración/despliegue continuo.
  * **Móvil:** **Kotlin**, **Flutter** y herramientas basadas en **JavaScript**.
  * **Web:** experiencia con **Angular**.
* **Áreas de mejora:**

  * **Cloud:** reforzar experiencia en **GCP/AWS/Azure** para parte del equipo.
  * **Frontend:** no es la fortaleza principal del equipo.

## Épicas iniciales (base de trabajo)

1. Gestión de proveedores y catálogo de productos.
2. Gestión comercial (vendedores y planes de venta).
3. Gestión de clientes institucionales.
4. Gestión de pedidos y entregas.
5. Rutas y logística.
6. Registro y seguimiento de visitas.
7. Canal móvil para clientes (autogestión, consultas y autorizaciones).

## Riesgos, dependencias y escalaciones

* **Cambios de rúbrica** → posible retrabajo; mitigación: revisión frecuente del aula/foros.
* **Definiciones ambiguas** (p. ej., “consulta crítica” y supuestos de carga) → acordar umbrales y condiciones medibles.
* **Infraestructura y créditos cloud/tokens** aún por confirmar; dependencia de lineamientos del curso para elegir nube y repo oficial.
* **Herramientas múltiples** (GitHub/Jira) → se centraliza en GitHub hasta nuevo aviso.
* **Punto a escalar:** **consultar a profesores** sobre soporte en la nube (**GCP/AWS/Azure**) y si **la universidad otorgará créditos**; de no ser así, el equipo deberá **asumir costos**. Esta definición es **crítica** para presupuesto y elección de plataforma.

## Decisiones pendientes

* **Stack tecnológico final** (dependerá de requisitos y de la nube seleccionada).
* **Plataforma cloud** (**GCP**, **AWS** o **Azure**).

## Próximos pasos (esta semana)

* **Acta de constitución:** completar objetivos, alcance (incl. exclusiones), supuestos, riesgos y atributos de calidad; **compartir versión final con el equipo**.
* **Backlog:** detallar **épicas y features** con rol–acción–valor y criterios de aceptación; **cargar en GitHub** y **asignar responsables**; **subir y socializar** las historias trabajadas localmente.
* **Coordinación con profesores:** confirmar **proveedor cloud** permitido, **créditos** y si habrá **repo oficial**; validar requisitos del **video**.
* **Repositorio y wiki:** crear/invitar a todo el equipo; publicar **minuta** y documentos base.
* **Video de la entrega:** **grabar el sábado** con el equipo completo (horario por definir).

**Resultado esperado para la próxima sesión:** acta cerrada al 100%, **épicas/features en tablero con criterios**, decisiones de **nube/stack** encaminadas, y video **planificado/grabado**.
