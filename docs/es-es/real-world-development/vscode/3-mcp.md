---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la funcionalidad de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. En lugar de hacerlo manualmente, conectarás el **servidor MCP de Playwright** y permitirás a Copilot controlar un navegador real para probar la funcionalidad y publicar la rama.

En este ejercicio:

- aprenderás qué es el Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot;
- añadirás el servidor MCP de Playwright a tu entorno;
- pedirás a Copilot que lo use para probar manualmente el filtrado en un navegador;
- publicarás la rama y abrirás una solicitud de incorporación de cambios.

## ¿Qué es el Model Context Protocol (MCP)?

El modo agente adquiere mucha potencia cuando puede acceder a herramientas externas. El Model Context Protocol (MCP) permite a Copilot comunicarse con herramientas y servicios externos.

![Diagrama del funcionamiento interno del modo agente y su interacción con el contexto, el modelo de lenguaje y las herramientas aportadas por servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) ofrece a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Gracias a MCP, los agentes pueden acceder a información actualizada y realizar acciones en tu nombre.

Los servidores MCP representan conjuntos de herramientas y recursos a los que puede acceder el agente.

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: permite gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: proporciona automatización del navegador mediante Playwright.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica el editor y considera las implicaciones de seguridad antes de usar uno.

## Revisa la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en el entorno de VS Code.

1. Abre `.vscode/mcp.json`.
2. Deberías ver el servidor `github` ya configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Esta entrada utiliza el [servidor MCP remoto de GitHub][remote-github-mcp-server]. VS Code se conecta a él mediante HTTP y te pide autenticación la primera vez que Copilot usa sus herramientas.

## Añade el servidor MCP de Playwright

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador controlable.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Guarda el archivo.

Playwright es un servidor local: VS Code lo inicia mediante `npx @playwright/mcp@latest`. El indicador `--headless` ejecuta el navegador sin una ventana visible.

> [!NOTE]
> Tailspin Toys ya usa Playwright para las pruebas de extremo a extremo. Si falta un navegador, pide a Copilot que ejecute `npx playwright install chromium`.

## Inicia y confía en el servidor

VS Code inicia los servidores MCP a petición. La primera vez que Copilot necesita las herramientas de un servidor, VS Code lo inicia y solicita confirmación.

1. En `.vscode/mcp.json`, selecciona la acción **Start** situada sobre la entrada `playwright`.
2. Si VS Code pide confirmación para confiar en el servidor, revisa la configuración y confíalo.

## Prueba la funcionalidad de filtrado

Con el servidor conectado y la aplicación ejecutándose, pide a Copilot que pruebe el filtrado:

```text
Usando el servidor MCP de Playwright, abre un navegador en la aplicación que se ejecuta en http://localhost:4321 y verifica la nueva funcionalidad de filtrado de juegos:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Informa de lo que observes en cada paso y señala cualquier comportamiento que no sea el esperado.
```

Copilot abrirá un navegador mediante Playwright MCP, realizará los pasos y informará de los resultados. Compara el resumen con los criterios de aceptación de la incidencia.

> [!NOTE]
> La aplicación debe estar ejecutándose en `http://localhost:4321`. Si has detenido el servidor de desarrollo, inicia antes de enviar la petición.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publica la rama y crea una solicitud de incorporación de cambios

Ahora que has confirmado que la función funciona, puedes abrir una PR.

1. Abre el panel **Control de código fuente** en tu Codespace y revisa los cambios.
2. Prepara los cambios seleccionando el icono **+**.
3. Genera un mensaje de confirmación mediante el botón **Sparkle**.

   ![Captura del panel de control de código fuente](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publicar** para enviar la rama.

## Crea la solicitud de incorporación de cambios

Puedes crear una PR desde github.com, desde CLI o mediante Copilot.

1. Abre Copilot Chat y selecciona **Nueva conversación**.
2. Asegúrate de que **Agent** esté seleccionado.
3. Pide a Copilot que cree la PR:

   ```plaintext
   Busca en el repositorio la incidencia relacionada con el filtrado por categoría y editorial. Crea una nueva solicitud de incorporación de cambios desde la rama actual y asígnala a la incidencia correcta.
   ```

4. Permite a Copilot usar las herramientas necesarias y autenticarse en GitHub si se solicita.
5. Selecciona el enlace generado para revisar la PR, pero todavía no la combines.

## Resumen y siguientes pasos

En este ejercicio:

- has aprendido qué es MCP y cómo amplía Copilot;
- has añadido el servidor MCP de Playwright;
- has probado manualmente el filtrado en un navegador;
- has publicado la rama y abierto una PR.

A continuación, [crea un agente personalizado][next-lesson] para agilizar tareas específicas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué está en boca de todos][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro de MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
