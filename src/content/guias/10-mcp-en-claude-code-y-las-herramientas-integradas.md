---
title: "Vídeo 10 · MCP en Claude Code y las herramientas integradas"
description: "Las herramientas de serie de Claude Code (buscar por contenido o por nombre, editar cuando un texto se repite, explorar código poco a poco) y los servidores MCP: en qué alcance se configuran, cómo dejar las credenciales fuera del repositorio y qué ve Claude de un servidor."
ruta: "claude-certified-architect"
orden: 10
duracion: "24 min"
video: "10-mcp-en-claude-code-y-las-herramientas-integradas.mp4"
subtitulos: "/subtitulos/claude-certified-architect/10-mcp-en-claude-code-y-las-herramientas-integradas.es.vtt"
---

Las herramientas de serie de Claude Code (buscar por contenido o por nombre, editar cuando un texto se repite, explorar código poco a poco) y los servidores MCP: en qué alcance se configuran, cómo dejar las credenciales fuera del repositorio y qué ve Claude de un servidor.

<p class="guia__nota">Dura 24 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** solo se ha ejecutado `comprobar.py`, que repite las búsquedas en Python sobre los ficheros de la tienda y habla con el servidor MCP por su entrada y salida estándar, sin Claude: de ahí salen las cifras. **Nada se ha ejecutado en Claude Code**: los comandos `claude mcp …` van sin ejecutar, el JSON de configuración y las entradas de Edit son esquemas nuestros, y lo que haría Claude con cada búsqueda o descripción es lo que se espera, no algo observado.

## Resumen por capítulos

### 1 · Buscar por contenido o por nombre

<p><button type="button" class="ir-a" data-t="21">▶ Ir a 0:21</button></p>

- **Dos mitades:** las herramientas que Claude Code trae de serie (buscar, leer, escribir y editar ficheros) y los servidores MCP (Model Context Protocol: programas que le conectan con datos y servicios que no están en el repositorio). Primero las de serie, porque cualquier herramienta que añadas compite con ellas.
- **El ejemplo:** el repositorio de la tienda, con el carrito, el envío y el ticket y sus tests, más dos ficheros nuevos: `index.js`, que reúne lo que exporta la tienda, y `resumen.js`, que escribe el texto del envío.
- **Dos preguntas que parecen iguales:** ¿quién usa `gastosEnvio`? (sabes algo que está **dentro** de los ficheros) y ¿dónde están todos los tests? (sabes algo de su **nombre**).

| | Grep | Glob |
|---|---|---|
| Busca | Dentro del contenido | Por la ruta, con un patrón de nombre |
| Patrón | Expresión regular de ripgrep (el buscador sobre el que está hecha) | `**` es cualquier carpeta a cualquier profundidad: `**/*.test.js` |
| Devuelve | Por defecto, solo las rutas; también puede dar las líneas o el número de coincidencias por fichero | Rutas ordenadas por fecha de modificación, máximo cien |
| Lo que ignora git (`.gitignore`) | Se lo salta | No se lo salta por defecto |
| En la tienda | `gastosEnvio`: 4 ficheros (envío, carrito, index y el test del envío) | `**/*.test.js`: 4 tests |
| Úsala para | Quién llama a una función, dónde sale un mensaje de error, quién importa un módulo | Todos los tests, todos los ficheros de configuración, todo lo que hay bajo `src` |

- **Con la lista de Grep, Claude sabe qué ficheros abrir sin haber leído ninguno.**
- **Lo que ha cambiado:** a noviembre de 2026, la documentación dice que en macOS, Linux y WSL (el subsistema de Linux para Windows) Claude Code deja Grep y Glob fuera de sus herramientas por defecto: busca con `grep` y `find` por la terminal, con versiones que trae el propio Claude Code. En Windows siguen estando.
- **Consecuencia práctica:** esas búsquedas llegan a tus hooks (scripts que Claude Code ejecuta antes o después de cada herramienta; vídeo 04) y a tus reglas de permisos como llamadas a la terminal (`Bash`), no como Grep o Glob. Un hook que vigile las búsquedas tiene que mirar las dos cosas.
- **Grep y Glob vuelven en tres casos:** si las nombras al arrancar la sesión, en la lista de herramientas o en la de herramientas permitidas (o en las opciones equivalentes del Agent SDK, la biblioteca para programar agentes con el motor de Claude Code); si la terminal queda fuera de la sesión; o en un subagente (un agente al que Claude delega una parte del trabajo) que las lista y no lista la terminal. Una regla de permiso en un fichero de ajustes no las devuelve.

### 2 · Leer, escribir y editar sin romper nada

<p><button type="button" class="ir-a" data-t="245">▶ Ir a 4:05</button></p>

- **Tres herramientas:** `Read` lee un fichero con números de línea. `Write` crea un fichero o lo sobrescribe entero con el contenido que le pasas (no añade ni mezcla). `Edit` hace un cambio puntual en un fichero que ya existe.
- **Cómo funciona Edit:** le das `old_string` (el texto que buscar) y `new_string` (el que lo sustituye). Es una sustitución exacta, sin expresiones regulares: el texto tiene que estar tal cual, con sus espacios, y aparecer **exactamente una vez**.
- **El problema:** la función nueva `gastosEnvioUrgente` lanza el mismo mensaje de error que `gastosEnvio`. Para cambiar solo el del urgente, la línea del error aparece dos veces en el fichero; Edit no sabe cuál quieres y no se aplica.

| Salida | Qué haces | En la tienda | Qué arriesga |
|---|---|---|---|
| Más contexto | `old_string` con la cabecera de la función urgente y la comprobación que va debajo | El bloque de tres líneas aparece una vez: cambia una línea | Poco: si el ancla no basta, vuelve a fallar |
| `replace_all` | Cambia todas las apariciones a la vez | Que los dos mensajes digan qué valor llegó: cambian dos líneas | Cambiar también una aparición que no habías mirado |
| `Read` + `Write` | Cargas el fichero entero y lo escribes entero, ya cambiado (la salida que enseña la guía de la certificación) | No necesita ancla | Todo lo demás: cualquier diferencia en otra línea entra sin que nadie la pidiera |

- **La documentación de hoy** (noviembre de 2026), cuando el texto se repite, propone las dos primeras: un texto más largo con el contexto que lo deja único, o `replace_all`. Y la página de `Write` dice que, para cambios parciales en un fichero que ya existe, Claude usa Edit, no Write.
- **Quédate con las tres:** leer y reescribir sigue siendo válido y es lo que pide la guía, pero la documentación lo deja para crear o reescribir de verdad, y prefiere que un cambio pequeño siga siendo pequeño. Si revisas un cambio hecho con Write, revisa el fichero entero.

### 3 · Explorar un código poco a poco

<p><button type="button" class="ir-a" data-t="416">▶ Ir a 6:56</button></p>

- **No lo leas todo de golpe:** todo lo que lees entra en el contexto de la sesión, que se llena. Y `Read` tiene sus límites: por defecto, como mucho 25 000 tokens por llamada, y no lee entero un fichero de más de 256 KB. Lo grande se lee por trozos.
- **Poco a poco:** buscas un punto de entrada, lo lees, sigues un import, lees lo que importa y te paras cuando sabes lo que necesitabas. En la tienda, el punto de entrada es `index.js`, que dice qué ofrece la tienda y de qué fichero sale cada cosa.
- **Lo que recomienda la documentación para un código nuevo:** preguntas amplias primero y estrechar después, pedir los ficheros de una funcionalidad y seguir el flujo de una petición de punta a punta. Para exploraciones largas hay más piezas, como el subagente Explore (vídeo 13) o las notas y la compactación (vídeo 24).
- **Donde ir poco a poco evita un error:** buscar `gastosEnvio` dio cuatro ficheros, y parece la lista completa. No lo es. `resumen.js` también la usa, pero con otro nombre: `index.js` la reexporta como `costeEnvio` y `resumen.js` la importa de ahí. Para una búsqueda de texto son dos funciones distintas.
- **La pista estaba en la primera búsqueda:** salió `index.js`, y un fichero que reexporta es una señal para pararse. Buscando `costeEnvio` salen `index.js` y `resumen.js`. Ahora sí: los usos son el carrito, el test del envío y el resumen.
- **El orden:**
  1. Busca el nombre.
  2. Mira cuáles de los ficheros que salen lo reexportan.
  3. Apunta con qué nombres lo exportan.
  4. Busca cada uno de esos nombres. Si alguno vuelve a reexportarse con otro nombre, repite.
- **Otra vía, la herramienta `LSP`:** usa el servidor de lenguaje de tu proyecto (el programa que entiende tu lenguaje y da definiciones y referencias) para saltar a la definición de una función o encontrar todas sus referencias. Está inactiva hasta que instalas un plugin de inteligencia de código para tu lenguaje. Si lo tienes, úsala; si no, la búsqueda en dos pasos funciona en cualquier sitio.

### 4 · Tres sitios para un servidor eme ce pe

<p><button type="button" class="ir-a" data-t="580">▶ Ir a 9:40</button></p>

- **Por qué un servidor MCP:** los pedidos de la tienda no están en el repositorio, sino en su sistema. Un servidor MCP es un programa que le ofrece a Claude herramientas y datos con un protocolo común.
- **Aquí, un servidor aparte:** en los vídeos 08 y 09 el servidor vivía dentro del programa, montado con el Agent SDK, y un servidor así solo lo puede registrar el programa que lo lleva dentro (Claude Code se salta esa entrada en su configuración). Aquí es un proceso aparte que Claude Code arranca y con el que habla por la entrada y la salida estándar (transporte stdio).
- **Lo que ofrece:** dos herramientas, `pedidos_de_cliente` (los pedidos de una persona) y `buscar_pedido` (un pedido por su número), y dos recursos, datos para leer: la política de devoluciones y el esquema de un pedido. Escrito en Python con el paquete `mcp` y probado en local, sin Claude.
- **La guía de la certificación da dos sitios** (proyecto en `.mcp.json`, usuario en `~/.claude.json`). **La documentación, a noviembre de 2026, habla de tres alcances:**

| Alcance | Dónde se guarda | Quién lo ve | Para qué | En la tienda |
|---|---|---|---|---|
| Local (por defecto, sin `--scope`) | `~/.claude.json`, dentro de la entrada de este proyecto | Solo tú, solo en este proyecto | Servidores personales de desarrollo, pruebas, credenciales que no quieres en git | La copia de prueba de Ana, `tienda-pruebas`, con `--env` para los datos y el token de pruebas |
| Proyecto (`--scope project`) | `.mcp.json` en la raíz del repositorio, que va a git | Todo el equipo | Lo que comparte el equipo | El servidor `tienda` |
| Usuario (`--scope user`) | `~/.claude.json` | Solo tú, en todos tus proyectos | Utilidades que usas en todas partes | Un servidor de git ya hecho |

- **Lo que la guía llama «usuario» hoy se reparte en dos:** personal o de prueba en un proyecto, local; personal para todos tus proyectos, usuario. Los dos viven en tu carpeta personal y no viajan por git. Lo del equipo, siempre en el proyecto.
- **Mismo nombre en varios alcances:** Claude Code conecta una sola vez, con la definición de más prioridad (local, luego proyecto, luego usuario), entera, sin mezclar campos. Si Ana hubiera llamado `tienda` a su copia, en su máquina taparía la del equipo; por eso usa otro nombre. Claude Code avisa cuando un nombre se repite con destinos distintos.
- **Los servidores de `.mcp.json` necesitan aprobación:** un repositorio puede traer cualquier servidor, así que en una sesión interactiva Claude Code pide aprobación antes de usarlo; hasta entonces sale como pendiente. `claude mcp reset-project-choices` borra las decisiones.
- **Ojo: la pregunta solo existe si hay alguien para contestarla.** Con `claude -p` (modo no interactivo) y en el Agent SDK, Claude Code carga los servidores del proyecto sin preguntar. Para bloquear uno en esas ejecuciones, ponlo en `disabledMcpjsonServers`, la lista de servidores de `.mcp.json` desactivados de los ajustes, que lo rechaza en cualquier modo.
- **Ver cómo está todo:** `claude mcp list` (cada servidor con su estado: conectado, pendiente o con fallo), `claude mcp get <nombre>` (uno con detalle) y, dentro de una sesión, `/mcp` (lo mismo y cuántas herramientas trae cada servidor).

### 5 · Credenciales fuera del repositorio

<p><button type="button" class="ir-a" data-t="854">▶ Ir a 14:14</button></p>

- **El choque:** el servidor necesita un token para hablar con el sistema de pedidos, y su configuración está en `.mcp.json`, que va a git. El token no puede ir ahí.
- **Expansión de variables de entorno:** en `.mcp.json` escribes `${NOMBRE}` y Claude Code lo sustituye por el valor de esa variable en tu entorno. En el fichero solo queda la referencia; el valor lo pone cada persona en su máquina.
- **El viaje de la credencial:** Ana tiene `TIENDA_TOKEN` en su entorno → abre Claude Code → Claude Code lee `.mcp.json`, encuentra `${TIENDA_TOKEN}` en `env` y la cambia por su valor → al arrancar el servidor se la pasa como variable de entorno → el servidor la lee sin saber de dónde vino.
- **Probado en local:** con el token, el servidor contesta. Sin él, la herramienta devuelve un error que dice qué falta y qué hacer: «Falta TIENDA_TOKEN: defínelo en tu entorno antes de abrir Claude.» (un error útil, como en el vídeo 08).
- **Dónde vale y en qué forma:** en cinco campos (el comando, los argumentos, las variables de entorno, la dirección y las cabeceras), y con dos formas: `${VAR}` y `${VAR:-valor}`, con un valor por defecto si la variable no existe. Sirve también para lo que cambia de una máquina a otra: en la tienda, `${TIENDA_PYTHON:-python3}` para el intérprete.
- **Si alguien clona sin la variable:** el servidor se carga igual pero recibe el texto `${TIENDA_TOKEN}` sin sustituir, y Claude Code avisa en `claude mcp list` y en `/mcp`. Por eso el servidor trata ese texto como un token que falta. Si la variable existe pero está vacía, cuenta como definida. Mira esa lista después de clonar.
- **Servidores remotos** (los que se conectan por una dirección web): en su dirección y sus cabeceras, Claude Code lee vacías sus propias credenciales y las de tu proveedor de nube, como la clave de la API de Anthropic. Así un repositorio no puede mandarle tus credenciales a un servidor que él elige. Si de verdad quieres pasarle una, cópiala a una variable con un nombre tuyo.
- **En los alcances local y de usuario,** el valor puede ir escrito en la configuración (como el token de pruebas de Ana), porque ese fichero no viaja por git. La regla de fondo: lo que se comparte lleva referencias; los valores, cada uno en su máquina.

### 6 · Lo que Claude ve de un servidor

<p><button type="button" class="ir-a" data-t="1034">▶ Ir a 17:14</button></p>

- **Lo que dice la guía de la certificación:** las herramientas de todos los servidores se descubren al conectar y el agente las tiene todas a la vez. Sigue siendo verdad que comparten un mismo catálogo y que no hay límite fijo por servidor.
- **Lo que ha cambiado, cuándo entran:** a noviembre de 2026, la búsqueda de herramientas (tool search) está activa por defecto en Claude Code. Al empezar solo se cargan los **nombres** de las herramientas MCP y las **instrucciones** de cada servidor; la definición completa llega cuando Claude la busca. Los servidores conectan en segundo plano.
- **Consecuencia:** añadir servidores apenas ocupa contexto, pero lo poco que se ve de entrada pesa mucho. La búsqueda mira las descripciones, y la documentación pide que las instrucciones del servidor digan qué tareas resuelve, cuándo buscar sus herramientas y qué puede hacer.
- **Qué pasa si no lo cuidas** (lo que se espera, sin ejecutar): Ana pregunta qué pedidos de Marta Ruiz siguen sin entregar. La herramienta de la tienda se describe como «Busca pedidos.», y en el repositorio hay un fichero de pedidos inventados para los tests con una Marta Ruiz. Claude puede tirar por lo que conoce, buscar en los ficheros y contestar con un pedido que no existe.
- **El arreglo, con lo del vídeo 07:** la descripción empieza por las palabras que se buscarían (pedidos reales de un cliente, en vivo), dice cuándo usarla con un ejemplo, por qué no buscar en el repositorio (los pedidos de los tests son inventados), qué devuelve, también cuando no hay nada, y remite a la otra herramienta para buscar por número. Y lo mismo en las instrucciones del servidor, que son lo primero que Claude lee de él.
- **Límites de longitud:** Claude Code corta las instrucciones del servidor y la descripción de una herramienta que se carga de entrada a 4096 caracteres; las que se cargan por búsqueda llegan a 16 384. Pero la búsqueda solo mira la parte que cabe en el límite corto. Lo importante, al principio.
- **El razonamiento de la guía:** mejorar las descripciones MCP para que el agente no prefiera una herramienta integrada (como la búsqueda de texto) a una MCP más capaz. La documentación no lo dice con esas palabras, pero encaja. Que la descripción nueva lo arregle es lo que esperamos, no algo medido.
- **Recursos:** un recurso no hace nada; es un dato para leer (un fichero, el esquema de una base de datos, una política). Tiene una dirección única (URI), un nombre, una descripción y un tipo de contenido. Según la especificación, los maneja la aplicación anfitriona, que decide cómo meterlos en el contexto.
- **En Claude Code:** al escribir `@` aparecen junto a los ficheros. Si citas uno con `@servidor:dirección` (aquí, `@tienda:tienda://esquema/pedido`), Claude Code lo trae y lo adjunta a tu mensaje. Claude recibe además dos herramientas, una para listar recursos y otra para leerlos. Con `claude -p`, la cita se queda en texto.
- **Para qué sirven: enseñar un catálogo.** Sin el esquema, para saber qué campos tiene un pedido Claude probablemente llamaría a `buscar_pedido` con un número cualquiera, quizá varias veces. Con la lista de recursos ve qué datos hay y lee justo el que necesita (aquí, seis campos explicados). La documentación no cuantifica el ahorro; la idea es un índice barato en lugar de pruebas a ciegas.
- **¿Servidor propio o uno hecho?** Para integraciones estándar ya hay servidores: la web de MCP mantiene servidores de referencia (como uno para git) y un registro de servidores publicados, y la documentación de Claude Code remite a un directorio de conectores revisados. Antes de conectar uno, comprueba que te fías: uno que trae contenido de fuera te expone a la inyección de instrucciones (texto que intenta dar órdenes al agente). La regla de la guía: para lo estándar, uno hecho; los propios, para los flujos de tu equipo. En la tienda, el de git es ya hecho y va en el alcance de usuario de Ana; el de pedidos lo escribe el equipo y va en el proyecto.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1349">▶ Ir a 22:29</button></p>

- **Cuatro ideas:** busca por contenido con Grep y por nombre con Glob, aunque en macOS y Linux pasen por la terminal. Si un texto se repite, dale más contexto a Edit o usa `replace_all`; reescribir el fichero entero es la última salida. Los servidores MCP tienen tres alcances, y lo del equipo va en `.mcp.json` con las credenciales por variable. Lo primero que Claude ve de un servidor son sus instrucciones y los nombres de sus herramientas, y la búsqueda las encuentra por su descripción: escribe las tres cosas para que compitan con las búsquedas de serie.
- **Tres preguntas para comprobar que lo tienes:**
  1. Quieres cambiar una línea que aparece tres veces en un fichero, pero solo la segunda. ¿Qué le pasas a Edit?
  2. Un compañero prueba un servidor nuevo solo en este repositorio y no quiere que le llegue a nadie. ¿En qué alcance va, y en qué fichero queda?
  3. Buscas quién usa una función y te sale un fichero que la reexporta. ¿Qué haces antes de dar la lista por buena?
- **Práctica:** en un repositorio tuyo, escribe un servidor MCP pequeño con una herramienta y un recurso. Ponlo en `.mcp.json` con su token por variable, abre Claude Code y apruébalo. Haz una pregunta que también se pueda contestar buscando en los ficheros y mira qué elige Claude. Cambia la descripción y repite.
- **Próximo vídeo:** CLAUDE.md, dónde poner cada instrucción para Claude Code y las reglas que solo se cargan cuando Claude toca ciertas rutas.

## Código y comandos

Configuración y código de la demo. Los comandos de Claude Code no se han ejecutado; el servidor y las búsquedas, sí, en local y sin Claude.

### Edit con más contexto para que el texto sea único

```text
old_string:
export function gastosEnvioUrgente(subtotal) {
  if (typeof subtotal !== 'number' || !Number.isFinite(subtotal) || subtotal < 0) {
    throw new TypeError('El subtotal debe ser un número finito mayor o igual que 0');
new_string:
export function gastosEnvioUrgente(subtotal) {
  if (typeof subtotal !== 'number' || !Number.isFinite(subtotal) || subtotal < 0) {
    throw new TypeError('El subtotal del envío urgente no es válido');
```

Con solo la línea del `throw`, `old_string` aparece dos veces y Edit no se aplica. Con la cabecera de la función delante aparece una vez y cambia una línea.

### Edit con replace_all

```text
old_string:
    throw new TypeError('El subtotal debe ser un número finito mayor o igual que 0');
new_string:
    throw new TypeError(`Subtotal no válido: ${subtotal}`);
replace_all: true
```

Cambia las dos apariciones.

### La reexportación que esconde un uso

```js
// src/index.js
export { gastosEnvio as costeEnvio, gastosEnvioUrgente } from './envio.js';

// src/resumen.js
import { costeEnvio, formatearEuros } from './index.js';
```

Buscar `gastosEnvio` no encuentra `resumen.js`; buscar `costeEnvio` sí.

### El servidor del equipo en .mcp.json

```json
{
  "mcpServers": {
    "tienda": {
      "type": "stdio",
      "command": "${TIENDA_PYTHON:-python3}",
      "args": ["mcp/servidor_tienda.py"],
      "env": { "TIENDA_TOKEN": "${TIENDA_TOKEN}" }
    }
  }
}
```

- `${TIENDA_TOKEN}`: en git solo va la referencia; el valor lo pone cada persona en su entorno.
- `${TIENDA_PYTHON:-python3}`: el intérprete de cada máquina, con `python3` si la variable no existe.

### Los tres alcances desde la terminal (sin ejecutar)

```bash
# Proyecto: crea o actualiza .mcp.json. Las referencias ${…} se escriben a mano en el fichero.
claude mcp add --transport stdio --scope project tienda \
  -- python3 mcp/servidor_tienda.py

# Local (por defecto): la copia de prueba de Ana, solo en este proyecto y solo para ella.
claude mcp add --env TIENDA_DATOS=pruebas TIENDA_TOKEN=token-de-pruebas \
  --transport stdio tienda-pruebas -- python3 /ruta/a/tienda/mcp/servidor_tienda.py

# Usuario: un servidor ya hecho, para todos sus proyectos.
claude mcp add --transport stdio --scope user git -- uvx mcp-server-git

# Ver lo que hay y en qué estado; dentro de una sesión, /mcp.
claude mcp list
claude mcp get tienda
```

### Dónde queda la copia local de Ana (~/.claude.json, esquema)

```json
{
  "projects": {
    "/ruta/a/tienda": {
      "mcpServers": {
        "tienda-pruebas": {
          "type": "stdio",
          "command": "python3",
          "args": ["/ruta/a/tienda/mcp/servidor_tienda.py"],
          "env": {
            "TIENDA_DATOS": "pruebas",
            "TIENDA_TOKEN": "token-de-pruebas"
          }
        }
      }
    }
  }
}
```

### Un servidor MCP pequeño en Python

```python
import json
import os

from mcp.server.mcpserver import MCPServer
from mcp.server.mcpserver.exceptions import ToolError

import datos
import descripciones as d

servidor = MCPServer("tienda", instructions=d.INSTRUCCIONES)


def comprobar_token() -> None:
    # Llega por el env de .mcp.json. Sin la variable, llega el texto «${TIENDA_TOKEN}».
    token = os.environ.get("TIENDA_TOKEN", "")
    if not token or token.startswith("${"):
        raise ToolError("Falta TIENDA_TOKEN: defínelo en tu entorno antes de abrir Claude.")


@servidor.tool(description=d.DESC_PEDIDOS_CLIENTE)
def pedidos_de_cliente(cliente: str) -> str:
    comprobar_token()
    encontrados = [datos.resumen(numero, pedido) for numero, pedido in datos.pedidos().items()
                   if pedido["cliente"].lower() == cliente.strip().lower()]
    return json.dumps(encontrados, ensure_ascii=False)


@servidor.resource("tienda://esquema/pedido", name="esquema-pedido",
                   description="Qué campos trae un pedido y qué significa cada uno",
                   mime_type="application/json")
def esquema_pedido() -> str:
    return json.dumps(datos.ESQUEMA_PEDIDO, ensure_ascii=False, indent=2)


if __name__ == "__main__":
    servidor.run()  # stdio por defecto; los avisos van a stderr, nunca a stdout
```

`buscar_pedido` y el recurso `tienda://politica/devoluciones` siguen el mismo patrón.

### Instrucciones del servidor y la descripción que compite con las búsquedas de serie

```python
INSTRUCCIONES = (
    "Pedidos reales de la tienda, en vivo: clientes, estados, artículos e importes. "
    "Busca estas herramientas para cualquier pregunta sobre pedidos, envíos o devoluciones "
    "de un cliente. El repositorio no tiene esos datos. "
    "Recursos: la política de devoluciones y el esquema de un pedido."
)

# Antes: «Busca pedidos.»
DESC_PEDIDOS_CLIENTE = (
    "Pedidos reales de un cliente de la tienda, buscados por su nombre, en vivo. "
    "Úsala para cualquier pregunta sobre los pedidos de una persona: «¿qué tiene pendiente "
    "Marta Ruiz?». No busques en los ficheros del repositorio: los JSON de test/fixtures "
    "son datos inventados para los tests. "
    "Devuelve una lista con número, estado, fecha de entrega, artículos e importe; "
    "la lista vacía significa que ese cliente no tiene pedidos. "
    "Para un pedido concreto por su número, usa buscar_pedido."
)
```

La descripción nueva tiene 477 caracteres: cabe de sobra en el límite de 4096 que mira la búsqueda.

## Fuentes

- [Claude Code · Tools reference](https://code.claude.com/docs/en/tools-reference): tabla de herramientas y el comportamiento de Edit, Glob, Grep, LSP, Read y Write.
- [Claude Code · Common workflows](https://code.claude.com/docs/en/common-workflows): cómo entender un código nuevo.
- [Claude Code · MCP](https://code.claude.com/docs/en/mcp): añadir servidores stdio, alcances, expansión de variables de entorno, aprobación de `.mcp.json`, gestión con `claude mcp`, límites de salida, recursos y búsqueda de herramientas.
- [MCP · Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources): qué es un recurso, quién decide cómo se usa y cómo se listan.
- [MCP · Examples](https://modelcontextprotocol.io/examples): servidores de referencia y el registro de servidores.
- Vídeos relacionados de la serie: 04 (hooks), 07 (descripciones de herramientas), 08 y 09 (el servidor de la tienda dentro del Agent SDK), 13 (subagente Explore) y 24 (contexto al explorar código grande).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Buscar por contenido o por nombre**

Claude Code trae de serie herramientas para trabajar con tu código: buscar, leer, escribir y editar ficheros. Y puedes darle más con servidores eme ce pe, que le conectan con datos y servicios que no están en el repositorio. Hoy vemos las dos cosas, en este orden. Primero las de serie, porque cualquier herramienta que añadas va a competir con ellas.

El plan tiene seis partes. Buscar por contenido o por nombre. Editar sin romper nada cuando un texto se repite. Explorar un código poco a poco. Y después eme ce pe: dónde se configura cada servidor, cómo se dejan las credenciales fuera del repositorio, y qué ve Claude de un servidor, sus herramientas y sus recursos.

El ejemplo es el repositorio de la tienda, en una rama preparada para este vídeo. Están el carrito, el envío y el ticket, con sus tests. Y hay dos ficheros nuevos: un index que reúne lo que exporta la tienda y un resumen que escribe el texto del envío. Los vamos a necesitar.

Empecemos con dos preguntas sobre ese código. ¿Quién usa la función gastos envío? ¿Y dónde están todos los tests? Parecen la misma clase de búsqueda, pero no lo son. En la primera sabes algo que está dentro de los ficheros. En la segunda sabes algo de su nombre. Para cada una hay una herramienta.

Grep busca dentro del contenido de los ficheros: el nombre de una función, un mensaje de error, una línea de import. Está hecha sobre ripgrep, así que el patrón es una expresión regular con la sintaxis de ripgrep. Por defecto devuelve solo las rutas de los ficheros que coinciden. También puede devolver las líneas, o cuántas coincidencias hay en cada fichero.

En la tienda, buscar gastos envío devuelve cuatro ficheros: envío, donde se define; carrito, que la usa; el index, que la reexporta; y el test del envío. Con esa lista, Claude ya sabe qué ficheros abrir, sin haber leído ninguno. Un detalle: Grep se salta los ficheros que el repositorio ignora en su gitignore.

Glob busca ficheros por su ruta, con un patrón de nombre o de extensión. Dos asteriscos significan cualquier carpeta, a cualquier profundidad. Así que dos asteriscos, barra, asterisco, punto test punto jota ese, encuentra todos los tests de la tienda: cuatro ficheros. Los resultados salen ordenados por fecha de modificación y con un máximo de cien. Y, a diferencia de Grep, Glob no se salta por defecto lo que ignora git.

La regla para elegir es corta. Si lo que sabes está dentro de los ficheros, Grep: quién llama a una función, dónde sale el mensaje «el subtotal debe ser un número», quién importa el carrito. Si lo que sabes es cómo se llaman, Glob: todos los tests, todos los ficheros de configuración, todo lo que hay debajo de la carpeta src.

Y ahora, lo que ha cambiado. A noviembre de dos mil veintiséis, la documentación dice que en Mac, en Linux y en el subsistema de Linux para Windows, Claude Code deja Grep y Glob fuera de sus herramientas por defecto. Allí Claude busca con los comandos grep y find, a través de la terminal, con versiones que trae el propio Claude Code. En Windows siguen estando.

La idea no cambia: buscar por contenido o por nombre. Cambia por dónde pasa la búsqueda. Y eso tiene una consecuencia práctica: esas búsquedas llegan a tus hooks y a tus reglas de permisos como llamadas a la terminal, no como Grep o Glob. Si tienes un hook que vigila las búsquedas, tiene que mirar las dos cosas.

Las dos herramientas vuelven en tres casos. Si las nombras al arrancar la sesión, en la lista de herramientas o en la de herramientas permitidas, o en las opciones equivalentes del Agent SDK. Si la terminal queda fuera de la sesión. O en un subagente que las lista y no lista la terminal. Una regla de permiso en un fichero de ajustes no las devuelve.

**2 · Leer, escribir y editar sin romper nada**

Para leer y cambiar ficheros hay tres herramientas. Read lee un fichero y te lo da con números de línea. Write crea un fichero o lo sobrescribe entero, con el contenido completo que le pasas: no añade al final ni mezcla nada. Y Edit hace un cambio puntual dentro de un fichero que ya existe.

Edit funciona así: le das un texto que buscar, el old string, y el texto que lo sustituye, el new string. Es una sustitución exacta, sin expresiones regulares y sin aproximaciones. Para que se aplique, el texto tiene que estar en el fichero tal cual, con sus espacios, y tiene que aparecer exactamente una vez.

Esa última condición es la que da guerra. En la rama hay una función nueva, gastos envío urgente. Hace la misma comprobación que gastos envío y lanza el mismo mensaje de error, palabra por palabra. Pedimos un cambio pequeño: que el error del envío urgente diga que es del urgente.

Lo natural es buscar la línea del error y sustituirla. Pero esa línea está dos veces en el fichero, una en cada función. Edit no sabe cuál de las dos quieres cambiar, así que no se aplica. Hay tres salidas, y cada una arriesga algo distinto.

La primera es dar más contexto. En vez de la línea sola, el old string lleva también la cabecera de la función urgente y la comprobación que va debajo. Ese bloque de tres líneas solo aparece una vez, así que Edit sabe dónde está y cambia una línea, la que querías. Lo que arriesga es poco: si el ancla no basta, el cambio vuelve a fallar.

La segunda es replace all. Le dices a Edit que cambie todas las apariciones a la vez. Sirve cuando de verdad quieres cambiarlas todas: por ejemplo, que los dos mensajes digan qué valor llegó. Aquí cambian dos líneas. Lo que arriesga es cambiar también una aparición que no habías mirado.

La tercera es la que enseña la guía de la certificación: si Edit no encuentra un texto único, cargas el fichero entero con Read y lo escribes entero con Write, ya cambiado. No necesita ningún ancla, así que el texto repetido deja de ser un problema. Lo que arriesga es todo lo demás: reescribes el fichero completo, y cualquier diferencia en otra línea entra sin que nadie la haya pedido.

¿Qué dice hoy la documentación? A noviembre de dos mil veintiséis, cuando el texto aparece más de una vez, propone las dos primeras: un texto más largo, con el contexto que lo deja único, o replace all. Y en la página de Write lo dice claro: para cambios parciales en un fichero que ya existe, Claude usa Edit, no Write.

Así que quédate con las tres. Leer y reescribir el fichero es la alternativa que pide la guía y sigue siendo válida. La documentación de hoy la deja para crear ficheros o para reescribirlos de verdad, y prefiere que un cambio pequeño siga siendo pequeño. Cuando revises un cambio hecho con Write, revisa el fichero entero, no solo la línea que pediste.

**3 · Explorar un código poco a poco**

Ahora te toca un código que no conoces. La tentación es leerlo todo de golpe, para tenerlo delante. Pero todo lo que lees entra en el contexto de la sesión, y el contexto es una caja que se llena. Read, además, tiene sus propios límites: por defecto da como mucho veinticinco mil tokens por llamada y no lee entero un fichero de más de doscientos cincuenta y seis kilobytes. Lo grande se lee por trozos.

La alternativa es ir poco a poco. Buscas un punto de entrada, lo lees, sigues un import, lees lo que importa, y te paras cuando ya sabes lo que necesitabas. En la tienda, el punto de entrada es el index: dice qué ofrece la tienda al resto del código y de qué fichero sale cada cosa. De ahí sigues el import que te interese, por ejemplo hasta el envío.

Es lo mismo que recomienda la documentación de Claude Code para un código nuevo: empezar con preguntas amplias y estrechar después, pedir los ficheros de una funcionalidad y seguir el flujo de una petición de punta a punta. Para exploraciones largas hay más piezas, como el subagente Explore, que veremos en el vídeo trece, o las notas y la compactación del vídeo veinticuatro. Hoy solo las nombramos.

Ahora un caso donde ir poco a poco no es una cuestión de orden, sino de no equivocarse. Queremos saber quién usa gastos envío, porque vamos a cambiar cómo calcula. Ya buscamos antes y salieron cuatro ficheros. Parece la lista completa. No lo es.

El fichero resumen también depende de gastos envío y no salió en la búsqueda. Lo que pasa es que no la llama por ese nombre. El index la reexporta con otro, coste envío, y el resumen la importa del index con ese nombre nuevo. Para una búsqueda de texto, son dos funciones distintas.

La pista estaba en la primera búsqueda: el index salió en la lista. Un fichero que reexporta es una señal para pararse. Lo lees y apuntas con qué nombres sale la función. Aquí, uno: coste envío. Después buscas ese nombre, y aparecen dos ficheros: el propio index y el resumen. Ahora sí tienes todos los usos: el carrito, el test del envío y el resumen.

El orden, entonces, es este. Buscas el nombre. Miras cuáles de los ficheros que salen lo reexportan. Apuntas los nombres con los que lo exportan. Y buscas cada uno de esos nombres. Si alguno vuelve a reexportarse con otro nombre, repites. Sin el segundo paso, la lista parece completa y te falta un fichero.

La documentación ofrece además otra vía para esto: la herramienta LSP, que usa el servidor de lenguaje de tu proyecto para saltar a la definición de una función o encontrar todas sus referencias. Está inactiva hasta que instalas un plugin de inteligencia de código para tu lenguaje. Si lo tienes, úsalo; si no, la búsqueda en dos pasos funciona en cualquier sitio.

**4 · Tres sitios para un servidor eme ce pe**

Hasta aquí, las herramientas de serie, que trabajan con lo que hay en el repositorio. Pero los pedidos de la tienda no están en el repositorio: están en su sistema. Para que Claude los vea, le conectas un servidor eme ce pe, un programa que le ofrece herramientas y datos con un protocolo común.

En los vídeos ocho y nueve, el servidor de la tienda vivía dentro de nuestro programa, montado con el Agent SDK. Un servidor así solo lo puede registrar el programa que lo lleva dentro. Claude Code se salta esa entrada si la pones en su configuración. Así que aquí la tienda tiene un servidor aparte, un proceso que Claude Code arranca y con el que habla por la entrada y la salida estándar.

Es pequeño. Dos herramientas: pedidos de cliente, que busca los pedidos de una persona, y buscar pedido, que da los datos de un pedido por su número. Y dos recursos, que son datos para leer: la política de devoluciones y el esquema de un pedido. Lo hemos escrito en Python, con el paquete eme ce pe, y lo hemos probado en local, sin Claude: responde con las dos herramientas y los dos recursos.

La primera decisión es dónde configurarlo. La guía de la certificación da dos sitios: el proyecto, en un fichero punto eme ce pe punto json, para lo que comparte el equipo; y el usuario, en punto claude punto json, en tu carpeta personal, para lo personal o de prueba. La documentación, a noviembre de dos mil veintiséis, habla de tres alcances: local, proyecto y usuario. Vamos uno por uno.

El alcance de proyecto guarda el servidor en punto eme ce pe punto json, en la raíz del repositorio. Ese fichero va a git, así que todo el equipo tiene los mismos servidores. Es el sitio del servidor de la tienda. Puedes escribirlo a mano o crearlo con claude eme ce pe add y la opción scope project, que crea o actualiza el fichero.

El alcance local es el que se usa si no dices ninguno. El servidor solo se carga en este proyecto y solo lo ves tú. Se guarda en punto claude punto json, en tu carpeta personal, dentro de la entrada de este proyecto. La documentación lo recomienda para servidores personales de desarrollo, configuraciones experimentales o servidores con credenciales que no quieres en git.

En la tienda, Ana quiere probar el servidor contra unos datos de prueba, sin que eso le llegue a nadie más. Lo añade sin opción scope, con otro nombre, tienda pruebas, y con la opción env le pasa dos variables: una que pide los datos de prueba y un token de pruebas. Todo eso queda en su carpeta personal, fuera del repositorio.

El alcance de usuario se guarda en el mismo fichero personal, pero vale para todos tus proyectos. Es para las utilidades que usas en todas partes. Ana tiene un servidor para trabajar con git que quiere en cualquier repositorio; lo añade con la opción scope user. Lo vemos con más calma al final del vídeo.

Así que lo que la guía llama usuario hoy se reparte en dos. Si es personal o de prueba en un proyecto, va en local. Si es personal y lo quieres en todos tus proyectos, va en usuario. Los dos viven en tu carpeta personal y no viajan por git. Lo del equipo, siempre en el proyecto.

¿Y si el mismo nombre está en varios alcances? Claude Code conecta una sola vez, con la definición que tiene más prioridad: primero local, después proyecto, después usuario. Se usa la entrada entera de ese alcance, sin mezclar campos con las demás. Si Ana hubiera llamado tienda a su copia de prueba, en su máquina taparía la del equipo. Por eso le puso otro nombre. Claude Code, además, avisa cuando un nombre se repite con destinos distintos.

Un repositorio puede traer cualquier servidor en su punto eme ce pe punto json. Por seguridad, en una sesión interactiva Claude Code pide aprobación antes de usar un servidor de ese fichero. Hasta que lo apruebas, la lista de servidores lo muestra pendiente de aprobación. Si quieres volver a decidir, claude eme ce pe reset project choices borra las decisiones.

Ojo con esto: la pregunta solo existe cuando hay alguien para contestarla. Con claude guion pe y en el Agent SDK, Claude Code no puede preguntar y carga los servidores del proyecto sin más. Si no quieres uno en esas ejecuciones, lo bloqueas en los ajustes, en la lista de servidores desactivados de ese fichero, que lo rechaza en cualquier modo.

Para ver cómo está todo: claude eme ce pe list enseña cada servidor con su estado, conectado, pendiente o con fallo; claude eme ce pe get enseña uno con detalle; y dentro de una sesión, el comando eme ce pe te da lo mismo y cuántas herramientas trae cada servidor.

**5 · Credenciales fuera del repositorio**

El servidor de la tienda necesita un token para hablar con el sistema de pedidos. Y aquí hay un choque. La configuración del servidor del equipo está en punto eme ce pe punto json, que va a git. El token no puede ir ahí: lo vería cualquiera que pueda leer el repositorio.

La solución es la expansión de variables de entorno. En punto eme ce pe punto json puedes escribir el nombre de una variable entre llaves, con el dólar delante, y Claude Code lo sustituye por el valor que esa variable tiene en tu entorno. En el fichero solo queda la referencia. El valor lo pone cada persona en su máquina.

Sigamos el viaje de la credencial. Ana tiene tienda token en su entorno. Abre Claude Code en el repositorio. Claude Code lee punto eme ce pe punto json, encuentra la referencia en el campo env y la cambia por el valor de Ana. Al arrancar el servidor, se la pasa como variable de entorno. Y el servidor la lee de ahí, sin saber de dónde vino.

En nuestra prueba local, con el token, el servidor contesta. Sin él, la herramienta devuelve un error que dice qué falta y qué hacer: definir tienda token en tu entorno antes de abrir Claude. Es un error pensado para que quien lo lea sepa qué hacer, como vimos en el vídeo ocho. Y el servidor da el mismo error si le llega la referencia sin sustituir; ahora vemos cuándo pasa eso.

La referencia vale en cinco campos de un servidor: el comando, los argumentos, las variables de entorno, la dirección y las cabeceras. Y tiene dos formas. La simple, que acabamos de ver. Y otra con un valor por defecto detrás de dos puntos y un guion, que se usa si la variable no existe. Sirve también para lo que cambia de una máquina a otra, como las rutas.

En la tienda la usamos para el intérprete de Python, que cada persona puede tener en un sitio distinto. Si alguien define la variable tienda python con la ruta del suyo, Claude Code arranca el servidor con ese. Si no la define, se usa el valor por defecto, python tres. El fichero es el mismo para todo el equipo, y cada máquina pone lo suyo.

¿Qué pasa si alguien clona el repositorio y no tiene la variable? El servidor se carga igual, pero recibe el texto de la referencia sin sustituir, y Claude Code avisa en la lista de servidores y en el comando eme ce pe. Por eso nuestro servidor trata ese texto como un token que falta. Si la variable existe pero está vacía, cuenta como definida. Mira esa lista después de clonar.

Una nota para quien use un servidor remoto, de los que se conectan por una dirección web. En la dirección y en las cabeceras de un servidor remoto, Claude Code lee vacías sus propias credenciales y las de tu proveedor de nube, como la clave de la API de Anthropic. Así, un repositorio no puede mandarle tus credenciales a un servidor que él elige. Si de verdad quieres pasarle una, la copias a una variable con un nombre tuyo.

Y en los alcances local y de usuario, el valor puede ir escrito en la propia configuración, como hizo Ana con su token de pruebas, porque ese fichero está en su carpeta personal y no viaja por git. La regla que hay debajo de todo es la misma: lo que se comparte lleva referencias; los valores, cada uno en su máquina.

**6 · Lo que Claude ve de un servidor**

Con los servidores conectados, ¿qué ve Claude? La guía de la certificación dice que las herramientas de todos los servidores se descubren al conectar y que el agente las tiene todas a la vez. Una parte sigue siendo verdad: todas las herramientas comparten un mismo catálogo, y Claude Code no pone un límite fijo por servidor.

Lo que ha cambiado es cuándo entran. A noviembre de dos mil veintiséis, la búsqueda de herramientas, tool search, está activa por defecto en Claude Code. Al empezar la sesión solo se cargan los nombres de las herramientas eme ce pe y las instrucciones de cada servidor. La definición completa de una herramienta llega cuando Claude la busca porque la necesita. Y los servidores conectan en segundo plano.

La ventaja es que añadir servidores apenas ocupa contexto. La consecuencia es que lo poco que se ve de entrada pesa mucho. Al principio, Claude solo tiene los nombres de tus herramientas y las instrucciones del servidor para decidir si las busca. Y cuando busca, la búsqueda mira las descripciones. La documentación pide que las instrucciones digan qué tareas resuelve el servidor, cuándo buscar sus herramientas y qué puede hacer.

Veamos qué pasa si no lo cuidas. Ana pregunta: ¿qué pedidos de Marta Ruiz siguen sin entregar? La herramienta de la tienda tiene una descripción de dos palabras: busca pedidos. Claude tiene también sus búsquedas de serie. Y en el repositorio hay un fichero de pedidos inventados para los tests, y en él sale una Marta Ruiz.

Lo que se espera, y no lo hemos ejecutado, es que Claude pueda tirar por lo que conoce: buscar Marta Ruiz en los ficheros, encontrar el de los tests y contestar con un pedido que no existe. La herramienta buena estaba ahí, pero su descripción no decía por qué era mejor que buscar en los ficheros.

El arreglo está en la descripción, con lo que vimos en el vídeo siete. Empieza por las palabras que se buscarían: pedidos reales de un cliente, en vivo. Dice cuándo usarla, con un ejemplo. Dice por qué no buscar en el repositorio: los pedidos de los tests son inventados. Dice qué devuelve, también cuando no hay nada. Y remite a la otra herramienta para buscar por número.

Y lo mismo en las instrucciones del servidor: pedidos reales de la tienda; busca estas herramientas para cualquier pregunta sobre pedidos, envíos o devoluciones de un cliente; el repositorio no tiene esos datos. Con la búsqueda de herramientas activa, esas instrucciones son lo primero que Claude lee del servidor.

Hay un límite que conviene saber. Claude Code corta las instrucciones del servidor y la descripción de una herramienta que se carga de entrada a los cuatro mil noventa y seis caracteres. Las que se cargan por búsqueda llegan a dieciséis mil trescientos ochenta y cuatro. Pero la búsqueda solo mira la parte que cabe en el límite corto. Por eso lo importante va al principio.

Esto es lo que pide la guía: mejorar las descripciones de las herramientas eme ce pe para que el agente no prefiera una integrada, como la búsqueda de texto, a una herramienta eme ce pe más capaz. La documentación no lo dice con esas palabras; es el razonamiento de la guía, y encaja con lo que acabamos de ver. Que la descripción nueva lo arregle es lo que esperamos, no algo medido.

Los servidores ofrecen otra cosa además de herramientas: recursos. Un recurso no hace nada; es un dato para leer, como un fichero, el esquema de una base de datos o una política. Cada uno tiene una dirección única y lleva un nombre, una descripción y un tipo de contenido. La especificación dice que los recursos los maneja la aplicación anfitriona: ella decide cómo meterlos en el contexto.

La tienda ofrece dos: la política de devoluciones y el esquema de un pedido. En Claude Code, al escribir una arroba te aparecen junto a los ficheros. Si citas uno, con arroba, el nombre del servidor, dos puntos y la dirección del recurso, Claude Code lo trae y lo adjunta a tu mensaje. Además, Claude recibe dos herramientas, una para listar los recursos y otra para leerlos. Con claude guion pe, la cita se queda en texto.

¿Para qué sirve esto? Para enseñar un catálogo. Sin el esquema, si Claude quiere saber qué campos tiene un pedido, lo más probable es que llame a buscar pedido con un número cualquiera y mire lo que sale, quizá varias veces. Con la lista de recursos delante, ve qué datos hay y lee justo el que necesita: aquí, seis campos explicados.

Es la razón que da la guía: que el agente sepa qué datos hay sin tener que explorar a base de llamadas. Ten en cuenta que la documentación no cuantifica ese ahorro. Lo que sí está claro es la idea: un índice barato de leer, en lugar de pruebas a ciegas.

Queda una última decisión: ¿escribes tu propio servidor o usas uno que ya existe? Para integraciones estándar ya hay servidores hechos. La web de eme ce pe mantiene unos servidores de referencia, como uno para trabajar con git, y un registro con servidores publicados por empresas y por la comunidad. La documentación de Claude Code remite además a un directorio de conectores revisados que se añaden con claude eme ce pe add.

Con un aviso: antes de conectar un servidor, comprueba que te fías de él. Uno que trae contenido de fuera te expone a la inyección de instrucciones. La guía lo resume así, y es buena regla: para lo estándar, un servidor ya hecho; los propios, para los flujos de tu equipo. En la tienda, el servidor de git es ya hecho y va en el alcance de usuario de Ana. Los pedidos solo los conoce la tienda: ese servidor lo escribe el equipo y va en el proyecto.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Busca por contenido con Grep y por nombre con Glob, aunque en Mac y Linux pasen por la terminal. Si un texto se repite, dale más contexto a Edit o usa replace all; reescribir el fichero entero es la última salida. Los servidores eme ce pe tienen tres alcances, y lo del equipo va en punto eme ce pe punto json con las credenciales por variable. Y lo que Claude ve primero de un servidor son sus instrucciones y los nombres de sus herramientas, y la búsqueda las encuentra por su descripción: escribe las tres cosas para que compitan con las búsquedas de serie.

Tres preguntas para comprobar que lo tienes. Una: quieres cambiar una línea que aparece tres veces en un fichero, pero solo la segunda; ¿qué le pasas a Edit? Dos: un compañero prueba un servidor nuevo solo en este repositorio y no quiere que le llegue a nadie; ¿en qué alcance va, y en qué fichero queda? Tres: buscas quién usa una función y te sale un fichero que la reexporta; ¿qué haces antes de dar la lista por buena?

La práctica. Coge un repositorio tuyo y escribe un servidor eme ce pe pequeño, con una herramienta y un recurso. Ponlo en punto eme ce pe punto json con su token por variable, abre Claude Code y aprueba el servidor. Después haz una pregunta que también se pueda contestar buscando en los ficheros, y mira qué elige Claude. Cambia la descripción y repite.

En el siguiente vídeo seguimos con lo que viaja por git: claude punto eme de, dónde poner cada instrucción para Claude Code, y las reglas que solo se cargan cuando Claude toca ciertas rutas.

</details>

