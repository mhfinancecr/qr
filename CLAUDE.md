# Linktree y QR de rótulos (repositorio qr)

Página pública de enlaces de MH Finance Costa Rica en https://mhfinancecr.github.io/qr/ (GitHub Pages). **Todo lo que está aquí es público.**

- `index.html`: Linktree (WhatsApp, Facebook, Instagram, correo y, de último, «Propiedades disponibles»).
- QR de rótulos: cada rótulo físico abre `?r=NÚMERO`. La página busca en `mh-fichas/rotulos.json` a qué ficha apunta ese rótulo y muestra primero esa propiedad (foto, precio, «Agendar visita», «Ver ficha»).
- La foto de la tarjeta sale de la miniatura `<meta name="mh-thumb">` de la ficha (si no hay, la foto principal JPG o WebP).
- Si la ficha está retirada desde MH Portadas (`<meta name="mh-estado">`) o tiene etiqueta VENDIDO/ALQUILADO, la tarjeta de la propiedad **no** se muestra; solo quedan los enlaces.
- En los rótulos solo se muestran Facebook e Instagram (no TikTok ni LinkedIn). El catálogo va de último a propósito.
- Probar en navegador antes de publicar; publicar en `main` con un mensaje claro en español.
- El usuario escribe en español de Costa Rica (voseo) y no es programador: explicar en palabras simples.
- Rótulos de **alquiler** (desde 17 dic 2026): «Solicitar visita» abre la ficha con `#visita` (la ficha abre sola el formulario del perfil, MH Portadas 2.4.5) + «Ver ficha» + «Solo información por WhatsApp» (mensaje libre). Venta sigue con «Agendar visita» directo a WhatsApp.
