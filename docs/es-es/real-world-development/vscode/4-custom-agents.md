---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos del flujo de desarrollo. Al definir agentes mediante archivos Markdown en `.github/agents`, puedes proporcionar a Copilot instrucciones enfocadas, buenas prácticas, patrones de código y conocimientos específicos del dominio.

Los agentes personalizados se definen mediante archivos Markdown en `.github/agents` o de forma global en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos `name` y `description`, seguido de una petición Markdown que define el comportamiento del agente.

### Agentes personalizados frente a habilidades de agente

Los agentes personalizados son trabajadores especializados y las habilidades son herramientas reutilizables. Los agentes pueden orquestar habilidades y otros agentes. En este laboratorio, el agente de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Debes probarlo e iterar para encontrar lo que funciona mejor.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todas las personas. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- usarás ese agente en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

1. Vuelve a tu Codespace y crea una rama nueva a partir de `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Observa el frontmatter YAML con `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

4. Revisa las responsabilidades principales, las buenas prácticas de accesibilidad, los ejemplos de HTML, CSS y JavaScript y los problemas frecuentes.

## Usa el agente personalizado en Copilot Chat

VS Code muestra todos los agentes definidos en `.github/agents` en el menú de agentes del panel de Copilot Chat.

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel y selecciona **Nueva conversación**.

1. Selecciona **Agent** en el menú de agentes.

   ![Captura del selector de agentes del panel de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Accessibility agent** en la lista.
3. Envía la siguiente petición:

    ```plaintext
    Añade al sitio un modo de alto contraste. Debe haber un selector de alto contraste que el usuario pueda activar y la configuración debe conservarse al actualizar la página mediante el almacenamiento local del explorador.
    ```

4. Copilot explorará el código, propondrá cambios y los aplicará a los archivos.
5. Revisa cada edición y el indicador **Archivos modificados**.

> [!NOTE]
> Este proceso puede tardar varios minutos. Copilot puede editar componentes Astro, estilos y pruebas relacionadas.

## Resumen y siguientes pasos

Esta lección ha explorado los agentes personalizados de GitHub Copilot. Estos agentes permiten convertir la experiencia y los estándares del equipo en asistentes reutilizables.

En este ejercicio has:

- revisado un agente personalizado de accesibilidad;
- usado ese agente en Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson] y añadirás un modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Creación de agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

---

| [← Lección anterior: Prueba con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
