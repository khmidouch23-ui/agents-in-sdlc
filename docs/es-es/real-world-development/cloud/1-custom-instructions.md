---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera determinada o hay información de contexto que Copilot debe conocer, conviene asegurarse de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación, de modo que Copilot entiende no solo *qué* debe hacer, sino *cómo* quieres que lo haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones de rutas.
- añadirás un nuevo estándar global del repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los entornos de VS Code y CLI, aquí no ejecutarás una comparación *antes/después*. El agente en la nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que el efecto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios creadas por el agente en la nube.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz de usuario debe estar en modo oscuro y tener un aspecto moderno.
- Debe añadirse documentación al código en forma de comentarios TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante los archivos de instrucciones, garantizarás que Copilot disponga de la información adecuada para realizar las tareas alineadas con las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda entender mejor tu estilo de programación y tus requisitos. Puedes especificar tus convenciones de programación preferidas, tus bibliotecas e incluso los tipos de comentarios que deseas incluir. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos según el contexto de la tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** solicitud del repositorio. Debe contener información general del proyecto relevante para la mayoría de las solicitudes de chat o CLI.
- Los archivos `.github/instructions/*.instructions.md` pueden crearse para tareas o tipos de archivo concretos. Puedes utilizarlos para proporcionar directrices para lenguajes como TypeScript o Astro, o para tareas como crear un componente de interfaz de usuario o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se usan para la generación de código en Copilot Chat, no para las sugerencias de autocompletado o de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot usan los archivos de nivel de repositorio y los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite archivos de instrucciones basados en otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Una conversación completa sobre cómo crear archivos de instrucciones excede el alcance de este taller. Sin embargo, los ejemplos del proyecto de muestra muestran un enfoque representativo. En términos generales:

- Mantén las instrucciones de `copilot-instructions.md` centradas en orientación general del proyecto, como una descripción de lo que se construye, la estructura del proyecto y los estándares globales de programación.
- Usa archivos `*.instructions.md` para proporcionar instrucciones específicas para tipos de archivo, como pruebas unitarias, componentes Astro o la capa de datos.
- Usa lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debe o no debe verse el código.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma correcta de usar la IA. Mediante la experimentación descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que use GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, observarás archivos para numerosos tipos de tareas, incluidas [actualizaciones de la interfaz de usuario][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada entorno lo expone de forma diferente, por ejemplo mediante **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. El taller señala esta opción en el recorrido correspondiente cuando resulta relevante.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas de este proyecto

Lee los archivos de instrucciones que incluye este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en tu editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto y las secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la guía anidada de **GitHub Actions Workflows**. Se aplica a todas las interacciones que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y explora su contenido. Encontrarás instrucciones para archivos Astro, la capa de datos Drizzle, las pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` de la parte superior, que establece un patrón global relativo a la raíz del repositorio y determina qué archivos reciben las instrucciones. Aquí coincidirán los archivos de pruebas TypeScript, por ejemplo `**/*.test.ts`.
5. Fíjate en las instrucciones específicas para crear pruebas unitarias de este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes de instrucciones en archivos reutilizables más pequeños y dirigir a Copilot hacia ejemplos que debe seguir.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes añadirás reglas para comentarios TSDoc y cabeceras de archivo.

## Añade un nuevo estándar del repositorio

El siguiente paso es la única edición que realizarás aquí: añade una regla global del proyecto que indique que la documentación debe vivir en el código mediante comentarios TSDoc y una cabecera de archivo. El agente en la nube recogerá esta indicación cuando trabaje en las incidencias que le asignes más adelante.

Antes de editar, prepara una rama de trabajo, ya que el agente en la nube leerá las instrucciones desde la rama a la que esté dirigida la incidencia:

1. Desde el terminal del Codespace, crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos señalado antes, `.github/copilot-instructions.md` está diseñado para proporcionar información general del proyecto a Copilot. Vamos a asegurarnos de que los estándares de código del repositorio estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Observa cómo documenta los estándares de código del proyecto, pero todavía no contiene una regla sobre documentación dentro del código.
3. Añade las siguientes líneas Markdown justo debajo de los estándares existentes para indicar a Copilot que añada cabeceras de comentario y comentarios TSDoc:

   ```markdown
   - Cada función exportada debe tener un comentario TSDoc que describa su propósito, sus parámetros y su valor de retorno.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse a nivel de repositorio, `.github/copilot-instructions.md`, para orientación global, o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo global es el lugar adecuado para estándares de proyecto como la regla de comentarios que acabas de añadir.

## Confirma, envía y combina la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones desde la rama a la que esté dirigida la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot creará una rama a partir de `main`, así que los cambios de instrucciones deben llegar a `main` para que el agente en la nube los pueda usar.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir el uso de una rama y confirmar los cambios directamente en `main`.

## Resumen y siguientes pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que genere el agente en la nube a lo largo del resto de este recorrido.

A continuación, [asignarás tu primera incidencia a GitHub Copilot cloud agent][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
