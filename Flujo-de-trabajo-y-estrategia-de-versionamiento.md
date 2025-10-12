# Flujo de trabajo y estrategia de versionamiento

## Propósito

Definir de forma clara cómo el equipo gestiona ramas, PRs, pruebas y liberaciones para backend, cliente web y cliente móvil, garantizando trazabilidad, estabilidad y entregas frecuentes.

## Ramas y roles

* **`main` (producción / liberación del cliente web)**: su actualización dispara el despliegue en Cloud. Debe permanecer estable y solo recibe cambios ya verificados.
* **`develop` (troncal / integración continua)**: concentra el desarrollo integrado y debe mantenerse siempre desplegable. Solo recibe cambios vía PR.
* **Ramas de trabajo** (derivadas de `develop`):

  * `feature/<ID-o-descripcion>`: funcionalidades nuevas.
  * `fix/<ID-o-descripcion>`: correcciones y ajustes.
  * `feat/<ID>`: empleada puntualmente para aportes significativos o iniciativas coordinadas (frecuente en frontend).
  * Opcional: `release/vX.Y.Z` para estabilización sin bloquear el desarrollo.
* **Hotfix (opcional para incidencias críticas)**: `hotfix/<…>` desde `main`, integrando primero en `main` y luego **retropropagando a `develop`**.

## Convenciones de commits

* Estilo **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`…
* Incluir el identificador cuando aplique: `tipo: [PFM2G2-###] descripción`.
* Commits atómicos y orientados a una sola intención técnica.

## Flujo de trabajo

1. **Planificación**: cada tarjeta (`PFM2G2-###`) con criterios de aceptación y definición de terminado.
2. **Creación de rama**: desde `develop`, p. ej. `feature/PFM2G2-XXX-descripcion-corta`; publicar temprano para colaborar.
3. **Desarrollo incremental**: realizar commits pequeños; añadir documentación relacionadas.
4. **Sincronización**: actualizar la rama con `develop` (rebase o merge acordado) antes del PR para minimizar conflictos.
5. **Validación local**: ejecutar pruebas backend/web/móvil y linters antes de hacer *push*.
6. **Pull Request hacia `develop`**: describir alcance, evidencia y pruebas; solicitar al menos una revisión; atender comentarios.
7. **Integración**: fusionar con **merge commit** (sin *squash*) para preservar historia y contexto.
8. **Promoción a producción**: cuando el incremento esté listo, **promover de `develop` a `main`** para liberar (despliegue automático del cliente web).
9. **Cierre**: mover la tarjeta a “Hecho” y **eliminar la rama remota** (salvo necesidades de auditoría).

## Automatización (CI/CD)

* **GitHub Actions** ejecuta suites por carpeta (`backend/`, `cliente_web/`, `cliente_movil/`) en cada *push* y PR:

  * Backend: pruebas con `pytest`.
  * Web: instalación con `pnpm`, lint, pruebas y *build*.
  * Móvil: validaciones de Expo/React Native y linters.
* Un PR solo puede integrarse con todas las ejecuciones en verde, a menos que se haya definido una tarea especifica para las pruebas de la funcionalidad.
* Validar CI en el commit seleccionado antes de promover a `main`.

## Estrategia de versionamiento

* **Adopción de SemVer (MAJOR.MINOR.PATCH)**:

  * **MAJOR**: cambios incompatibles.
  * **MINOR**: funcionalidades compatibles.
  * **PATCH**: correcciones y mejoras internas.
* **Etiquetas**:

  * Crear **etiquetas anotadas** `vX.Y.Z` sobre los *merge commits* que se desplieguen a producción (al promover a `main`).
* **Ramas de release** (opcionales):

  * `release/vX.Y.Z` desde `develop` para estabilización (solo pruebas, docs y *bugfixes*); al aprobar, etiquetar y fusionar de vuelta donde corresponda.
* **Hotfixes**:

  * Para incidencias críticas en producción: crear `hotfix/` desde la **última etiqueta en `main`**, corregir, fusionar en `main` y **retropropagar a `develop`**.
* **Changelog**:

  * Mantener `CHANGELOG.md` (o archivos por componente) alimentado desde PRs y *releases*.

## Buenas prácticas

* Mantener ramas cortas y sincronizadas con `develop`.
* Ejecutar localmente las mismas pruebas que la CI para evitar fallos en PR.
* Evitar mezclar *refactors* amplios con nuevas funcionalidades (usar ramas/PRs separados).

## Roles y responsabilidades

* **Líder técnico**: alinea con arquitectura, aprueba merges complejos y decide incrementos mayores de versión.
* **Desarrollo**: crea ramas, sigue convenciones, escribe pruebas y actualiza documentación.
* **QA**: monitorea pipelines, bloquea fusiones con checks fallidos; puede ayudar a corregirlas.
* **DevOps**: administra credenciales CI/CD y automatiza creación de *tags* y despliegues.

## Mejora continua

Revisar este documento al inicio de cada sprint; cualquier ajuste acordado debe reflejarse de inmediato y comunicarse al equipo.
