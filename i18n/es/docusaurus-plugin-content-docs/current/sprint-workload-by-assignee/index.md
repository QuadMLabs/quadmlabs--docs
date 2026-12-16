---
title: Sprint Workload by Assignee
sidebar_position: 1
---

# Sprint Workload by Assignee

Un gadget gratuito para los paneles de Jira que muestra cuánto trabajo tiene cada persona en el sprint, qué cambió desde que empezó y cuánto suele terminar cada una.

Los informes que trae Jira muestran el sprint en conjunto. Este gadget lo muestra por persona, en el panel, para que el equipo vea en un solo sitio si el trabajo está repartido antes de que el sprint se tuerza.

:::note
Los nombres de las columnas y de los elementos del gadget se mantienen en inglés, tal como aparecen en la aplicación y en las capturas.
:::

## Vista previa

|Sprint activo|Velocity|Informe de un sprint cerrado|
|---|---|---|
|![Sprint activo](@site/static/img/sprint-workload/sprint.png)|![Velocity](@site/static/img/sprint-workload/velocity.png)|![Informe de un sprint cerrado](@site/static/img/sprint-workload/report.png)|

## Qué muestra

### Carga de trabajo por persona

Para el sprint activo de un board, o para cualquier consulta JQL, el gadget suma el trabajo de cada persona y lo separa en To do, In progress y Done.

Puede sumar story points, estimación original, estimación restante o simplemente contar los elementos de trabajo, con o sin subtareas. Si se define una capacidad por persona, quien la supera aparece en rojo.

### Qué cambió desde que empezó el sprint

Junto a lo que cada persona tiene ahora, el gadget muestra lo que tenía al empezar el sprint y la diferencia. El trabajo añadido a mitad de sprint, reestimado o reasignado se ve de inmediato.

### Velocity

Lo que cada persona terminó en los últimos 3 o 6 sprints cerrados, su media por sprint y la del equipo. La media aparece también junto a la carga actual, como "Usual / sprint".

### Informes de sprints cerrados

Para cualquier sprint cerrado: lo planificado al inicio, lo añadido después, el alcance final, lo completado y lo que quedó sin terminar, por persona, con los elementos de trabajo detrás de cada cifra.

## Información del proyecto

El gadget se desarrolló con Atlassian Forge y UI Kit. Todo funciona dentro de Atlassian: el gadget lee Jira desde el navegador con los permisos de la persona que mira el panel y no tiene servidores propios.

<details>
  <summary>Detalles técnicos</summary>

|Componente         | Uso                                              |
|-------------------|--------------------------------------------------|
|Jira Cloud         | Plataforma de destino                            |
|Atlassian Forge    | Plataforma de la aplicación                      |
|Forge UI Kit       | Interfaz del gadget y de su configuración        |
|React + TypeScript | Desarrollo del frontend                          |
|Jira REST API      | Búsqueda de elementos de trabajo e historial     |
|Jira Agile REST API| Boards, sprints y configuración de estimación    |
|Jest               | Pruebas unitarias                                |
|Forge CLI          | Desarrollo y despliegue                          |

</details>

<details>
  <summary>Cómo se mide "At start"</summary>

Jira Cloud no informa del momento en que se inició un sprint, solo de su fecha de inicio. El gadget toma esa fecha como referencia y reconstruye, a partir del historial de cada elemento de trabajo, a quién estaba asignado, cómo estaba estimado y si estaba en el sprint en ese momento.

Los elementos de trabajo que salieron del sprint antes de que terminara no se incluyen en los informes.

</details>

## Privacidad

El gadget solo lee datos de Jira, con los permisos de quien lo mira, y no envía nada fuera de Atlassian. Consulta la [política de privacidad](./privacy.md).

## Soporte

Para dudas o problemas con el gadget, escribe a [info@quadmlabs.com](mailto:info@quadmlabs.com).
