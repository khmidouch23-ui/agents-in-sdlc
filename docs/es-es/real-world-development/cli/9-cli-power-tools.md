---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora los comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con ella. Estos comandos muestran funcionalidades avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Vamos a explorar algunos otros útiles.

En esta lección:

- usarás `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- usarás `/model` para conocer los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás comandos opcionales para el trabajo en paralelo, los worktrees y la delegación al agente en la nube.

## Escenario

Has completado el flujo principal de CLI. Ahora veremos algunas capacidades adicionales: gestión del contexto, cambio de modelos, uso compartido de sesiones y delegación opcional a [Copilot cloud agent][about-cloud-agent].

## Explora el contexto de Copilot CLI

Al trabajar en tareas mayores o más complejas, puedes alcanzar la ventana de contexto máxima del modelo. Copilot CLI compacta automáticamente la conversación cuando es necesario, y tú puedes inspeccionarla o compactarla con comandos de barra.

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede que no haya un cambio drástico si la conversación ya es pequeña.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea no relacionada y quieras una conversación nueva.

## Elige tu modelo

Los distintos modelos tienen fortalezas diferentes y los desarrolladores tienen preferencias distintas. Copilot CLI te permite listar y seleccionar el modelo que quieres usar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

Trabajar en equipo y compartir los aprendizajes ayuda a todos a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` en tu versión instalada.
2. Si quieres compartir esta sesión, elige el destino que mejor se adapte a tus necesidades, como `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones de sesiones pueden incluir solicitudes, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio ni de la conversación que tu equipo no haya previsto compartir.

## Opcional: escala el trabajo o delega

El taller principal está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree aislado de Git para una tarea independiente.
- `/delegate` puede enviar una tarea a Copilot cloud agent, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear worktrees adicionales o trabajo remoto. Antes de probarlos, inicia una tarea nueva con un alcance claro y revisa el resultado mediante tu flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y siguientes pasos

El uso de comandos de barra en Copilot CLI te permite configurarlo, compartir sesiones y ver qué ocurre entre bastidores. En esta lección:

- has usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- has usado `/model` para conocer los modelos disponibles.
- has aprendido cómo `/share` puede exportar o compartir una sesión.
- has explorado comandos opcionales para el trabajo en paralelo, los worktrees y la delegación al agente en la nube.

Hay más comandos de barra disponibles y más aspectos que explorar con Copilot CLI. Vamos a cerrar el recorrido [revisando lo que hemos aprendido][next-lesson] y algunas opciones para seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca de Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
