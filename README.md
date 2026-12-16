# W1481 Support Case Manager

Aplicación en **Appian** para gestionar casos de soporte: registra los casos que abren los clientes, les asigna una **prioridad** con reglas de negocio, calcula la fecha límite de su **SLA** y los organiza para agentes y supervisores.

La construí en Appian Community Edition para practicar para la certificación **Appian Certified Associate Developer (ACD101)**, aplicando cada tema del examen en una app real.

> Appian Community Edition no permite exportar aplicaciones, así que este repositorio documenta la app con capturas, la descripción de cada objeto y las decisiones de diseño.

![Lista de casos en Tempo con búsqueda y filtros por cliente y prioridad](docs/img/07-record-list-tempo.jpg)

## Qué hace

1. Un agente registra un caso nuevo con un formulario.
2. El process model **W1481 SCM New Case** calcula la prioridad del caso según el segmento del cliente y la categoría, calcula la fecha límite del SLA, guarda el caso y lo asigna.
3. Los agentes ven los casos en una lista con búsqueda y filtros por cliente y prioridad.

## Objetos de la aplicación

| Tipo | Objeto | Para qué sirve |
| --- | --- | --- |
| Record type | `W1481 SCM Case` | Casos de soporte, con prioridad y fecha límite del SLA |
| Record type | `W1481 SCM Customer` | Clientes que abren casos |
| Process model | `W1481 SCM New Case` | Crea el caso, le asigna prioridad y fecha límite, y lo asigna |
| Interface | `W1481_SCM_CaseForm` | Formulario para crear un caso |
| Interface | `W1481_SCM_CaseSummary` | Resumen de solo lectura de un caso |
| Expression rule | `W1481_SCM_GetCasePriority` | Devuelve la prioridad según el segmento del cliente y la categoría |
| Expression rule | `W1481_SCM_GetDueOn` | Devuelve la fecha y hora límite del SLA según la prioridad |
| Constant | `W1481_SCM_SLA_HOURS_HIGH` | Horas para resolver un caso de prioridad alta |
| Constant | `W1481_SCM_SLA_HOURS_NORMAL` | Horas para resolver un caso de prioridad normal |
| Group | `W1481 Administrators`, `W1481 Users` | Seguridad de los objetos de la app |
| Group | `W1481 SCM Agents`, `W1481 SCM Supervisors`, `W1481 SCM Escalation Reviewers` | Roles del negocio |

## Decisiones de diseño

- **Record types con data sync, no CDTs.** Dan consultas rápidas, relaciones entre Case y Customer, escritura con Write Records, record list, vistas, acciones y seguridad por filas. Un CDT solo define la forma de los datos.
- **La foreign key va en el lado de "muchos".** Cada caso guarda `scmCustomerId`, porque muchos casos pertenecen a un cliente (many-to-one).
- **Las reglas de negocio viven en expression rules y constantes.** Si cambia el SLA, se cambia una constante, no el proceso.
- **Los permisos se dan a grupos, no a usuarios.** Quien entra o sale de un rol solo cambia de grupo.
- **Prefijo `W1481` en todos los objetos** para saber a qué app pertenecen.

## Documentación por tema

| Tema del examen | Documento |
| --- | --- |
| Records y data persistence | [1. Record types](docs/01-record-types.md) |
| Process models | Próximamente |
| Expression rules y constantes | [2. Reglas de prioridad y SLA](docs/02-expression-rules.md) |
| Interfaces | Próximamente |
| Site y experiencia de usuario | Próximamente |

## Estado

| Hecho | En construcción |
| --- | --- |
| Modelo de datos, relaciones y sync | Botones New Case (record action) y Update Case (related action) |
| Process model New Case con reglas de prioridad y SLA | Summary view del caso |
| Formulario y resumen del caso | Dashboard del supervisor |
| Record list con búsqueda y filtros por cliente y prioridad | Site de la aplicación |
| Grupos y seguridad de objetos | Seguridad por filas para agentes y supervisores |

## Autora

**Lady Alejandra Mendez Gallego** · Ingeniera industrial en transición a desarrollo low-code con Appian · Bogotá, Colombia
