---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos del flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones enfocadas, buenas prácticas, patrones de código y conocimientos específicos del dominio para que realice ciertos tipos de trabajo con mayor eficacia. Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que aplique las directrices [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba uniformes.

Los agentes personalizados se definen mediante archivos Markdown en `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos los campos `name` y `description`, seguido de una petición Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Existe cierta coincidencia lógica entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente con archivos Markdown y explican a una IA cómo realizar operaciones. La forma más clara de distinguirlos es: un **agente personalizado** es el trabajador y las **habilidades** son sus herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para orquestar habilidades, e incluso otros agentes, mientras realizan su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad; como parte de ese trabajo puede llamar a habilidades como una habilidad de flujo de trabajo de solicitudes de incorporación de cambios o una que ejecuta y gestiona pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Como ocurre con cualquier sistema de IA, debes probarlo e iterar para encontrar lo que funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Explorarás los siguientes aspectos con los agentes personalizados:

- cómo se definen;
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys se compromete a que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes indican que algunas personas encuentran difícil leer el tema oscuro actual debido al contraste insuficiente entre el texto y el fondo. Para resolver esta preocupación de accesibilidad, el equipo de diseño ha solicitado implementar un modo de alto contraste que se pueda activar y desactivar.

Como la accesibilidad es fundamental, quieres asegurarte de que se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

## Revisión del agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad. Vamos a revisar su contenido para entender cómo guiará a Copilot.

Vuelve a tu Codespace y revisa el archivo del agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

3. Desde allí, revisa las secciones siguientes que destacan:
   - responsabilidades principales al generar código para un sitio web accesible;
   - buenas prácticas de accesibilidad;
   - ejemplos de código HTML, CSS y JavaScript;
   - una lista de errores y problemas frecuentes.

## Crea y asigna una incidencia

Mission control es la ubicación central para trabajar con todos los agentes de tu entorno. Puedes asignar tareas a Copilot cloud agent, supervisarlas e incluso redirigirlas y proporcionar orientación adicional. Comencemos asignando la creación del modo de alto contraste a Copilot.

1. Navega a tu repositorio.
2. Selecciona la pestaña **Incidencias**.
3. Selecciona **Nueva incidencia**.
4. Selecciona **Incidencia en blanco**.
5. Establece el título como `Add high contrast mode to website`.
6. Establece la descripción como:

    ```plaintext
    Necesitamos un modo de alto contraste para el sitio. Debe haber un selector de alto contraste que el usuario pueda activar y que almacene la configuración en el almacenamiento local del explorador.
    ```

7. Selecciona **Crear**.
8. En la parte derecha, selecciona **Asignar a Copilot**.
9. Selecciona **Accessibility agent** en la lista de agentes personalizados.

    ![Captura de la asignación al agente en la nube, con el agente personalizado y el agente de accesibilidad destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecciona **Asignar**.
11. ¡Copilot comienza a trabajar en la tarea en segundo plano!

## Resumen y siguientes pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot: asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes convertir la experiencia y los estándares de tu equipo en agentes reutilizables que guían a Copilot para realizar ciertos tipos de trabajo con mayor eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

Ahora que Copilot está implementando el modo de alto contraste, puedes pasar a [supervisar y dirigir la sesión del agente][next-lesson] desde Mission Control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparación para usar agentes personalizados en tu organización][org-custom-agents]
- [Preparación para usar agentes personalizados en tu empresa][enterprise-custom-agents]

---

| [← Lección anterior: Agente en la nube de GitHub Copilot][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
