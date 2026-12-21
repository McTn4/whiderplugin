# WHIDER para Claude

Gestiona tus tareas de [WHIDER](https://whider-red.vercel.app) hablando con Claude: «¿qué tengo hoy?», «pasa estas
notas a tareas», «mueve lo vencido a esta semana», «¿cómo me ha ido la semana?». Claude trabaja con tus tareas de
verdad, con la misma lógica que la app (tareas de cada día, repeticiones, importancia), y lo que cambia llega al momento
a tu móvil, tu ordenador y la web.

Este repositorio es el **plugin de WHIDER para Claude** y su propio marketplace. Trae:

- **El conector de WHIDER**: el servidor MCP `https://whider-red.vercel.app/mcp`, con inicio de sesión seguro (OAuth)
  en tu cuenta de WHIDER.
- **Tres habilidades** que le enseñan a Claude a usarlo bien:

| Habilidad          | Para qué                                                                        | Pídelo así                                       |
| ------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------ |
| `planificar-dia`   | Un plan realista para hoy: orden, horas y qué pasar a otro día                  | «Planifica mi día», «¿qué hago hoy?»             |
| `revision-semanal` | Lo que terminaste, tu racha, lo atascado y la semana que viene                  | «Revisión semanal», «¿cómo ha ido la semana?»    |
| `texto-a-tareas`   | Notas, correos o actas convertidos en tareas con fecha, categoría e importancia | «Pasa esto a WHIDER», «convierte esto en tareas» |

Antes de cambiar varias tareas o de borrar algo, Claude te enseña lo que va a hacer y te pregunta.

Con la próxima versión de la app de WHIDER (la siguiente a la 1.0), **Ajustes → Claude** tendrá los pasos para
conectarlo, la dirección para copiar y un botón que abre Claude. Ahí verás si está conectado (desde cuándo y cuándo lo
usó por última vez) y lo desconectarás al momento.

## Instalar en Claude Code

```bash
claude plugin install whider --marketplace McTn4/whiderplugin
```

Dentro de una sesión: `/plugin install whider --marketplace McTn4/whiderplugin`. Con una versión anterior a la 2.1.275,
en dos pasos: `/plugin marketplace add McTn4/whiderplugin` y `/plugin install whider@whiderplugin`.

Después escribe `/mcp`, elige **whider** y **Autenticar**: se abre el navegador para entrar en WHIDER y pulsar
**Permitir**. Las habilidades también se lanzan a mano: `/whider:planificar-dia`, `/whider:revision-semanal` y
`/whider:texto-a-tareas`.

Solo el conector, sin las habilidades:

```bash
claude mcp add --transport http whider https://whider-red.vercel.app/mcp
```

## Usar en claude.ai, Claude para ordenador y el móvil

### El conector

1. Abre la página de conectores de Claude ([claude.ai/customize/connectors](https://claude.ai/customize/connectors)) y
   pulsa **+ → Añadir conector personalizado**.
2. Pega `https://whider-red.vercel.app/mcp` y pulsa **Continuar**. Deja el inicio de sesión que detecta Claude
   (**OAuth**) y pulsa **Añadir**.
3. Pulsa **Conectar**, entra con tu cuenta de WHIDER (Google, Microsoft o Apple) y pulsa **Permitir**.
4. En cada conversación, actívalo en **+ → Conectores**.

En el plan gratuito de Claude se puede tener un conector personalizado. En Team y Enterprise, quien administra la
organización lo añade una vez y cada persona lo conecta con su propia cuenta de WHIDER.

### Las habilidades (opcional)

Sin ellas, el conector ya funciona; con ellas, Claude planifica y revisa con el método de arriba.

1. Activa **Ejecución de código y creación de archivos** (o **Crear y editar archivos**) en los Ajustes de Claude, en
   **Capacidades**.
2. Haz un ZIP de cada habilidad, con su carpeta en la raíz del ZIP y el mismo nombre que la habilidad:

   ```bash
   cd skills && for s in planificar-dia revision-semanal texto-a-tareas; do zip -r "../$s.zip" "$s"; done
   ```

3. En Claude, abre **Plugins** ([claude.ai/plugins](https://claude.ai/plugins)), pulsa **Añadir → Subir plugin** y sube
   cada ZIP. Si tu Claude todavía muestra **Personalizar**, está en **Personalizar → Habilidades → + → Crear habilidad
   → Subir una habilidad**.

## Privacidad y seguridad

- Entras en WHIDER en una página de WHIDER ([`/conectar/`](https://whider-red.vercel.app/conectar/)) y das permiso tú:
  Claude no ve tu contraseña.
- Claude ve tus tareas, subtareas, notas de las tareas, categorías y tu progreso. **No** ve tu Cuaderno, tus amigos ni
  tus mensajes.
- El servidor no guarda tus tareas ni tiene una llave maestra de la base de datos: trabaja con tu propia sesión y las
  mismas reglas de seguridad que la app. El permiso que recibe Claude va cifrado y caduca si no se usa en 90 días. En
  tu cuenta de WHIDER solo se apunta qué programa conectaste, desde cuándo y cuándo lo usó por última vez.
- Desconectar: en [tus conectores de Claude](https://claude.ai/customize/connectors/yours), menú **⋯** de WHIDER; en
  Claude Code, `claude plugin uninstall whider` (o `claude mcp remove whider` si solo añadiste el conector). Con la
  próxima versión de la app, también en WHIDER: **Ajustes → Claude → Desconectar Claude** (corta el acceso al momento).
- Si conectaste WHIDER el primer día (20 de diciembre de 2026), puede que Claude te pida conectar otra vez (una sola
  vez).
- [Política de privacidad de WHIDER](https://whider-red.vercel.app/privacidad/) · [en inglés](https://whider-red.vercel.app/privacy/).

## Para desarrolladores

```text
.claude-plugin/plugin.json       el plugin: nombre, versión, descripción e icono (icon.png)
.claude-plugin/marketplace.json  el marketplace «whiderplugin», con este mismo repositorio como único plugin
.mcp.json                        el conector: https://whider-red.vercel.app/mcp
skills/*/SKILL.md                las tres habilidades
```

Para comprobarlo: `claude plugin validate .` (y `--strict`). El servidor está en el repositorio principal de WHIDER
([`api/mcp.js`](https://github.com/McTn4/whider-2.0-PREMIUM/blob/main/api/mcp.js) y
[`servidor/`](https://github.com/McTn4/whider-2.0-PREMIUM/tree/main/servidor)); las herramientas, la seguridad y cómo se
mantiene están en
[docs/CONECTAR-CON-CLAUDE.md](https://github.com/McTn4/whider-2.0-PREMIUM/blob/main/docs/CONECTAR-CON-CLAUDE.md).
