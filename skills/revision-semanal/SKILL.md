---
name: revision-semanal
description: Revisión semanal de WHIDER — lo que el usuario terminó, su racha y sus categorías, lo que se ha quedado atascado y cómo queda la semana que viene — con una lista de cambios que solo se aplica cuando el usuario la aprueba. Úsala cuando diga «revisión semanal», «¿cómo ha ido la semana?», «repaso de la semana», «planifica mi semana», «weekly review» o «how did my week go?».
---

# Revisión semanal

Un repaso de cinco minutos: reconocer lo hecho, desatascar lo que lleva tiempo parado y dejar la semana siguiente con
sentido. Hasta que el usuario apruebe los cambios, solo se lee.

## 1. Reúne los datos

Mejor todas a la vez:

- `get_overview`: la fecha de hoy (`today`), `week_starts_on`, las categorías y lo vencido.
- `get_stats` con `days: 7` (y con `days: 28` si quieres comparar con el último mes).
- `list_tasks` con `view: "done"` y `from` = hace 7 días: lo completado.
- `list_tasks` con `view: "overdue"`: lo vencido.
- `list_tasks` con `view: "upcoming"`, `from` = mañana y `to` = dentro de 7 días: lo que viene.
- `list_tasks` con `view: "no_date"`: lo que espera sin fecha.

## 2. Enseña el repaso, corto

1. **Lo hecho**: `completed_total`, `completed_per_day_avg`, `best_day`, `streak_days` y `completed_by_category`. Un
   reconocimiento sincero en una frase, sin exagerar.
2. **Lo atascado**: lo que lleva más de una semana vencido (compara su `date` con `today`). Para cada tarea, una salida
   concreta: nueva fecha, partirla en subtareas o en un primer paso más pequeño, bajarle la importancia o borrarla.
3. **Lo que viene**: los próximos 7 días, día a día. Si un día está sobrecargado, propón repartir.
4. **Sin fecha**: elige de 3 a 5 que tenga sentido programar esta semana.

Termina con la lista numerada de cambios propuestos y pregunta cuáles aplicar: todos, algunos («1, 3 y 4») o ninguno.

## 3. Aplica lo aprobado

- Fechas, importancia o subtareas: **una sola** llamada a `update_tasks` con todo.
- Lo que el usuario ya hizo pero no marcó: `complete_tasks`.
- Tareas nuevas (por ejemplo, el primer paso de algo atascado): **una sola** llamada a `create_tasks`.
- Borrar, solo lo que el usuario ha aprobado expresamente, con `delete_tasks`: es definitivo en todos sus dispositivos.
- Cierra con una línea: qué ha cambiado y el foco de la semana (de una a tres cosas).

## Reglas

- Las cifras salen de las herramientas: no las calcules a ojo. `completed_by_category` solo cuenta las tareas
  completadas que todavía existen.
- No inventes ids. Usa los nombres de categoría tal como salen en `get_overview`.
- Títulos nuevos en el idioma de la app (`app_language`).
- Cuidado al mover tareas que se repiten (`repeat`): su nueva fecha también mueve las siguientes.
