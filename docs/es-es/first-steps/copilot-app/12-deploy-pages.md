---
title: "Lección 12 - Implementa el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de cambios y comprobar el sitio publicado de Space Quiz."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da a Space Quiz una dirección pública mediante su despliegue con GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar la implementación, pero tú seguirás siendo responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección, aprenderás a:

- solicitar a Copilot que configure un despliegue de GitHub Pages.
- revisar el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarla.
- seguir el despliegue y comprobar el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hace disponible desde una URL pública sin añadir un servidor ni una dependencia de entorno de ejecución.

## Pide a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta petición. Con **Aprobar todo**, no esperes otro aviso de confirmación.

En la sesión de la aplicación Copilot de `space-quiz`, envía esta petición:

```plaintext
Prepara un despliegue de GitHub Pages para este repositorio. Crea un flujo de trabajo de GitHub Actions que compile el sitio si es necesario y lo despliegue en GitHub Pages después de que los cambios lleguen a la rama predeterminada. Si aún no existe, añade un README que describa la aplicación y explique cómo ejecutarla localmente. Crea una solicitud de incorporación de cambios con estos cambios e informa de su enlace y de cualquier configuración o permiso de Pages necesario. No hagas la combinación, no habilites la combinación automática, no cambies la configuración de Pages y no despliegues. Detente y espera mi revisión.
```

## Revisa el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación y despliegue del flujo de trabajo, los activadores y los permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada y no desde una solicitud de incorporación de cambios sin combinar.
4. Solicita las correcciones necesarias y revisa la diferencia actualizada. Espera a que superen las comprobaciones requeridas antes de autorizar la combinación.

## Autoriza la combinación y el despliegue

> [!WARNING]
> La siguiente petición autoriza al agente a combinar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la solicitud de incorporación de cambios. La configuración de aprobaciones puede permitir estas acciones sin otro aviso de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que has revisado y, después, envía esta petición independiente:

```plaintext
He revisado la solicitud de incorporación de cambios <PR_NUMBER> de este repositorio y autorizo su combinación y despliegue. Habilita GitHub Pages con GitHub Actions, combina esa solicitud solo después de que superen las comprobaciones necesarias y supervisa el despliegue hasta que termine correctamente. Informa de la URL final del sitio publicado. Si no tienes permiso para habilitar Pages o combinar cambios, indícame exactamente qué debo aprobar o hacer; no informes de éxito hasta que el sitio esté publicado.
```

![Diagrama de tres etapas: una solicitud de incorporación de cambios de space-quiz combinada; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz activo en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que se complete correctamente.
2. Abre la URL indicada y confirma que Space Quiz se carga.

Si el agente no puede activar Pages ni combinar la solicitud de incorporación de cambios, sigue las instrucciones específicas que te proporcione. No consideres completa la tarea hasta que el despliegue se haya realizado correctamente y el sitio activo se haya cargado.

## Resumen y siguientes pasos

Tu Space Quiz ya está disponible como sitio activo y has comprobado el despliegue en lugar de confiar en el informe del agente. Continúa con la [Lección 13: Revisión y siguientes pasos][next-lesson].

[next-lesson]: ../13-review/
