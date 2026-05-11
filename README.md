# CorpGye Puntualidad — Mini App (estática)

Página HTML estática para la mini app de Telegram. Se sirve desde GitHub Pages.

- Captura GPS via `navigator.geolocation` del browser interno de Telegram
- Envía datos al bot via `Telegram.WebApp.sendData()`
- No requiere backend en este host — el backend está en el Apps Script bound al Sheet

## Deploy en GitHub Pages

1. Crear repo público (o privado con plan paid)
2. Subir `index.html` al root
3. Settings → Pages → Source: `main` branch, root folder → Save
4. URL queda: `https://<user>.github.io/<repo>/?tipo=entrada`

El bot envía esa URL en un `inline_keyboard` con `web_app` button.
