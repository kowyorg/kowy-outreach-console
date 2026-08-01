# KOWY — Outreach Console

### → **[Abrir la consola](https://kowyorg.github.io/kowy-outreach-console/)**

Consola de contacto por WhatsApp para las listas de prospectos de KOWY.
Un solo archivo HTML: sin instalación, sin servidor, sin build. Se abre en cualquier navegador
y funciona igual en computadora o celular.

En el celular conviene agregarla a la pantalla de inicio (**Compartir → Agregar a inicio**);
queda como una app.

> **Ningún dato de clientes vive en este repositorio, aunque sea público.**
> La consola lee el CSV desde su propia computadora cuando usted lo sube, y todo — contactos,
> estados, notas — se queda en el navegador de cada quien (`localStorage`). Nada viaja a internet
> ni a GitHub. Las listas de prospectos están bloqueadas por [`.gitignore`](.gitignore), que niega
> todo por defecto y solo deja pasar los archivos de la consola.

---

## Cómo se usa

1. Abrir `kowy-outreach-console.html`.
2. Soltar un CSV. La consola detecta sola qué tipo de lista es.
3. Llenar las variables de la campaña (su nombre, link de ejemplo…) una sola vez.
4. Elegir un segmento — por ejemplo **🔥 Oro** — y trabajar la **Cola**: un negocio a la vez,
   botón grande, y avanza solo al siguiente.

El mensaje se arma con los datos reales de cada negocio, así que no suena a plantilla.

---

## Playbooks

La consola compara los encabezados del CSV contra cada playbook y escoge el que mejor calce.
Cada playbook define qué columna es el nombre, cuál el teléfono, qué segmentos existen y qué dice
el mensaje.

| Playbook | Para qué lista | Detecta por |
|---|---|---|
| **Negocios locales** | Web / SEO / Google Business | `grupo`, `gbp_sin_reclamar`, `negocio`, `estado_web`… |
| **Tours 3D** | Inmobiliarias y agentes | `agency`, `profile_url`, `role_or_area`… |
| **Genérico** | Cualquier CSV | se usa cuando ninguno calza |

Para agregar un tipo de lista nuevo, se agrega una entrada al objeto `PLAYBOOKS` dentro del HTML.
No hay columnas quemadas en ningún otro lado.

---

## Sintaxis del mensaje

| Se escribe | Hace |
|---|---|
| `{negocio}` | Pone el valor de esa columna |
| `{ciudad\|su zona}` | Usa la columna, y si viene vacía usa el texto alterno |
| `{?gbp_sin_reclamar}…{/}` | Solo aparece si esa columna trae valor |
| `{?estado_web=SIN SITIO WEB}…{/}` | Solo aparece si la columna es igual a ese valor |
| `{?posible_dueno}Hola {posible_dueno}{\|}Hola, buenas{/}` | Si hay dueño lo saluda por nombre, si no usa el saludo genérico |

Un negocio sin sitio web y uno con sitio roto reciben mensajes distintos desde **una sola plantilla**.

---

## Trabajar la lista entre dos personas

El botón **Dividir lista** reparte los contactos filtrados alternando uno a uno —así a nadie le
toca la mitad floja— y descarga un CSV por persona. Cada quien abre su propia copia de la consola
y sube su archivo.

El avance se guarda en el navegador de cada quien (`localStorage`), **no se sincroniza entre
personas**. Por eso dividir la lista es lo que evita que dos escriban al mismo negocio.

---

## Detalles que importan

- **El estado va pegado al negocio**, no al número de fila: usa el place ID de Google, luego el
  teléfono. Puede reordenar o volver a subir el CSV sin perder qué ya contactó.
- **Límite diario** (40 por defecto): WhatsApp empieza a bloquear números que abren muchos chats
  nuevos seguidos.
- **Estados**: Sin contactar → Enviado → Respondió → Interesado → Cliente 🎉 / Descartado, con nota.
- **Exportar** devuelve el CSV completo más el estado, la nota y el mensaje de cada fila.

---

## Requisitos

Cualquier navegador moderno. La tipografía (Inter Tight) se carga de Google Fonts; sin internet
cae a la del sistema y todo lo demás sigue funcionando.
