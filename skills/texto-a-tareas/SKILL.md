---
name: texto-a-tareas
description: Convierte texto libre en tareas de WHIDER — notas de una reunión, un correo, una lista pegada, una idea dictada o un plan — con fecha, hora, categoría, importancia, repetición y subtareas, y las crea de una vez. Úsala cuando el usuario diga «pasa esto a WHIDER», «convierte esto en tareas», «añade estas tareas», «apúntame…», «recuérdame…», «turn this into tasks» o «add these to WHIDER».
---

# De texto a tareas

## 1. Prepara

Llama a `get_overview`: te da la fecha de hoy (`today`), la zona horaria, el idioma de la app (`app_language`) y las
categorías que ya existen.

## 2. Saca solo lo que es una acción

- Una tarea es algo que el usuario tiene que hacer, y su título empieza por un verbo («Enviar el presupuesto», «Llamar
  al dentista»). El contexto y los detalles van en `notes` (hasta 2000 caracteres); el título, hasta 160.
- Fechas: «mañana», «el viernes», «antes del 15» → `YYYY-MM-DD` calculado desde `today`. Si el texto no da una fecha
  clara, no la inventes: la tarea queda sin fecha.
- Hora, solo si el texto la dice. Aviso (`reminder: true`), solo si el usuario dice «recuérdame» o lo pide, y siempre
  con fecha y hora.
- Importancia: `urgent` solo si el texto lo dice («urgente», «cuanto antes», «hoy sin falta»); si no, `normal`.
- Categoría: la que encaje entre las que ya existen. Si ninguna encaja, déjala vacía o propón una nueva, y créala solo
  si el usuario acepta (`create_missing_categories: true`).
- Los pasos de una misma cosa van como `subtasks` de una tarea, no como tareas sueltas.
- Lo que se repite («cada lunes», «todos los días») va con `repeat` (y `days` para días concretos de la semana).
- Títulos en el idioma de la app. Lo que el texto da por hecho, fuera.
- No dupliques: si algo se parece mucho a una tarea pendiente (búscala con `list_tasks` y `query`), pregunta si es la
  misma antes de crearla.

## 3. Confirma y crea

- Una o dos tareas claras que el usuario ha pedido crear: créalas sin más.
- Tres o más, o con dudas: enseña antes una tabla corta (tarea, fecha, hora, categoría, importancia, subtareas) y
  pregunta «¿Las creo?». Ajusta lo que el usuario corrija.
- Créalas todas en **una sola** llamada a `create_tasks` (hasta 50): se sincronizan a la vez en todos sus
  dispositivos.
- Para frases cortas al estilo del campo «Añadir tarea» de la app («Llamar al dentista mañana a las 10 #trabajo !!»)
  puedes usar `parse_natural_language: true`; con textos largos, rellena tú los campos.
- Confirma en una línea cuántas se han creado y para cuándo.
