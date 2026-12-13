# reloj-cache: un mod de Claude Code para ahorrar tokens

El prompt de mi video de YouTube sobre la caché de Claude Code. El enlace estará aquí cuando se publique.

Con él, Claude Code crea un mod que:

- muestra cuánto falta para que caduque la caché de tu conversación;
- la mantiene caliente mientras no estás, si se lo pides con `/mantener-caliente`;
- te dice lo que ha gastado con `/cache-coste`.

## El prompt

Copia todo el bloque y pégalo en una sesión nueva de Claude Code. También está en [`prompt.txt`](prompt.txt).

````text
Hazme un mod de Claude Code llamado «reloj-cache».

EL TRABAJO
1. Después de cada respuesta de Claude, muestra encima del prompt una cuenta atrás:
   cuánto falta para que caduque la caché de esta conversación, por ejemplo
   «Caché caliente · caduca en 58:12». Cuando caduque: «Caché fría».
   Tres estados, en la franja de encima del prompt (no en la línea de estado de abajo):
   - caliente: rojo anaranjado, con 🔥 delante;
   - en los últimos 15 minutos: «Caché tibia · caduca en 12:40», en ámbar, con ⚠️ delante;
   - fría: celeste hielo, con 🧊 delante.
   Si el mod puede elegir colores, usa esos tres y que se vea
   bien en tema claro y oscuro. Si solo puede usar colores con nombre, elige los
   más cercanos y dime cuáles usaste.
2. Añade el comando /mantener-caliente. Al activarlo, unos minutos antes de que
   caduque, el mod renueva la caché, y repite hasta que yo vuelva a escribir o hasta
   un máximo de horas. /mantener-caliente off lo para.
3. Añade el comando /cache-coste: cuántas renovaciones ha hecho, a qué hora, y en cada
   una cuántos tokens salieron de la caché, cuántos se pagaron a precio normal y
   cuántos de salida. Y el total.

POR QUÉ
Trabajo con varias sesiones de Claude Code que se quedan quietas horas. Cuando vuelvo,
la primera respuesta relee toda la conversación a precio completo. Quiero ver cuándo
se enfría y decidir yo si merece la pena mantenerla caliente. Tiene que ser honesto:
lo que gasta el mod también cuenta.

LAS REGLAS
- Primero lee los tipos de mods de mi versión (la skill de mods te dice dónde están)
  y usa solo lo que existe ahí.
- No inventes cuánto dura la caché. Si la API del mod da la hora real de caducidad,
  úsala. Si no, calcúlala desde la última respuesta, con la duración en una opción
  (por defecto 60 min, porque uso una suscripción), y dime que es una estimación.
- Mantenerla caliente es opcional: viene apagado. Nunca lo enciendas tú.
- La renovación tiene que ser lo más barata posible y no puede añadir mensajes a la
  conversación: repite la conversación desde la caché con una pregunta mínima
  (en mi versión creo que es $.model.fork), sin herramientas y con una respuesta de
  una palabra. No cambies el modelo ni el nivel de esfuerzo en esa llamada: eso
  reescribiría la caché entera. Si la API no permite renovar así, dímelo antes de
  escribirlo.
- Sé honesto en cada renovación: si casi nada salió de la caché, es que ya estaba
  fría. Entonces para las renovaciones y avísame con un mensaje en pantalla.
- Máximo 8 horas de renovaciones por defecto, configurable.
- Si puedes saber el tamaño de la conversación y pasa de 200.000 tokens, avísame al
  activar /mantener-caliente: Claude Code puede compactarla sola cuando lleva una hora
  quieta (idleCompaction), y entonces renovar no sirve de nada.
- Si escribo algo, la cuenta se reinicia y las renovaciones automáticas se paran
  hasta que vuelva a pedirlas.
- No compactes ni cambies la conversación, y no hagas llamadas de red propias.

TERMINADO CUANDO
- `claude plugin validate` pasa y me explicas en 5 líneas qué eventos escucha y qué llama.
- Hay tests con `claude plugin test` para la cuenta atrás, para el tope de horas y
  para el caso de la caché fría (para y avisa).
- Veo la cuenta atrás después de una respuesta.
- /cache-coste me dice lo que gastó.
- Que la caché siga caliente después de 70 minutos lo compruebo yo con /usage:
  no esperes ni programes nada para verificarlo.
````

## Cómo usarlo

| Comando | Qué hace |
|---|---|
| `/mantener-caliente` | Renueva la caché poco antes de que caduque. Se para en cuanto escribes algo |
| `/mantener-caliente 8` | Lo mismo, con un máximo de 8 horas |
| `/mantener-caliente off` | Lo para |
| `/cache-coste` | Renovaciones hechas y tokens gastados |

Claude escribe el mod a partir del prompt, así que el tuyo puede salir un poco distinto al del video.

## Tenerlo en todas tus sesiones

El mod empieza funcionando solo en la sesión donde lo creaste. Para instalarlo como plugin, en macOS o Linux:

**1. Crea una carpeta para tus mods**

```bash
mkdir -p ~/mods
```

**2. Copia ahí el mod.** Cambia `TU-SESIÓN` por la carpeta que te indica Claude al terminar.

```bash
rsync -a --exclude .claude-plugin/types ~/.claude/dev-mods/TU-SESIÓN/reloj-cache/ ~/mods/reloj-cache/
```

**3. Crea `~/mods/reloj-cache/.claude-plugin/marketplace.json`.** Tiene que llamarse así y estar en esa carpeta.

```json
{
  "name": "mis-mods",
  "owner": { "name": "Tu nombre" },
  "plugins": [{ "name": "reloj-cache", "source": "./" }]
}
```

**4. Añade el marketplace**

```bash
claude plugin marketplace add ~/mods/reloj-cache
```

**5. Instala el plugin**

```bash
claude plugin install reloj-cache@mis-mods
```

**6. Recarga las sesiones que ya tenías abiertas**

```text
/reload-plugins
```

En el video el marketplace se llama `mods-pedro`. Puedes ponerle el nombre que quieras, pero usa el mismo en los pasos 3 y 5.

## Los números del video

Dos sesiones de Claude Code con Opus 5.5, quietas 2 h 13 min:

| | Costo de volver |
|---|---|
| Sin el mod (caché fría) | 4,91 $ |
| Con el mod (caché caliente) | 0,38 $: 0,14 $ de la respuesta y 0,24 $ de dos renovaciones |

Es un 92 % menos **en volver a esa sesión**, no en todo tu consumo. Ten en cuenta que:

- es **una sola prueba**, del 30 de noviembre de 2026: la tuya puede dar otra cifra;
- son precios de la API; con una suscripción lo que notas es cuánto te dura el límite de uso;
- `/usage` mostró 0,13 $ más en la sesión con el mod que no pude atribuir a nada concreto.

## Cuándo no merece la pena

- Si vuelves antes de que caduque la caché: ya está caliente.
- Si no vas a volver a esa sesión: pagas renovaciones para nada.
- Si la conversación es corta: guardarla otra vez cuesta poco.

## Antes de instalar cualquier mod

Un mod es código que se ejecuta en tu equipo. Mira de dónde viene, quién lo hizo y qué hace, también si lo ha escrito Claude.
