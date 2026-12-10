# Gaia Video · formulario de pedido

Diseño y lógica del formulario "Gaia Video · Pedido" que usa la habilidad **gaia-video** de Gaia Amazonas en Claude.

El chat carga estos archivos desde jsDelivr, así el formulario aparece en segundos:

- `gaia-form.css`: estilos (colores Gaia, modo claro y oscuro).
- `gaia-form.js`: arma el formulario, valida y envía el pedido al chat.
- `gaia-plan.css` y `gaia-plan.js`: pantalla "Plan del video" para revisar y ajustar las escenas antes de montar.

No contiene videos, datos ni información interna. Los archivos se generan con
`python scripts/generar_formulario.py --cdn <carpeta>` dentro de la habilidad; no se editan a mano.
Cada cambio se publica con una etiqueta nueva (v1.0.1, v1.1.0…) y se actualiza `referencias/cdn.json` en la habilidad.
