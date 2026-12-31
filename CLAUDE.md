# Linktree y QR de rótulos (repositorio qr)

Página pública de enlaces de MH Finance Costa Rica en https://mhfinancecr.github.io/qr/ (GitHub Pages). **Todo lo que está aquí es público.**

- `index.html`: Linktree (WhatsApp, Facebook, Instagram, correo y, de último, «Propiedades disponibles»).
- QR de rótulos: cada rótulo físico abre `?r=NÚMERO`. La página busca en `mh-fichas/rotulos.json` a qué ficha apunta ese rótulo y **abre esa ficha de una vez** (desde 24 dic 2026, decisión de Mario; antes mostraba una tarjeta intermedia). La dirección lleva `utm_source=rotulo&utm_medium=qr&utm_campaign=R-NN` para ver en Google Analytics cuánta gente llega por rótulo.
- Si el rótulo está libre, la ficha está retirada (`<meta name="mh-estado">`), tiene etiqueta VENDIDO/ALQUILADO o no hay señal, quedan los enlaces de siempre.
- En los rótulos solo se muestran Facebook e Instagram (no TikTok ni LinkedIn). El catálogo va de último a propósito.
- Probar en navegador antes de publicar; publicar en `main` con un mensaje claro en español.
- El usuario escribe en español de Costa Rica (voseo) y no es programador: explicar en palabras simples.
- **Diseño (desde 24 dic 2026):** mismo estilo de www.mhfinancecr.com (Plus Jakarta Sans, azul #1D1F3F, rojo #B3132E, coral #FF5A6B, fondo #F8F5F1; foto `fondo-900/1920.webp` en el encabezado). Sin dorado ni el rojo viejo.
- Imagen para compartir: `og-linktree-4.jpg` (1200×630, menos de 300 KB). Si se cambia, usar un **nombre nuevo**: WhatsApp guarda la anterior.

## Logo (desde 30 dic 2026, aprobado por Mario y su diseñador)
- Trazos nuevos en `LOGO_PATH` y `MHP` (`M` = la M con FINANCE, `H`, `WHITE` = M + espacio + H), con `viewBox="0 0 677 727"` y `translate(0,727) scale(0.1,-0.1)`. No redibujarlos, no quitarle las patas a la M ni redondear las puntas de la H.
- Colores exactos: M y FINANCE `#21234C`, H `#6E1C1E`; en blanco, todo `#FFFFFF`. Nada dorado en el logo ni en los íconos.
- El monograma va **siempre con FINANCE**. Única excepción: `favicon.svg` (pestaña del navegador).
- Las fichas para corredores (`-c`) no llevan marca.
- Imagen para compartir con el logo nuevo: `og-linktree-4.jpg` (30 dic 2026). Las anteriores se dejan.
- **Desde el 31 dic 2026 la página de enlaces es https://www.mhfinancecr.com/enlaces/** (repo mh-fichas, `enlaces/index.html`, copia de esta sin la parte de rótulos). Esta dirección sin `?r=` lleva allá; con `?r=NÚMERO` sigue abriendo la ficha del rótulo, y si está libre muestra los enlaces aquí mismo. Si cambia un enlace o el diseño, cambiarlo en las dos.
