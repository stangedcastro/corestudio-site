# Core Studio — sitio

Sitio estático (HTML/CSS/JS, sin build). Adaptación del portfolio de Thomas Stange,
rebrandeado para Core Studio.

## Archivos

- `index-v2.html` — **versión activa** (ver más abajo). Light/dark mode, aurora, floating nav.
- `index.html` — versión anterior, conservada como referencia.
- `project/*.html` — 6 páginas de proyecto (Tonka, Colmegna, Olliwanders, El Autec, Even Oats, La Huella)
- `project/project.css` — estilos de las páginas de proyecto
- `assets/` — logos e imágenes (`assets/work/*.webp`, `assets/projects/*/`)

## Cómo verlo
Abrir `index-v2.html` en el navegador. No requiere servidor ni dependencias.

## Deploy sugerido
Cualquier hosting estático: Vercel, Netlify o GitHub Pages.
Subir el contenido de esta carpeta tal cual. Asegurarse de que `index-v2.html` sea el entry point (renombrar a `index.html` antes de subir o configurar el root en el hosting).

---

## Changelog

### 2026-06-12 — handoff Tiago
Cambios aplicados sobre `index-v2.html`:

- **Nav → floating dock** — la barra fija de ancho completo se convierte en una píldora centrada flotante (`border-radius: 999px`, `max-width: 900px`, `top: 20px`). Efecto glass conservado (`backdrop-filter: blur(22px)`).
- **Botones redondeados** — todos los `.btn` pasan de `border-radius: 0` a `border-radius: 10px`. `.plan-badge` pasa a `border-radius: 999px`. `.cta-final .arrow` pasa a `border-radius: 13px`. `.theme-toggle` pasa a `border-radius: 999px`.
- **Hero sin clipping** — se elimina `overflow: hidden`, `position: relative / isolation: isolate` y los pseudo-elementos `::before`/`::after` del hero. El bloque oscuro se mantiene con `background: #060010` directo sobre `.band-dark`. El efecto de fusión con la página se logra vía `box-shadow` descendente, sin recortar la aurora.
- **Tonka cover** — la imagen de la grilla de trabajo pasa de `assets/work/tonka.webp` a `assets/projects/tonka/hero.webp` (mockup fotografiado).
- **Aurora WebGL background** — se porta el efecto aurora del proyecto `design-lab` (`10_STUDIO_0101/01_Projects/design-lab/index.html`) como canvas fijo en z-index 0, detrás de todo el contenido. Simplex noise + color ramp en WebGL2. La opacidad se controla por tema vía CSS (`--aurora-op: 0.14` en light, `0.22` en dark).
- **Customizador de aurora** — botón píldora fijo en esquina inferior derecha (`aurora ✦`) que abre un panel glass con tres sliders (velocidad, alcance/amplitud, blend) y cuatro paletas de color (Violeta, Océano, Esmeralda, Ámbar). El panel se cierra al hacer click fuera.
- **Sincronización aurora ↔ tema** — al cambiar entre light y dark, la paleta de aurora cambia automáticamente (dark → Violeta, light → Océano). Ambas se pueden sobreescribir manualmente desde el panel.
- **Tarjetas de planes redondeadas** — `.plan` pasa a `border-radius: 16px`. `.statement` pasa a `border-radius: 20px`. `.proc` y `.stats` pasan a `border-radius: 16px` y `12px` respectivamente.
- **Grid de portfolio redondeado** — `.pg-thumb` pasa a `border-radius: 12px`.

---

## Autoría / uso
© Thomas Stange. El diseño, los efectos visuales y el código de interacción son
propietarios. No reutilizar el código de animación/efectos fuera de corestudio.ar
sin autorización.
