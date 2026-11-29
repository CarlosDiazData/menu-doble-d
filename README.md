# Menú Editorial — Turno Día y Turno Noche

Menú digital responsivo (listo para celular/QR) e imprimible a **2 páginas tamaño Carta** (`8.5in × 11in`), diseñado para restaurante en Puebla:

- **Página 1 — Turno Día (`12:00 a 16:30 hrs`)**: Comida Corrida tradicional.
- **Página 2 — Turno Noche (`18:00 a 22:30 hrs`)**: Burgers, Hot Dogs & Wings.

## Ver en línea

- **Menú en vivo (GitHub Pages)**: https://carlosdiazdata.github.io/menu-doble-d/

## Cómo editar precios, datos y platillos

Todo el menú vive en un único archivo autocontenido: [`menu.html`](./menu.html).

1. **Edición rápida (`MENU_CONFIG`)**: al final de `menu.html` puedes llenar `businessName`, `phone`, `socialsAddress`, `paymentMethods` y los valores dentro de `prices`. Mientras queden en `""`, se conserva el texto escrito en el HTML.
2. **Edición directa**: cada sección está delimitada con comentarios `<!-- ===== EDITAR: ... ===== -->` para modificar platillos, guisados o descripciones.

## Exportar a PDF tamaño Carta

1. Abre `menu.html` en Chrome o Edge y presiona **Imprimir / PDF** (`Ctrl + P`).
2. Selecciona **Tamaño: Carta (Letter)**, **Márgenes: Ninguno** y activa **Gráficos de fondo**.
