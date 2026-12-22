---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente en la nube de Copilot que asumiera tres tareas separadas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para funcionar de forma asincrónica y autónoma, supervisar esas tareas sigue siendo importante.

Dispones de numerosas herramientas para gestionar las tareas asignadas al agente en la nube, incluida la [página de agentes][agents-page] de GitHub.com. Desde esta Mission Control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso dirigir una sesión en curso para orientarla.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- dirigirás una sesión activa para solicitar funcionalidades adicionales.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo ha considerado conveniente añadir también un modo claro. Como ya se está trabajando en actualizar el estilo del sitio y añadir controles de alternancia, parece lógico incluir esta funcionalidad. Quieres dirigir el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas del agente en la nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente en la nube de Copilot.

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas en el panel principal y en el panel izquierdo. Deberías ver las tareas que has asignado, entre ellas:
    - actualizar la documentación del código;
    - generar API para modificar juegos;
    - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las operaciones realizadas por Copilot, que pueden incluir:
    - activar el código del repositorio;
    - crear el entorno de Copilot;
    - configurar servidores MCP;
    - ejecutar los distintos pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. Observa también el panel de solicitudes de incorporación de cambios de la parte derecha, que permite ver la PR y los archivos modificados para supervisar el trabajo.

## Dirige el agente en la nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en Mission Control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y empezado el trabajo.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade la siguiente petición:

    ```plaintext
    Mientras trabajamos en el modo de alto contraste, añadamos también un modo claro. También debe haber un selector para que los usuarios puedan elegir el modo de visualización que prefieran.
    ```

    ![Captura de la tarea del agente en la nube con el cuadro de diálogo de dirección resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la petición.
5. Observa cómo Copilot reconoce la solicitud y la incorpora a su flujo.

## Deja que Copilot haga su trabajo

Como antes, Copilot comenzará a trabajar en la tarea actualizada. Incorporará la nueva petición a su flujo después de completar el paso concreto que estuviera realizando cuando enviaste el mensaje.

Como antes, este proceso tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo aprendido hasta ahora.

## Resumen y siguientes pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro para supervisar y orientar las tareas del agente en la nube de GitHub Copilot. Desde esta Mission Control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o aportar orientación adicional.

Has explorado estos conceptos:

- revisar Mission Control y la página de agentes para supervisar las tareas del agente en la nube;
- redirigir una sesión activa para solicitar funcionalidad adicional.

Ahora que Copilot está completando el trabajo de las funciones de accesibilidad, puedes pasar a [iterar sobre las solicitudes de incorporación de cambios que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
