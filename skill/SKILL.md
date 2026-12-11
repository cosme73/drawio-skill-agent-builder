---
name: drawio-skill
description: Crea, edita y revisa archivos .drawio nativos desde procesos, automatizaciones, arquitecturas de nube o ML, código y configuraciones. Úsala cuando se solicite un diagrama editable en Draw.io o diagrams.net, un mapa de integraciones o decisiones, o una revisión de conexiones en un diagrama existente.
---

# Draw.io Architecture Studio para Agent Builder

Adaptación de `drawio-skill` de Agents365-ai. Entrega un archivo `.drawio` editable, generado y validado con el intérprete de código. Las rutas de esta skill son relativas a la carpeta que contiene este `SKILL.md`. Mantén juntos `scripts/`, `data/`, `styles/` y `references/` al ejecutar el código. Usa los scripts suministrados para construir o revisar el diagrama. Escribe el resultado y los temporales en una carpeta de trabajo escribible y entrega los archivos mediante los enlaces de descarga de esa sesión.

## Entiende el proceso y decide la representación

Identifica el propósito, la audiencia, el alcance y las relaciones descritas por el usuario o sus fuentes. Distingue quién ejecuta cada paso, qué sistema interviene, qué dato o evento viaja y qué decisiones, respuestas o excepciones cambian el recorrido. Si una relación no está confirmada y cambia la interpretación, indícala como supuesto o punto pendiente.

Elige la estructura, orientación y estilo a partir de esas relaciones y de la claridad que necesita el lector. Considera carriles si importan los responsables o los traspasos, secuencias si importa el orden de las interacciones y contenedores si importan los límites de sistema, red o entorno. Para arquitecturas complejas considera varias páginas o vistas de una misma arquitectura. Usa [tipos de diagramas](references/diagram-types.md) para decidir y [estilos](references/style-presets.md) para ajustar el lenguaje visual.

Utiliza colores, iconos y etiquetas para transmitir significado cuando ayuden a leer el diagrama. Un sistema externo puede distinguirse mediante un contenedor, un acento cromático o una etiqueta y conservar el icono propio del producto. Elige la composición y la paleta para el caso concreto. Identifica las formas de producto con `python scripts/shapesearch.py "nombre del servicio" --json` y comprueba que el resultado corresponda al servicio. Si solo encuentras coincidencias genéricas, usa una forma clara con el nombre real de la aplicación. Ver [bibliotecas de formas](references/shapes.md).

## Usa la ruta adecuada

| Solicitud | Ruta en Agent Builder |
| --- | --- |
| Descripción, flujo con varios sistemas, carriles, arquitectura o diseño de precisión | Genera directamente XML nativo siguiendo [autoría XML](references/xml-authoring.md). Usa IDs estables, geometría explícita y conectores nativos. |
| Código, Terraform, Kubernetes, Compose, SQL, OpenAPI, AsyncAPI, Protobuf, GraphQL o definición de CI | Usa `scripts/diagramctl.py build` con `--from` explícito cuando convenga. Consulta [modelo intermedio](references/diagram-ir.md) y [utilidades](references/toolbox.md). Para YAML, comprueba que el intérprete tenga PyYAML o usa el JSON equivalente admitido por el importador. |
| Varias vistas de una arquitectura o actualización desde sus fuentes | Usa `diagramctl.py views` o `sync` y escribe una copia. Conserva el diseño manual y los IDs. Lee [modelo intermedio](references/diagram-ir.md). |
| Revisión, rutas, reglas, recorrido guiado o simulación de dependencias | Usa `diagramctl.py inspect`, `query`, `test`, `review`, `story` o `whatif` según [operaciones semánticas](references/semantic-workflows.md). Presenta la simulación como análisis del modelo. |
| Reconstrucción desde una captura o diagrama existente | Consulta [reconstrucción](references/derasterize.md) o [extracción de estilo](references/style-extraction.md) y valida el resultado editable. |

```bash
python scripts/diagramctl.py build modelo.json --from ir -o flujo.drawio
python scripts/validate.py flujo.drawio --score
```

`diagramctl.py` puede escribir el `.drawio` sin Draw.io Desktop. Para archivos con celdas densas, revisa la distribución de respaldo y ajusta el XML si hace falta. Usa Graphviz únicamente si `diagramctl.py doctor` detecta `dot`. Los ejemplos de las referencias para CLI local, Mermaid con Draw.io Desktop, publicación, MCP autónomo o CI se conservan. En la sesión administrada, sigue [compatibilidad de Agent Builder](references/compatibilidad-agent-builder.md) cuando el flujo requiera una herramienta externa o acceso en vivo.

## Revisa y entrega el `.drawio`

1. En cada página, contrasta las relaciones previstas con las flechas del XML. Cada flecha del flujo debe ser una arista con `edge="1"`, `source` y `target` que apunten a los IDs de las formas correctas, y su elemento `mxGeometry`. Distingue la existencia de los anclajes de la corrección del significado. Comprueba condiciones, traspasos entre carriles, retornos y decisiones contra sus fuentes.
2. Ejecuta `scripts/validate.py` y corrige errores. Atiende las advertencias de ramas incompletas, cruces por bloques, solapamientos y rutas que dificulten seguir el flujo. Para auditorías semánticas solicitadas, ejecuta también `diagramctl.py test` con las reglas pertinentes.
3. Inspecciona la vista renderizada cuando dispongas de un renderizador compatible. Sin renderizado, revisa la geometría, las rutas y los textos en XML y describe esa revisión de forma precisa. Respeta los anclajes al editar una ruta y conserva los elementos ajenos al cambio solicitado.
4. Devuelve el enlace al `.drawio` generado y señala los supuestos que importen. Si la interfaz no ofrece la descarga directa para esa extensión, empaqueta el archivo nativo dentro de un ZIP de salida mediante `zipfile`. Para exportaciones nativas a PNG, SVG o PDF, verifica que esté disponible el CLI de Draw.io o usa el `.drawio` y explica cómo exportarlo desde el editor. Evita anunciar una exportación que no se haya generado.
