# 1. Record types: W1481 SCM Case

**W1481 SCM Case** es el objeto central de la app: cada fila es un caso de soporte abierto por un cliente, con su prioridad y la fecha límite de su SLA.

| Dato | Valor en la app |
| --- | --- |
| Fuente | Base de datos · W1481 Data Source · esquema `W1481` · tabla `W1481_SCM_CASE` |
| Data Access | Optimized (Synced) |
| Campos | 12 |
| Relaciones | 3: `scmCustomer`, `createdByUser`, `modifiedByUser` |
| Seguridad del objeto | Administrators: W1481 Administrators · Viewers: W1481 Users |
| Lo usa | El process model **W1481 SCM New Case** |

## Modelo de datos

![Data Model de W1481 SCM Case](img/01-data-model.jpg)

| Campo | Tipo | Para qué sirve |
| --- | --- | --- |
| `id` | Number (Integer) | **Primary key**: el ID único de cada caso |
| `title` | Text | Título corto del caso |
| `description` | Text | Detalle del problema |
| `category` | Text | Account, Billing o Technical |
| `status` | Text | Estado del caso |
| `priority` | Text | High o Normal; la calcula `W1481_SCM_GetCasePriority` |
| `dueOn` | Date and Time | Fecha límite del SLA; la calcula `W1481_SCM_GetDueOn` |
| `scmCustomerId` | Number (Integer) | **Foreign key** hacia W1481 SCM Customer |
| `createdBy` / `createdOn` | User / Date and Time | Quién creó el caso y cuándo |
| `modifiedBy` / `modifiedOn` | User / Date and Time | Quién lo modificó por última vez y cuándo |

### Relaciones

| Relación | Hacia | Tipo, visto desde Case | Por qué |
| --- | --- | --- | --- |
| `scmCustomer` | W1481 SCM Customer | Many-to-one | Muchos casos pertenecen a un solo cliente. La foreign key `scmCustomerId` vive en Case, el lado de "muchos" |
| `createdByUser` | User | Many-to-one | Un usuario crea muchos casos |
| `modifiedByUser` | User | Many-to-one | Un usuario modifica muchos casos |

Con la relación, cualquier consulta llega al nombre del cliente sin un query aparte:

```
recordType!W1481 SCM Case.relationships.scmCustomer.fields.name
```

## Por qué un record type con sync, y no un CDT

Un CDT solo define la forma de los datos. El record type con **data sync** además da:

- Consultas rápidas: Appian guarda una copia sincronizada de la tabla.
- Relaciones entre record types (Case → Customer) sin joins a mano.
- Escritura con el smart service **Write Records**, que exige una fuente de base de datos con sync.
- Record list, record views, acciones y seguridad por filas (record-level security).

## Experiencia de usuario

### Record list

![Record list](img/02-record-list.jpg)

La lista de casos usa el estilo **Grid** y permite exportar a Excel.

### Filtros

![Filtros del record list](img/03-filters.jpg)

- Caja de búsqueda activa.
- User filter **"Scm Customer"**: cada usuario puede filtrar la lista por cliente, a través de la relación (`scmCustomer.name`).
- User filter **"Prioridad"** (agregado el 16 de diciembre): opciones High y Normal sobre el campo `priority`.

Así lo ve el usuario en Tempo:

![Record list en Tempo con los dos filtros](img/07-record-list-tempo.jpg)

### Record views

![Configuración de views](img/04-views.jpg)

Por ahora el caso usa las vistas por defecto **News** y **Related Actions**. La vista **Summary** con la interfaz `W1481_SCM_CaseSummary` está en los próximos pasos.

## Seguridad

- **Seguridad del objeto:** los permisos se dan a grupos (W1481 Administrators y W1481 Users), nunca a usuarios sueltos.
- **Record-level security:** pendiente. Ver la siguiente sección.
- **Acciones:** todavía no hay record actions ni related actions configuradas.

## Próximos pasos

| Mejora | Dónde se configura | Concepto del examen |
| --- | --- | --- |
| Record action **New Case**, que lanza el process model W1481 SCM New Case | User Experience → Actions | Record list action |
| Related action **Update Case** | User Experience → Actions | Related action |
| Summary view con la interfaz `W1481_SCM_CaseSummary` | User Experience → Views | Record views |
| Regla: cada agente ve los casos que creó; los supervisores ven todos | Security → Record-Level Security | Record-level security |
