---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Comenzamos añadiendo una característica pequeña a nuestro proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse en el flujo existente de una organización y garantizar que construyamos las cosas correctas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso de desarrollo típico dirigido por agentes. Empezarás con una incidencia para generar una nueva característica, comprobarás que el código sea válido, confirmarás que la característica se comporta como se espera y, finalmente, la combinarás.

> [!NOTE]
> Utilizarás la misma conversación y rama a medida que avances en el flujo de trabajo de la característica. Normalmente, tendrías ramas o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivos, pero seguiremos un atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección:

- iniciarás una conversación nueva de Copilot a partir de una incidencia de GitHub.
- definirás los requisitos en el modo Plan.
- implementarás la nueva característica con el modo Autopilot.
- revisarás el código.
- validarás la característica manualmente en un navegador reenviado.

A medida que continúes con esta característica, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación con MCP, crearás un agente de control de calidad y abrirás la solicitud de incorporación de cambios de la característica.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan limitar los juegos por categoría y editor. La incidencia del backlog describe la característica, pero aspectos como la combinación de categorías requieren acuerdo antes de escribir código. Utilizarás el modo Plan para resolver estas decisiones y después autorizarás una implementación acotada con Autopilot.

## Contexto

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos. ¡Si acaso, los hace aún más importantes! La mayoría de los desarrolladores sigue un flujo similar a este:

1. Comienza desde una incidencia registrada que describe lo que hay que hacer.
2. Crea un plan de lo que se debe construir.
3. Construye y revisa el código.
4. Ejecuta las pruebas para validar el código.
5. Valida manualmente la nueva funcionalidad.
6. Crea una solicitud de incorporación de cambios (PR).
7. Cuando el código haya sido revisado y el proceso de integración continua haya finalizado correctamente, combina el código.

> [!NOTE]
> Según tu equipo y tu organización, los detalles exactos pueden variar. Pero la mayoría será una versión del proceso anterior.

Si sigues este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos establecidos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre los modos:

- **Interactivo**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus instrucciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Comienza desde la incidencia

Antes de empezar el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de la valoración con estrellas esté combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Incidencias**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de dirección para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la petición y volver a la pestaña **Sesión**.

Observa que la petición ahora comienza con `#7` (o un número similar). El carácter `#` permite incluir una incidencia o solicitud de incorporación de cambios (PR) de GitHub en el contexto.

## Planifica la característica de filtrado

Planificar te permite definir el enfoque que se seguirá para implementar una característica o realizar tareas antes de entregarla a Copilot. Siempre es una buena idea dedicar un poco de tiempo a planificar cualquier tarea compleja. Cambiaremos al modo Plan y pediremos a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo debajo de la petición muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente petición:

   ```plaintext
   Crea un plan para implementar esta funcionalidad.
   ```

Copilot comienza a crear el plan. Primero explorará el proyecto y después determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre cómo deben funcionar las capacidades de filtrado. Responde según tus preferencias. ¡No hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandir el plan.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba Autopilot

Con el plan escrito y revisado, ya puedes implementarlo. Dejemos que Copilot haga su trabajo con Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta considerar que está resuelto.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en tu versión instalada.
2. Confirma que el indicador de modo debajo de la petición muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot indica que faltan dependencias o que hay un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debe revisarse antes de combinarse, como cualquier otro código. Revisaremos el código y ejecutaremos el sitio para asegurarnos de que todo se muestra correctamente.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactivo. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` y revisa la implementación y las pruebas del filtrado.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa el resultado de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

De acuerdo, el código tiene buena pinta, pero ¿funciona? Iniciaremos la aplicación como hicimos antes y abrirá el sitio a través del puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Inicia la aplicación para que pueda probar la funcionalidad de filtrado en mi explorador. Indícame la URL y deja el servidor en ejecución.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Abrir en el navegador**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el comportamiento de restablecimiento y de resultados vacíos coincide con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo que inició.

## Resumen y siguientes pasos

Has utilizado varios modos de conversación para crear y revisar una característica. En esta lección:

- has iniciado una conversación nueva de Copilot desde una incidencia de GitHub.
- has definido los requisitos en el modo Plan.
- has implementado la nueva característica con el modo Autopilot.
- has revisado el código.
- has validado la característica manualmente en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código y nos aseguraremos de que sigue las prácticas documentadas mediante [el uso de instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
