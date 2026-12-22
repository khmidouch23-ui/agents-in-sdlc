---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Si una tarea debe hacerse de una manera concreta o Copilot necesita información de fondo, debes asegurarte de que ese contexto esté disponible. Una de las formas principales de compartir contexto específico es mediante [archivos de instrucciones][instruction-files], que indican a Copilot cómo generar código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación;
- crearás el primer conjunto de datos para el filtrado con las instrucciones actuales;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma petición y observarás cómo el código generado adopta el nuevo estándar;
- confirmarás la actualización de instrucciones y el conjunto de filtrado en `main`.

> [!CAUTION]
> El código generado puede desviarse de algunos estándares. Copilot no es determinista. El objetivo es observar la tendencia del cambio de comportamiento después de actualizar las instrucciones, no obtener una coincidencia exacta.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo:

- la capa de datos siempre necesita pruebas unitarias;
- la interfaz de usuario debe estar en modo oscuro y tener un aspecto moderno;
- el código debe incluir documentación TSDoc;
- cada archivo debe comenzar con un bloque de comentarios que describa su finalidad.

Mediante los archivos de instrucciones garantizarás que Copilot tenga la información adecuada.

### Instrucciones personalizadas

Los archivos `.github/copilot-instructions.md` ofrecen contexto global para todas las solicitudes del repositorio. Los archivos `.github/instructions/*.instructions.md` proporcionan directrices específicas para lenguajes, tipos de archivo o tareas. Ambos permiten especificar convenciones de programación, bibliotecas y estilos de comentarios.

> [!NOTE]
> En tu IDE, los archivos de instrucciones se usan para la generación de código en Copilot Chat, no para el autocompletado o las sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube usan los archivos del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo`.

## Explora los archivos de instrucciones

1. Abre `.github/copilot-instructions.md` y observa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
2. Abre `.github/instructions` y explora las instrucciones para Astro, Drizzle, las pruebas y otros temas.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y revisa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y cabeceras de archivo.

## Crea una rama

1. Vuelve a tu Codespace.
2. Abre un terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **Nueva conversación** para iniciar una conversación limpia.

1. Cierra las pestañas de edición abiertas para reducir el contexto.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el menú de agentes del panel de chat.

   ![Captura del selector de agentes del panel de chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la siguiente petición:

   ```plaintext
   Crea o actualiza src/lib/publishers.ts con una función auxiliar de acceso a datos que devuelva una lista de todas las editoriales con el nombre y el identificador de cada una. Aplica los cambios en el archivo.
   ```

5. Copilot explorará el proyecto y aplicará cambios en el ayudante y sus pruebas.
6. Observa que la función propuesta usa un cliente `db` como primer argumento y devuelve una matriz tipada de editores.
7. Observa que el código no incluye comentarios TSDoc ni una cabecera de archivo.

> [!CAUTION]
> Como Copilot no es determinista, puede añadir comentarios incluso sin indicárselo. Si ocurre, la mejora de uniformidad después de actualizar las instrucciones seguirá siendo el objetivo.

## Añade un nuevo estándar del repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
3. Añade estas reglas debajo de los estándares existentes:

   ```markdown
   - Cada función exportada debe tener un comentario TSDoc que describa su propósito, sus parámetros y su valor de retorno.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Vuelve a ejecutar la petición

1. Selecciona **Nueva conversación** en Copilot Chat.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma petición que antes.
4. Comprueba que el archivo comienza con una cabecera de comentario y que la función incluye un comentario TSDoc.

Ya has orientado a Copilot para que siga un nuevo estándar del proyecto y lo aplique al código sobre el que se construirá el siguiente ejercicio.

## Confirma las instrucciones y envía la rama

1. Abre un terminal y ejecuta `git status`.
2. Prepara y confirma las instrucciones y los archivos de la base del ayudante:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

1. Abre Copilot Chat y selecciona **Agent**.
2. Pide a Copilot que encuentre la incidencia relacionada con la actualización de las instrucciones y cree una PR desde la rama actual:

   ```plaintext
   Encuentra la incidencia relacionada con la actualización del archivo de instrucciones. Crea una PR nueva desde la rama actual, indica que la PR cierra esa incidencia y explica que también hemos añadido la base de la función auxiliar de editoriales para el próximo trabajo de filtrado.
   ```

3. Permite a Copilot realizar las acciones de GitHub necesarias.
4. Cuando se haya creado la PR, pide a Copilot que la combine y vuelva a `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## Resumen y siguientes pasos

Has explorado cómo llegan a Copilot las instrucciones del repositorio y las instrucciones de rutas, y has aplicado un nuevo estándar al código.

A continuación, [usarás el modo agente][next-lesson] para implementar nuevas funcionalidades.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
