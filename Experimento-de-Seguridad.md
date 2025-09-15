# Resultados del Experimento de Seguridad MediSupply

Vídeo explicativo: [https://youtu.be/cGBVZPY1Rxs](https://youtu.be/cGBVZPY1Rxs)

Repositorio de código: [https://github.com/aanieves/mediSupply-security-experiment](https://github.com/aanieves/mediSupply-security-experiment)

## Objetivo e Hipótesis

El experimento, denominado **"Alerta de ataques a través de autorización mediante la táctica de sistema de control de accesos"**, tuvo como objetivo evaluar si la arquitectura de microservicios implementada podía detectar un acceso no autorizado y generar una alerta para el administrador en **menos de 2 segundos**.

La hipótesis planteaba que, ante una consulta de un usuario no autorizado, la combinación de un control de acceso y un módulo de **Seguridad y Auditoría** con notificación asíncrona generaría dicha alerta dentro del umbral de tiempo establecido, validando así el requisito **ASR-12**.

---

## Ejecución de Pruebas

Para la validación, se instalaron las dependencias de desarrollo y se ejecutaron **19 pruebas automáticas** (unitarias e integrales) utilizando `pytest`. Todas las pruebas pasaron exitosamente.

Las pruebas cubrieron de manera exhaustiva los siguientes escenarios:

* Emisión y validación de tokens JWT.
* Accesos autorizados y no autorizados en el servicio de Seguridad y Auditoría.
* Casos específicos de acceso sin token, con token inválido o con un token perteneciente a otro usuario.
* Registro de alertas y cálculo de latencia en el servicio de alertas.

---

## Análisis de resultados

Los resultados confirmaron que el sistema se comportó como se esperaba. Los intentos de acceso no autorizados recibieron correctamente las respuestas HTTP **401 (No autorizado)** y **403 (Prohibido)**, y simultáneamente dispararon una alerta que fue registrada por el servicio correspondiente.

El servicio de alertas acumuló las latencias de envío y expuso métricas de conteo y percentiles. Se observó que los tiempos de notificación se midieron en milisegundos, con una diferencia de aproximadamente **1 segundo** entre la detección del acceso y la recepción de la alerta, manteniéndose siempre muy por debajo del umbral de 2 segundos en el entorno de prueba.

---

## Conclusión

Dado que todos los escenarios de acceso no autorizado fueron detectados y la latencia en la generación de alertas fue consistentemente inferior al límite de 2 segundos, **la hipótesis del experimento se considera validada**.

Los resultados confirman que la táctica de seguridad, basada en control de accesos y el módulo de alertas, es eficaz y cumple con el comportamiento esperado, garantizando notificaciones rápidas ante posibles amenazas.
