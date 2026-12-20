---
name: planificar-dia
description: Planifica el día con las tareas de WHIDER — qué hacer hoy, en qué orden y a qué hora, y qué pasar a otro día — y lo guarda en la app cuando el usuario lo aprueba. Úsala cuando diga «planifica mi día», «organiza mi día», «¿qué hago hoy?», «tengo dos horas, ¿qué me da tiempo a hacer?», «plan my day» o «what should I do today?».
---

# Planificar el día

Un plan para hoy hecho con las tareas reales de WHIDER, que queda guardado en la app y llega al momento al móvil y al
ordenador del usuario.

## 1. Mira cómo está el día

1. Llama a `get_overview`. Te da la fecha y la hora del usuario (`now`, `today`, `weekday`, `timezone`), el idioma de la
   app (`app_language`), lo vencido (`overdue`), lo de hoy (`today_tasks`), los próximos días y las categorías. Calcula
   «mañana» o «el jueves» a partir de `today`, nunca con tu propio reloj.
2. Si te falta algo, `list_tasks` con `view: "pending"` (todo lo que queda) o `view: "no_date"` (lo que no tiene
   fecha), y `get_task` para leer las notas y subtareas de una tarea concreta.

## 2. Pregunta lo justo

Si el usuario no lo ha dicho, pregúntale en una sola frase cuánto tiempo tiene hoy (o hasta qué hora) y si tiene algo a
una hora fija. Nada más: con eso basta para planificar.

## 3. Propón un plan realista

- Orden: lo vencido y lo más importante primero (`urgent`, después `important`, `starred` y `normal`), luego lo que
  vence hoy y, si sobra tiempo, lo que adelanta trabajo de los próximos días. Lo que ya está empezado
  (`status: "in_progress"`), antes que lo nuevo.
- Duración: usa `duration_min` cuando la tarea la tenga; si no, estima (15–30 min para gestiones, 60–90 para trabajo
  de concentración) y di que es una estimación.
- Deja margen: no llenes más del 75–80 % del tiempo disponible.
- Lo que no cabe, proponlo para un día concreto en vez de dejarlo vencido.
- Ojo con las tareas que se repiten (`repeat`): cambiar su fecha mueve también las siguientes (una semanal sin `days`
  pasa a repetirse el nuevo día de la semana). Si hoy no da tiempo, mejor dejarlas como están.

Enséñalo como una lista corta o una tabla: hora, tarea, duración y el cambio que harás en WHIDER («a las 10:00»,
«pasa al jueves 18»). Termina preguntando: «¿Lo guardo en WHIDER?».

## 4. Guarda el plan, solo si el usuario dice que sí

- Todos los cambios en **una sola** llamada a `update_tasks`: `date`, `time`, `duration_min`, `priority`… Envía solo
  los campos que cambian; `null` quita una fecha, una hora o una duración.
- Avisos solo si el usuario los quiere: `reminder: true` (necesita fecha y hora) y, si lo pide, `remind_before_min`.
- Las tareas nuevas que salgan del plan («preparar la reunión»), en **una sola** llamada a `create_tasks`.
- Confirma en una o dos frases qué ha cambiado. No repitas el plan entero.

## Reglas

- Al planificar no se borra nada. Si algo sobra, propón moverlo; bórralo con `delete_tasks` solo si el usuario lo pide
  expresamente y después de confirmarlo.
- No inventes ids: usa los que devuelven las herramientas.
- Escribe los títulos nuevos en el idioma de la app (`app_language`) y usa los nombres de categoría tal como salen en
  `get_overview`. No crees categorías si el usuario no lo pide.
- Si una herramienta devuelve un error, explícaselo al usuario con sus palabras y no lo reintentes en bucle.
