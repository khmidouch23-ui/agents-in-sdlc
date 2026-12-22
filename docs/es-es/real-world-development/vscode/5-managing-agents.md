---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, este trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo se realiza en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada edición. Puedes revisar las diferencias, aceptar o rechazar cambios y dirigir la conversación mediante solicitudes de seguimiento.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las ediciones propuestas;
- dirigirás al agente en mitad de la sesión para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad está implementando el modo de alto contraste. Mientras avanza el trabajo, el equipo de diseño ha solicitado también un modo claro para las personas que encuentran demasiado oscuro el tema predeterminado. En lugar de iniciar una conversación nueva, dirigirás la sesión existente.

## Supervisa el progreso de Copilot

La vista de Copilot Chat muestra cada paso del agente: archivos explorados, comandos ejecutados y ediciones propuestas.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras trabaja el agente, observa las llamadas a herramientas y las modificaciones.
3. Cuando se propone una edición:
    - selecciona **Conservar** para aceptar el cambio;
    - selecciona **Deshacer** para revertirlo y pedir al agente otro intento.
4. Abre el indicador **Archivos modificados** para ver el conjunto completo de archivos modificados.

> [!NOTE]
> Si una herramienta solicita permiso para ejecutar un comando, el agente se detendrá y mostrará un aviso **Permitir**. Aprueba solo los comandos con los que te sientas cómodo.

5. Espera a que el agente termine de implementar el modo de alto contraste.

## Dirige al agente para añadir el modo claro

Ahora puedes ampliar la conversación existente para añadir un control de modo claro.

1. Envía la siguiente petición de seguimiento:

    ```plaintext
    ¡Buen trabajo! Ahora añade un selector de modo claro junto al selector de alto contraste. El modo claro debe seguir el mismo patrón: conservarse mediante el almacenamiento local y estar disponible en la misma zona de la interfaz. El usuario debe poder habilitar el modo de alto contraste y el modo claro de forma independiente.
    ```

2. El agente retomará el trabajo, revisará los cambios realizados y propondrá las adiciones para el modo claro.
3. Revisa cada edición y usa **Conservar** o **Deshacer**.
4. Si el agente toma una dirección indeseada, seleccióna **Detener** y envía una aclaración.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de cero. Puedes pedir ajustes, corregir el enfoque o ampliar el alcance mediante solicitudes de seguimiento.

## Revisa el conjunto de cambios

Antes de confirmar el trabajo:

1. Abre la vista **Control de código fuente** en VS Code.
2. Revisa la lista completa de archivos modificados.
3. Abre varios archivos y analiza las diferencias. Confirma que se mantienen patrones de accesibilidad como atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel de control de código fuente.

## Resumen y siguientes pasos

Has usado el modo agente de Copilot Chat para supervisar y dirigir una sesión en curso: has revisado cada edición, aceptado o rechazado cambios y enviado solicitudes de seguimiento.

En esta lección has explorado:

- la supervisión del trabajo de un agente en tiempo real;
- la aceptación y el rechazo de ediciones individuales;
- la dirección de una sesión mediante solicitudes de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como una solicitud de incorporación de cambios.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
