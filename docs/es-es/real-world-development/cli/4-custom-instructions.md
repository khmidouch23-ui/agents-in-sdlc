---
title: "Lección 4 - Guía a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe hacerse de una manera concreta, quieres que esa orientación esté disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que utilizó Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones de rutas.
- actualizarás el archivo de instrucciones para garantizar que se sigan los estándares de código.
- verás el impacto de los archivos de instrucciones en el código.

## Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- Los comentarios deben explicar la intención y las decisiones no evidentes, en lugar de repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores de retorno con TSDoc/JSDoc, incluida una variable `db` inyectable cuando exista.
- Los componentes reutilizables de Astro deben documentar sus contratos `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las directrices existentes de formato y lint.

Mediante los archivos de instrucciones, garantizarás que Copilot tenga la información adecuada para realizar las tareas alineadas con las prácticas destacadas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda entender mejor tu estilo de código y tus requisitos. Esta función puede ayudarte a obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de programación preferidas, tus bibliotecas e incluso los tipos de comentarios que deseas incluir. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos según el contexto de la tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** petición del repositorio. Debe contener información general del proyecto que resulte relevante para la mayoría de las solicitudes.
- Los archivos `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Otros formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explora los archivos de instrucciones personalizadas de este proyecto

Para empezar, el proyecto inicial ya incluye un conjunto de archivos de instrucciones. Vamos a explorar lo que ya existe antes de hacer un cambio y comprobar su efecto.

1. Vuelve a tu Codespace.
2. En el editor de Codespaces (no en el terminal), abre `.github/copilot-instructions.md`.
3. Explora el archivo y observa la breve descripción del proyecto y sus directrices de código. Estas instrucciones se aplican a todas las interacciones con Copilot en el repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Observa que existen instrucciones para archivos Astro, la capa de datos Drizzle, las pruebas y otros elementos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` de la parte superior, que establece un patrón global que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Así puedes dividir conjuntos de instrucciones grandes en archivos reutilizables más pequeños y dirigir a Copilot hacia ejemplos que debe seguir.

## Actualiza los archivos de instrucciones para ajustarlos a las directrices del equipo

Aunque los archivos existentes son un buen comienzo, todavía hay una laguna. Modifica el archivo principal `copilot-instructions.md` para garantizar que se añadan comentarios TSDoc al nuevo código TypeScript generado.

1. En `.github/copilot-instructions.md`, localiza la sección titulada **Code formatting guidance**, que debería estar alrededor de la línea 35.
2. Añade lo siguiente como último elemento:

   ```markdown
   - Todo código TypeScript nuevo debe contener comentarios TSDoc con fines de documentación.
   ```

El archivo se guarda automáticamente.

## Usa la guía actualizada

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación de filtrado y reanúdala para que Copilot inicie con la nueva guía sin perder el contexto de la característica.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se te solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` está activa.
3. Pide a Copilot que aplique la guía actualizada:

   ```plaintext
   Acabamos de actualizar nuestras instrucciones y guía de código. ¿Puedes actualizar el código que generaste para que siga esa guía?
   ```

4. Introduce `/diff` y lee los archivos TypeScript modificados. Observa los nuevos comentarios TSDoc y confirma que explican el código con precisión.

## Resumen y siguientes pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu característica. En concreto:

- has explorado cómo llegan al agente las instrucciones del repositorio y las instrucciones de rutas.
- has actualizado el archivo de instrucciones para garantizar que se sigan los estándares de código.
- has visto el impacto de los archivos de instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para garantizar que el linting y las pruebas se ejecuten de forma uniforme.

## Recursos

- [Añade instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad de instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
