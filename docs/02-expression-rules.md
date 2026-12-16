# 2. Expression rules y constantes: prioridad y SLA

Las reglas de negocio de la app viven en **expression rules** y **constantes**, no dentro del process model. El proceso solo las llama. Así cada regla se puede probar sola y, si el negocio cambia, se ajusta un objeto sin tocar el flujo.

| Objeto | Tipo | Qué hace |
| --- | --- | --- |
| `W1481_SCM_GetCasePriority` | Expression rule | Decide si un caso es High o Normal |
| `W1481_SCM_GetDueOn` | Expression rule | Calcula la fecha y hora límite del SLA |
| `W1481_SCM_SLA_HOURS_HIGH` | Constante, Number (Integer) | **4** horas para casos High |
| `W1481_SCM_SLA_HOURS_NORMAL` | Constante, Number (Integer) | **24** horas para casos Normal |

Todos están guardados en la carpeta **W1481 Rules & Constants**.

## La regla de negocio

| Condición | Prioridad | SLA |
| --- | --- | --- |
| El cliente es del segmento **Enterprise** | High | 4 horas |
| La categoría del caso es **Billing** | High | 4 horas |
| Cualquier otro caso | Normal | 24 horas |

## W1481_SCM_GetCasePriority

**Entradas (rule inputs):** `segment` (Text), segmento del cliente; `category` (Text), categoría del caso.
**Salida:** `"High"` o `"Normal"`.

```
/* Enterprise customers and billing issues go first */
a!match(
  value: ri!segment,
  whenTrue: fv!value = "Enterprise", then: "High",
  whenTrue: ri!category = "Billing", then: "High",
  default: "Normal"
)
```

**Cómo funciona**

- `a!match` evalúa las condiciones **en orden** y devuelve el `then` de la primera que se cumple. Es más legible que varios `if()` anidados.
- `fv!value` es el valor recibido en `value` (el segmento del cliente).
- La segunda condición usa `ri!category` en lugar de `fv!value`: `whenTrue` acepta cualquier expresión que devuelva verdadero o falso.
- Si ninguna condición se cumple, se usa `default`.

**Casos de prueba**

| segment | category | Resultado |
| --- | --- | --- |
| Enterprise | Technical | High |
| Otro segmento | Billing | High |
| Enterprise | Billing | High (se cumple la primera condición y ya no se evalúa la segunda) |
| Otro segmento | Technical | Normal |

## W1481_SCM_GetDueOn

**Entrada:** `priority` (Text), la prioridad que devolvió `GetCasePriority`.
**Salida:** Date and Time, la fecha y hora límite del SLA.

```
now() + intervalds(
  if(
    ri!priority = "High",
    cons!W1481_SCM_SLA_HOURS_HIGH,
    cons!W1481_SCM_SLA_HOURS_NORMAL
  ),
  0,
  0
)
```

**Cómo funciona**

- `intervalds(horas, minutos, segundos)` crea un intervalo de tiempo; sumado a `now()` da la fecha límite.
- Las horas no están escritas dentro de la regla: vienen de constantes. Si el SLA pasa de 4 a 2 horas, solo se cambia la constante.
- La regla recibe la prioridad ya calculada: cada regla tiene una sola responsabilidad.

**Ejemplo:** un caso High creado a las 10:00 vence a las 14:00 del mismo día; uno Normal vence a las 10:00 del día siguiente.

## Cómo se conectan en el proceso

```
Formulario (CaseForm)
   → GetCasePriority(segment, category)  → priority
   → GetDueOn(priority)                  → dueOn
   → Write Records (W1481 SCM Case)
```

## Decisiones de diseño

- **Constantes en lugar de números fijos.** Los valores de negocio quedan en un solo lugar y con nombre claro.
- **Dos reglas pequeñas en vez de una grande.** Se pueden probar y reutilizar por separado (por ejemplo, para recalcular la fecha si un supervisor cambia la prioridad).
- **Comentario en la regla** para explicar el porqué del negocio, no solo el cómo.

## Mejora futura

`GetDueOn` cuenta **horas corridas**: un caso Normal abierto un viernes en la tarde vence el sábado. En un servicio real lo normal es contar **horas hábiles** con las funciones de calendario de trabajo de Appian, para que el SLA respete horarios y fines de semana.
