---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como desarrollador, normalmente tienes que localizar todos los archivos necesarios, hacer cambios, ejecutar las pruebas y corregir errores.

El modo agente de Copilot está diseñado para actuar con mayor autonomía en tu IDE. Explora la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta pruebas y corrige automáticamente los problemas detectados.

> [!NOTE]
> Aunque sus nombres sean similares, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente realiza las tareas en tu IDE con ciclos de retroalimentación rápidos. El agente en la nube trabaja de forma asincrónica como un miembro del equipo.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot explora el proyecto, identifica archivos relevantes y realiza cambios coordinados;
- Copilot implementa nuevas funciones en la interfaz de usuario y la capa de datos;
- revisar los cambios y las pruebas generados antes de combinarlos en el código principal.

## Escenario

A medida que crece la lista de juegos, quieres permitir a los usuarios filtrar por categoría y editor. Ya añadiste un ayudante de editores en el ejercicio anterior y ahora completarás el resto de la capa de datos, la interfaz de usuario y las pruebas con el modo agente.

## Ejecuta el sitio web Tailspin Toys

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática tecnológica. Permite listar juegos y mostrar detalles. Es una aplicación Astro única que genera páginas HTML estáticas y consulta una base de datos SQLite local mediante Drizzle ORM.

1. Vuelve a tu Codespace. Deberías estar de nuevo en `main`.
2. Abre un terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

5. Abre la dirección `http://localhost:4321` indicada en el terminal.

> [!NOTE]
> En un Codespace, una URL de `localhost` se reenviará automáticamente a `https://<nombre-del-codespace>-4321.app.github.dev/`.

### Explora el sitio

Las funciones principales son:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se muestran título, descripción, editor y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **Nueva conversación**.

1. Selecciona **Agent** en el menú de agentes del panel de chat.

   ![Captura del selector de agentes del panel de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Los autores no indican preferencia por un modelo concreto. Copilot no es determinista y las sugerencias pueden diferir de las descritas en el taller.

3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Muestra el backlog de elementos de mi repositorio de GitHub. Ayúdame a priorizarlos según los que más utilidad tengan para el usuario.
   ```

4. Selecciona **Continuar** para ejecutar el comando y revisar la lista generada.

## Revisa los archivos de instrucciones

Abre `.github/instructions/ui.instructions.md` y observa su orientación sobre arquitectura, diseño de componentes, testabilidad y accesibilidad, así como sus enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

## Implementa la funcionalidad de filtrado

La implementación requiere al menos tres cambios:

- añadir o perfeccionar la lógica de filtrado en la capa de datos;
- añadir o actualizar las pruebas del comportamiento;
- actualizar la página de listado con la interfaz de filtrado.

1. Selecciona **Añadir contexto**, **Instrucciones** y el archivo `ui`.
2. Asegúrate de que **Agent** siga seleccionado.
3. Selecciona **Claude Sonnet 4.5**.
4. Pide a Copilot que implemente la funcionalidad:

   ```plaintext
   Actualiza el sitio para incluir el filtrado por editorial y categoría según los requisitos de la incidencia relacionada del backlog. Ya existe una función auxiliar de editoriales del ejercicio anterior, así que conserva y perfecciona ese trabajo según sea necesario mientras completas la capa de datos, la interfaz y las pruebas restantes. Asegúrate de que todas las pruebas superen antes de terminar. El servidor ya está en ejecución, así que no tienes que iniciarlo.
   ```

5. Observa cómo Copilot localiza la capa de datos, la interfaz y las pruebas, modifica los archivos y ejecuta las comprobaciones.
6. Selecciona **Continuar** si Copilot solicita ejecutar pruebas.
7. Revisa el código generado y confirma que no hay problemas.
8. Vuelve al navegador y prueba la nueva funcionalidad.
9. Cuando todo funcione y hayas revisado el código, selecciona **Conservar**.

## Resumen y siguientes pasos

¡Enhorabuena! Has usado el modo agente de Copilot para añadir nuevas capacidades a Tailspin Toys.

A continuación, [prueba la función con el servidor MCP de Playwright][next-lesson] y abre una solicitud de incorporación de cambios.

### Ejercicio opcional: implementar paginación

A medida que crece la lista de juegos, necesitarás habilitar la paginación. Pide a Copilot que implemente la paginación siguiendo las instrucciones existentes y especificando si el usuario puede elegir el tamaño de página o si debe estar fijado.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
