---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisión del trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidades. Pediste a Copilot que añadiera documentación al código, construyera una función de juegos relacionados para que el equipo de diseño pudiera iterar sobre ella e implementara funciones de accesibilidad como los modos de alto contraste y claro. Vamos a explorar los cambios de código y, si es necesario, proporcionar comentarios a Copilot para mejorar su trabajo.

### Escenario

Como hemos señalado varias veces, los fundamentos del diseño de software y de DevOps no cambian con la incorporación de IA generativa. Siempre debemos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con esa idea, vamos a revisar las propuestas de GitHub Copilot para crear documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente en la nube de GitHub Copilot

Como el agente en la nube de Copilot realiza sus tareas de forma asincrónica y sin supervisión, existen ciertas restricciones de seguridad para mantener la seguridad. Estas incluyen:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **solo** a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions, donde crea un entorno separado y temporal.
- Todos los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de poder ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisión de la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios creada por el agente en la nube de GitHub Copilot: la incorporación de documentación al código. Realizarás esta tarea con la interfaz habitual de PR en GitHub.com.

> [!NOTE]
> Cuando explores la PR puede aparecer un aviso indicando que GitHub Copilot está bloqueado por un cortafuegos. Esto **es esperado**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada. Si lo deseas, puedes [personalizar o desactivar el cortafuegos del agente en la nube][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Solicitudes de incorporación de cambios**.
3. Abre la solicitud cuyo título sea similar a **Add missing documentation**.

> [!NOTE]
> Si Copilot todavía está trabajando, la PR tendrá el indicador **[WIP]**. En ese caso, espera a que termine. Puede tardar unos minutos.

4. Cuando la solicitud esté lista, selecciona la pestaña **Archivos modificados** y revisa los cambios.

    ![Pestaña Archivos modificados](../../../_images/shared-pr-files-changed.png)

5. Revisa el código actualizado, incluidos los comentarios TSDoc y la otra documentación. Los cambios exactos pueden variar.

    Al revisar los cambios, busca comentarios TSDoc, convenciones TypeScript y cabeceras de comentario. Proceden de los archivos de instrucciones personalizados que revisaste al comienzo del Ejercicio 2.

6. Cuando hayas comprobado las actualizaciones y todo sea correcto, vuelve a la pestaña **Conversación** y desplázate hacia abajo.
7. Verás un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo esperando aprobación, selecciona **Aprobar y ejecutar flujos de trabajo**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo pasarán a la cola de comprobaciones de la PR. Si todo va bien, verás que las comprobaciones del proyecto superan las validaciones para la aplicación Astro única.

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una PR no es una comunicación unidireccional. También puedes etiquetar a Copilot en comentarios, como harías con cualquier otro miembro del equipo, o en comentarios en líneas concretas del código. Copilot verá esos comentarios y iniciará otra sesión para atenderlos.

Algunas ideas de cambios que puedes solicitar:

- añade cabeceras de comentario al principio de cada archivo de código con una breve descripción de su función;
- añade comentarios TSDoc a los archivos TypeScript y Astro;
- crea un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y etiqueta a **@copilot**, como harías con cualquier usuario. Usa una de las ideas anteriores o otra mejora que quieras ver en el código.
2. Selecciona **Ver sesión** para observar el trabajo de Copilot. Verás cómo inicia una sesión nueva para realizar las actualizaciones.
3. Selecciona **Volver a la solicitud de incorporación de cambios** para volver a la PR.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya terminado los cambios, aparecerá una confirmación nueva en la PR.
5. Selecciona la pestaña **Archivos modificados** para revisar las modificaciones.

Puedes seguir iterando hasta que estés satisfecho. Después, convierte la PR de borrador a lista para revisión y combínala en la rama principal.

![Convertir PR en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la función de juegos relacionados

Vuelve a la PR generada por Copilot para resolver la incidencia sobre mostrar juegos relacionados en la página de detalles.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Solicitudes de incorporación de cambios**.
3. Selecciona la PR cuyo título sea similar a **Show related games on the game details page**.
4. Selecciona la pestaña **Archivos modificados**.
5. Cuando hayas comprobado las actualizaciones y todo sea correcto, vuelve a la pestaña **Conversación** y desplázate hacia abajo.
6. Debe aparecer un indicador de que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo esperando aprobación, selecciona **Aprobar y ejecutar flujos de trabajo**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Comprueba que las comprobaciones del proyecto finalizan correctamente.
9. **Opcional:** cambia a esta rama en tu Codespace para realizar una prueba manual:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la función de juegos relacionados. Como antes, puedes trabajar de forma iterativa con el agente en la nube para solicitar cambios. Por ejemplo, podrías pedir a Copilot que ajuste cuántos juegos relacionados se muestran o que añada cabeceras de comentario y comentarios TSDoc.

## Revisa las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debería incluir el modo de alto contraste asignado en el Ejercicio 3 y el modo claro solicitado en Mission Control en el Ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Solicitudes de incorporación de cambios**.
3. Abre la PR cuyo título sea similar a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot todavía está trabajando, la PR tendrá el indicador **[WIP]**.

4. Selecciona la pestaña **Archivos modificados**.
5. Revisa la implementación prestando especial atención a:
   - los controles de alternancia entre modos;
   - el uso de almacenamiento local para conservar las preferencias;
   - los cambios de CSS o estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación por teclado;
   - el código JavaScript/TypeScript que gestiona el cambio de modo.

6. Cuando hayas comprobado las actualizaciones y todo sea correcto, vuelve a la pestaña **Conversación**.
7. Si hay flujos de trabajo esperando aprobación, selecciónalos para aprobar y ejecutar.
8. Comprueba que las validaciones del proyecto finalizan correctamente.
9. **Opcional:** cambia a la rama en tu Codespace y prueba los modos de alto contraste y claro en el navegador.

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Observa cómo el agente personalizado de accesibilidad ha ayudado a implementar estas funciones siguiendo buenas prácticas de accesibilidad.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregar elementos reales del backlog y dedicar tu atención a otra cosa. Crea varias incidencias más en tu repositorio y asígnalas a Copilot:

- crear un formulario de interés de patrocinador en la página de detalles del juego;
- implementar la paginación en la lista de juegos;
- añadir validación de entradas y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- **has inspeccionado los archivos de instrucciones personalizados** incluidos en el repositorio;
- **has asignado incidencias al agente en la nube** y observado su configuración, planificación y ejecución asincrónica;
- **has creado y usado un agente personalizado** de accesibilidad;
- **has usado la página de agentes de Copilot como Mission Control** para supervisar y dirigir sesiones;
- **has revisado e iterado sobre las solicitudes de incorporación de cambios** del agente en la nube.

## Revisión y siguientes pasos

Si quieres seguir explorando, los demás recorridos complementan lo practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP desde tu IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de control de calidad, Playwright MCP, Agent Merge y una delegación opcional al agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asignar al agente en la nube una incidencia de refactorización o cobertura de pruebas;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para una pila diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configuración del cortafuegos del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
