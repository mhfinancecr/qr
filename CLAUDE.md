# Linktree y QR de rótulos (repositorio qr)

Página pública de enlaces de MH Finance Costa Rica en https://mhfinancecr.github.io/qr/ (GitHub Pages). **Todo lo que está aquí es público.**

- `index.html`: Linktree (WhatsApp, Facebook, Instagram, correo y, de último, «Propiedades disponibles»).
- QR de rótulos: cada rótulo físico abre `?r=NÚMERO`. La página busca en `mh-fichas/rotulos.json` a qué ficha apunta ese rótulo y **abre esa ficha de una vez** (desde 24 dic 2026, decisión de Mario; antes mostraba una tarjeta intermedia). La dirección lleva `utm_source=rotulo&utm_medium=qr&utm_campaign=R-NN` para ver en Google Analytics cuánta gente llega por rótulo.
- Si el rótulo está libre, la ficha está retirada (`<meta name="mh-estado">`), tiene etiqueta VENDIDO/ALQUILADO o no hay señal, quedan los enlaces de siempre.
- En los rótulos solo se muestran Facebook e Instagram (no TikTok ni LinkedIn). El catálogo va de último a propósito.
- Probar en navegador antes de publicar; publicar en `main` con un mensaje claro en español.
- El usuario escribe en español de Costa Rica (voseo) y no es programador: explicar en palabras simples.
- **Diseño (desde 24 dic 2026):** mismo estilo de www.mhfinancecr.com (Plus Jakarta Sans, azul #1D1F3F, rojo #B3132E, coral #FF5A6B, fondo #F8F5F1; foto `fondo-900/1920.webp` en el encabezado). Sin dorado ni el rojo viejo.
- Imagen para compartir: `og-linktree-2.jpg` (1200×630, menos de 300 KB). Si se cambia, usar un **nombre nuevo**: WhatsApp guarda la anterior.
