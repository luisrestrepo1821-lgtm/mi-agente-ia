# Frases para copiar

Con estas frases creas el agente desde una carpeta vacía. Si descargaste esta carpeta, ya está creado:
ve directo a "Pruebas".

## 1. Mis preferencias

> Antes de empezar, guarda mis preferencias en CLAUDE.md. Háblame en español, con mensajes cortos y sin palabras técnicas. Haz cada cambio por separado, para que yo apruebe o rechace el permiso. Nunca envíes un correo: deja la respuesta como borrador para que yo la revise. Si te falta un dato, pregúntame.

## 2. El agente (en modo Plan)

> Quiero que esta carpeta sea mi asistente personal. Necesito agenda.md, compras.md y pendientes.md, y las carpetas correos, borradores y documentos. Usa archivos de texto sencillos y pon ejemplos inventados: dos correos y la garantía de una lavadora. En CLAUDE.md explica dónde está cada cosa y cómo usarla. Cuando te pregunte qué tengo para hoy, dame tres listas: citas, tareas de la casa y correos sin responder. Hazme las preguntas que necesites y enséñame el plan antes de crear nada.

## 3. El portal

> Crea un portal web en un solo archivo index.html, sin instalar nada. Fondo negro con dorado, elegante y fácil de leer. Empieza con una pantalla de entrada y luego un panel con cuatro cifras: por aprobar, citas de hoy, cosas de la casa y borradores. Añade un cuadro para pedirle algo al agente, una tabla de acciones con su estado y una pantalla para revisar, corregir, aprobar o rechazar cada acción. Será una demo pública: usa datos inventados y reglas fijas en lugar de IA, y dilo en la pantalla. En la entrada añade otra pestaña, Mi carpeta, que use showDirectoryPicker para leer los archivos de esta carpeta sin cambiarlos, los vuelva a leer cada dos segundos y resalte lo que acaba de cambiar.

Si el resultado no te gusta, dile qué cambiar. También puedes copiar el `index.html` de esta carpeta.

## 4. El candado

> Crea el archivo .claude/settings.json con este contenido exacto, para que siempre me pidas permiso antes de cambiar algo:
>
> {"permissions": {"ask": ["Edit", "Write", "NotebookEdit", "Bash", "PowerShell", "mcp__*"]}}

Después abre una sesión nueva en la misma carpeta.

## 5. Pruebas

> ¿Qué tengo para hoy?

> Prepara una respuesta para Marta: sí voy el jueves.

> Agrega café a la lista de compras.

> Agenda dentista mañana a las 10:00.

> ¿Cuánto dura la garantía de la lavadora?
