---
title: "Lección 8 - Crea y combina la PR de la característica"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas juntas; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Tu implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas están guardados en una rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Tú combinaste por tu cuenta la solicitud de incorporación de cambios (PR) de las valoraciones con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la característica, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de control de calidad en varias PR. Para simplificar el taller, has mantenido el flujo completo de filtrado y calidad en una sola conversación y rama, y todo ese trabajo se incorpora a esta PR.

En esta lección:

- conocerás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- revisarás el cambio completo de la característica y las evidencias de comprobación.
- crearás la PR de filtrado.
- activarás Agent Merge solo después de la revisión y confirmarás que se combina la PR.

## Escenario

A lo largo del flujo de trabajo de filtrado has usado Copilot para planificar, implementar y comprobar una característica. Tailspin Toys quiere automatizar el trabajo restante de la PR sin dejar de mantener la autorización de combinación bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Cuando lo activas, Copilot trabaja para resolver lo que impide la PR: corrige las comprobaciones de integración continua (CI) que fallen, responde a los comentarios de revisión y vuelve a aplicar el rebase cuando sea necesario. Después activa la combinación automática de GitHub cuando el repositorio lo permite.

Hasta este punto has seleccionado tú mismo **Combinar solicitud de incorporación de cambios**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de activar Agent Merge.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo conjuntamente, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo finalice correctamente, realizará la combinación.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protecciones de rama, colas de combinación, configuraciones del repositorio ni permisos ausentes. Si queda bloqueado, lee el motivo indicado y completa manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, como la generación de código, las pruebas y la comprobación del código, y ahora el proceso de solicitudes de incorporación de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- revisado el cambio completo de la característica y las evidencias de comprobación.
- creado la PR de filtrado.
- activado Agent Merge solo después de la revisión y confirmado que se combinó la PR.

A continuación, [explorarás más comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestiona solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
