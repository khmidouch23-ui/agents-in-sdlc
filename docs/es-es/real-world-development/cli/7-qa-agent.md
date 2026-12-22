---
title: "Lección 7 - Crea y usa un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has usado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás estas capacidades en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección:

- explorarás cómo funciona un agente personalizado con instrucciones, habilidades y herramientas MCP.
- crearás y revisarás un perfil reutilizable de control de calidad.
- seleccionarás el agente de control de calidad y revisarás sus resultados frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere una revisión uniforme de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento del navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar ese proceso de control de calidad y generar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. Para este taller, definirás un rol de control de calidad en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen funciones distintas. Las instrucciones del repositorio describen los estándares del equipo. La habilidad `quality-checks` empaqueta comprobaciones repetibles. Playwright MCP proporciona herramientas del navegador. El perfil de control de calidad indica a Copilot cómo usar estas capacidades para evaluar los requisitos y comunicar los resultados. No los sustituye ni requiere otra conversación.

## Crea el perfil de control de calidad

Antes de abrir la PR de la característica, pedirás a Copilot que cree un perfil reutilizable de control de calidad. El perfil definirá tanto las comprobaciones que realiza el control de calidad como los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado esté en el modo Interactivo.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Crea un agente personalizado llamado QA en .github/agents/qa.agent.md. Debe comprobar las funcionalidades frente a sus incidencias y los requisitos acordados, seguir las instrucciones del repositorio, ejecutar la habilidad quality-checks, usar Playwright MCP para verificar el comportamiento y añadir pruebas cuando falte cobertura.

   Haz que informe de cada requisito como aprobado, fallido o bloqueado, con evidencias que lo respalden. Debe pedir permiso antes de cambiar el código de implementación y no debe confirmar cambios ni abrir solicitudes de incorporación de cambios.

   Por ahora, limita la tarea a crear el perfil para que pueda revisarlo.
   ```

## Inspecciona el perfil

Antes de usar el nuevo agente, revisa su perfil para confirmar que Copilot ha reproducido el flujo de trabajo y los límites previstos de control de calidad. Esto evita que un agente incompleto o demasiado amplio cambie la característica cuando solo quieres comprobarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, pero incluirlo proporciona al agente un nombre visible claro.
3. Lee las instrucciones del perfil y confirma que el control de calidad comienza con los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y utiliza Playwright MCP.
4. Confirma que el control de calidad informa de las evidencias, solicita autorización antes de cambiar el código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si al perfil generado le falta alguna de estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta el control de calidad frente a la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y selecciona el control de calidad para que pueda usar la incidencia y las decisiones de planificación que ya están en el contexto.

1. Activa el agente con la siguiente petición:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, es posible que todavía no aparezca en la lista de agentes disponibles. Está disponible y el comando anterior lo activará.

2. Usa la siguiente petición para pedir al agente de control de calidad que revise la característica:

   ```plaintext
   Revisa la funcionalidad de filtrado frente a la incidencia y las decisiones de nuestro plan. ¿Está lista para una PR?
   ```

3. ¡El agente de control de calidad comienza a trabajar!
4. Lee el informe que proporciona cuando termina su trabajo.

## Resumen y siguientes pasos

Has añadido un rol especializado reutilizable al flujo de trabajo y has revisado su trabajo. En esta lección:

- has explorado cómo funciona un agente personalizado con instrucciones, habilidades y herramientas MCP.
- has creado y revisado un perfil reutilizable de control de calidad.
- has seleccionado el agente de control de calidad y has comparado sus resultados con la incidencia de filtrado.

Ya tienes listos para revisar la implementación, la actualización de la habilidad, el perfil de control de calidad, las pruebas y el informe de comprobación. A continuación, [reunirás todo en una PR de característica y usarás Agent Merge][next-lesson].

## Recursos

- [Crea agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
