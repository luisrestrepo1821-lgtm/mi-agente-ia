# Mi agente de IA, sin programar

Un asistente personal para correos, agenda, tareas de la casa y documentos. **Siempre pide permiso antes de cambiar algo.**

Hay dos formas de probarlo:

| | Demo en el navegador | Agente con IA real |
| --- | --- | --- |
| Qué necesitas | Nada, solo abrir el enlace | La app de Claude y un plan de pago |
| Cómo responde | Con reglas fijas y datos inventados, sin IA | Con Claude, usando tus propias palabras |

## Demo en el navegador

Abre [la demo](https://luisrestrepo1821-lgtm.github.io/mi-agente-ia/), o descarga la carpeta y haz doble clic en `index.html`.
Pulsa **Probar la demo**, elige "Responde el correo de Marta" y decide si apruebas la respuesta.
No se envía ningún correo. Los cambios se guardan solo en tu navegador, y **Reiniciar** los borra.

## Agente con IA real

Necesitas la [aplicación de Claude para computador](https://code.claude.com/docs/en/desktop-quickstart) y un [plan de pago](https://claude.com/pricing).

1. En esta página, pulsa **Code** y luego **Download ZIP**. Descomprime el archivo.
2. En la aplicación de Claude, entra en la pestaña **Code**.
3. Elige **Local**, abre la carpeta que descomprimiste y elige el modo **Manual**.
4. Escribe `¿Qué tengo para hoy?` y después `Agrega café a la lista de compras`.
5. Para verlo en el portal, abre `index.html`, elige **Mi carpeta** y selecciona esta misma carpeta.

El portal lee la carpeta sin cambiarla y sin enviarla a ningún lugar. Los permisos se aprueban en Claude.
Se actualiza solo en Chrome y Edge para computador. En Firefox y Safari hay que volver a abrir la carpeta.

## Créalo tú desde cero

En [FRASES.md](FRASES.md) están las frases del video. Tu resultado puede verse distinto.

## Qué hay en la carpeta

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | El portal, con la demo |
| `CLAUDE.md` | Las instrucciones y reglas del agente |
| `.claude/settings.json` | El candado que obliga a pedir permiso |
| `agenda.md`, `compras.md`, `pendientes.md` | Tu día y tu casa |
| `correos/`, `borradores/`, `documentos/` | Correos de ejemplo, respuestas preparadas y documentos |

La carpeta `.claude` puede estar oculta en tu computador. Es normal.

## Antes de usarlo con tus datos

- Lo que el agente lee se envía a Claude para procesarlo. No guardes contraseñas ni datos bancarios.
- Lee cada permiso antes de aprobarlo.
- No publiques en GitHub una copia con tu información personal.
