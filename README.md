# Draw.io para Microsoft 365 Copilot Agent Builder

Adaptación de **Draw.io Architecture Studio** de Agents365-ai para crear, editar y revisar diagramas nativos `.drawio` desde un agente declarativo de Microsoft 365 Copilot.

[Descargar el ZIP de importación](https://github.com/cosme73/drawio-skill-agent-builder/releases/latest/download/Agents365-Drawio-Agent-Builder.zip) · [Ver la última versión](https://github.com/cosme73/drawio-skill-agent-builder/releases/latest)

## Importar la skill

1. Descarga `Agents365-Drawio-Agent-Builder.zip` desde Releases.
2. En Agent Builder, abre tu agente y ve a **Configurar → Skills → Agregar**.
3. Sube el ZIP completo. El archivo `SKILL.md` ya está en la raíz del paquete.
4. En **Probar**, pide un `.drawio` editable de un proceso que conozcas y comprueba sus conexiones en el editor. [Guía de Microsoft](https://learn.microsoft.com/en-us/plugins/agent-builder-add-skills)

> Genera un `.drawio` editable de un flujo donde Outlook recibe una solicitud, una automatización revisa si hay adjunto y un aplicativo externo lo almacena. Distingue los sistemas y etiqueta qué pasa por cada flecha. Elige la composición y los colores que ayuden a seguir el proceso.

## Código y procedencia

La adaptación se basa en Agents365-ai `drawio-skill` 3.5.0, revisión `6901378`. Conserva los recursos JSON y usa una copia descomprimida del catálogo de formas para que Agent Builder pueda admitirlo dentro del ZIP. La generación y validación se probaron localmente sin Graphviz ni Draw.io Desktop. La comprobación de importación y ejecución se realiza en la instancia de Agent Builder que vaya a usar la skill. [Código adaptado](skill/SKILL.md) · [Compatibilidad y límites](skill/references/compatibilidad-agent-builder.md) · [Proyecto original](https://github.com/Agents365-ai/drawio-skill/tree/69013785844297f4604f77e2381026702688ea1c/skills/drawio-skill)
