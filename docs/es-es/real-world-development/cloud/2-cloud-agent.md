---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que muy pocas organizaciones, si alguna, no tengan problemas con la deuda técnica. Puede ser que existan problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de nuevas funcionalidades que llevan mucho tiempo en el backlog porque no había tiempo para implementarlas. El agente en la nube de GitHub Copilot puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente termina su trabajo, genera una solicitud de incorporación de cambios en borrador lista para que un desarrollador humano la revise. Así se pueden descargar tareas tediosas y acelerar el desarrollo, dejando a los desarrolladores tiempo para centrarse en elementos de mayor alcance.

Explorarás los siguientes conceptos con el agente en la nube de Copilot:

- personalizar el entorno de generación de código;
- garantizar que las operaciones se realizan de forma segura;
- comprender la importancia de definir bien el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere resolver. Las personas que inicialmente crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado —y, de hecho, está casi ausente. Como primer paso, quieren que se añadan comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quieren que la página de detalles de cada juego muestre otros juegos relacionados, es decir, títulos de la misma categoría, para que las personas puedan seguir explorando. No necesitan una implementación pulida: quieren algo utilizable para realizar pruebas de aceptación de la experiencia de usuario. Esta tarea es actualmente un bloqueador, aunque existen otras incidencias de mayor prioridad.

Ambos ejemplos son tareas que pueden despriorizarse fácilmente y que son buenas candidatas para asignar al agente en la nube de Copilot. Este podrá trabajar de forma asincrónica y permitirá al desarrollador centrarse en otras tareas antes de volver a revisar el trabajo de Copilot y comprobar que todo sea correcto.

## Presentación del agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma similar a un desarrollador humano. Al igual que con una persona, se puede trabajar de varias maneras, incluida la [asignación de una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador, configura un entorno y comienza a trabajar en la tarea. Puedes consultar la sesión mientras está en curso o después de finalizar. Cuando esté lista para que la revises, te etiquetará en la solicitud de incorporación de cambios.

## Importancia de unas instrucciones bien acotadas

GitHub Copilot no elimina la necesidad de pensar. Incluso las operaciones aparentemente sencillas tienen complejidad al profundizar en ellas, así que [ten cuidado al definir las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por la incorporación de IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo guían a Copilot. Si ya has realizado una práctica de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente en la nube, revisa en modo solo lectura los archivos de instrucciones incluidos en el repositorio para localizar después su efecto.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un Codespace si ya tienes uno:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre convenciones TypeScript y comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa la solicitud de incorporación de cambios resultante para localizar comentarios TSDoc, convenciones TypeScript y cabeceras de comentario. Las instrucciones generarán estos elementos.

## Configura el entorno de desarrollo del agente en la nube

La creación de código, independientemente de quién participe, suele requerir un entorno específico y scripts de configuración que aseguren que todo esté preparado. Lo mismo ocurre al asignar tareas a Copilot, que realiza las tareas de forma similar a un ingeniero de software.

El agente en la nube usa [GitHub Actions][github-actions] para su entorno de trabajo. Puedes personalizar este entorno creando un [flujo de trabajo de configuración especial][setup-workflow], situado en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que el agente empiece a trabajar. Esto permite disponer de las herramientas y dependencias de desarrollo necesarias. En el laboratorio ya está preconfigurado para facilitar el flujo y aprovechar la oportunidad de aprendizaje. Asegura que Copilot tenga acceso a Node.js, las dependencias del proyecto, los navegadores de Playwright para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Migrate and seed the database
        run: npm run db:setup
```

Parece cualquier otro archivo de flujo de trabajo, pero tiene algunos aspectos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. Se ejecuta en GitHub Actions antes de que Copilot comience a trabajar en la solicitud de incorporación de cambios.
- El activador `workflow_dispatch` permite ejecutar el flujo de trabajo manualmente desde la pestaña **Acciones**. Esto permite comprobar que el flujo funciona correctamente sin esperar a que Copilot lo ejecute.

## Añade documentación

Todos entienden la importancia de la documentación, pero la mayoría de los proyectos tiene información desactualizada o carece de ella. Este es el tipo de deuda técnica que suele quedar sin abordar y que ralentiza la productividad y dificulta mantener el código o incorporar nuevos desarrolladores. Por suerte, Copilot destaca creando documentación, por lo que esta incidencia es perfecta para asignarla al agente en la nube. Trabajará en segundo plano para generar la documentación necesaria.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Incidencias**.
3. Selecciona **Nueva incidencia** para abrir el cuadro de diálogo.
4. Selecciona **Incidencia en blanco**.
5. Establece el título como `Code lacks documentation`.
6. Establece la descripción como:

    ```plaintext
    Nuestra organización exige que las funciones y los métodos incluyan comentarios TSDoc cuando sean útiles. Desafortunadamente, las actualizaciones recientes no han seguido esta norma. Necesitamos actualizar el código existente para incluir comentarios de documentación donde aclaren el comportamiento.
    ```

7. Selecciona **Crear**.
8. En la parte derecha, selecciona **Asignar a Copilot**.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Asignar**.
10. Selecciona la pestaña **Solicitudes de incorporación de cambios**.
11. Abre la solicitud de incorporación de cambios creada, cuyo título será similar a `[WIP]: Code lacks documentation`.
12. Después de unos minutos, Copilot habrá creado una lista de tareas.

> [!NOTE]
> Puede tardar varios minutos en aparecer la lista de tareas. Copilot está creando su entorno, ejecutando el flujo de trabajo y analizando el proyecto para determinar el mejor enfoque.

13. Revisa la lista y las tareas que completará.
14. Desplázate por la cronología de la solicitud de incorporación de cambios hasta ver que Copilot ha comenzado a trabajar.
15. Selecciona **Ver sesión**.

  ![Vista de sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Puedes desplazar la sesión en directo y observar cómo Copilot resuelve el problema: explora el código, entiende el estado, plantea un plan y crea código.

## Añade una sección de juegos relacionados

Una gran ventaja del agente en la nube de Copilot es la capacidad de dividir el trabajo. Mientras tú te centras en una tarea, él puede ocuparse de otra. Aunque añadir una sección de juegos relacionados no tardaría mucho, ese tiempo podría dedicarse a otras tareas.

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Incidencias**.
3. Selecciona **Nueva incidencia**.
4. Selecciona **Incidencia en blanco**.
5. Establece el título como `Show related games on the game details page`.
6. Establece la descripción como:

    ```markdown
    Queremos ayudar a las personas a descubrir más juegos mostrando juegos relacionados en la página de detalles de cada juego. El equipo de diseño quiere explorar la experiencia de usuario y realizar algunas pruebas de aceptación. Nuestros requisitos son:

   - Añade una función auxiliar de acceso a datos en `src/lib/` que devuelva otros juegos de la misma categoría que un juego dado, excluyendo ese juego
   - Muestra una sección "Related games" en la página de detalles del juego que use la función auxiliar
   - Gestiona el caso en que un juego no tenga juegos relacionados
   - Deben crearse pruebas unitarias para la nueva función auxiliar
   - Before creating the PR, ensure all tests pass
    ```

7. Selecciona **Crear**.
8. En la parte derecha, selecciona **Asignar a Copilot**.
9. Selecciona **Asignar**.

Al poco tiempo verás 👀 en el primer comentario de la incidencia, indicando que Copilot está trabajando.

![Copilot usa el emoji de ojos para indicar que está trabajando](../../../_images/ex4-issue-eyes-emoji.png)

Copilot trabajará en tu segunda solicitud. El agente en la nube funciona de forma similar a un ingeniero de software: no es necesario supervisarlo continuamente, sino que puedes revisar su trabajo cuando haya terminado.

## Resumen y siguientes pasos

Esta lección ha explorado [GitHub Copilot cloud agent][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las resuelva de forma asincrónica y delegar deuda técnica, crear nuevas funciones o migrar código entre frameworks.

Has explorado estos conceptos:

- personalizar el entorno de generación de código;
- garantizar que las operaciones se realizan de forma segura;
- comprender la importancia de definir bien el alcance de las tareas;
- asignar incidencias a Copilot.

Con el agente en la nube trabajando en segundo plano, ahora puedes pasar a crear y usar agentes personalizados. [El agente en la nube de Copilot también puede usar servidores MCP][cloud-agent-mcp] y dispone de instrucciones personalizadas, que hemos explorado en módulos anteriores.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de trabajo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
