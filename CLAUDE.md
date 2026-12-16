# Pulso: visualizador de música para Spotify (uso personal)

App web de un solo archivo (`index.html`) para PC y iPad. Se publica en GitHub Pages y en el iPad se agrega a la pantalla de inicio.

## Qué hace (ya funciona)
- **Spotify:** inicio de sesión con OAuth PKCE, todo en el navegador y sin servidor. El Client ID se pega en Ajustes y se guarda en localStorage. Consulta `GET /v1/me/player` cada 1.5 s y muestra la canción, el artista, la portada y el progreso. Tiene controles de play, pausa, anterior y siguiente, que requieren Premium.
- **Audio para el visualizador:** micrófono (`getUserMedia` sin cancelación de eco), audio de la PC (`getDisplayMedia` con audio, solo en Chrome o Edge de escritorio) y una demo sintetizada con Web Audio. Ajusta la ganancia sola y, si hay silencio, cambia a una animación tranquila.
- **8 escenas en canvas 2D con líneas finas sobre negro:** Órbita, Eco, Cresta, Plasma, Portada, Polvo, Línea y Espectro.
- **Color:** paleta tomada de la portada, espectral o blanca.
- **Interfaz:** minimalista, inspirada en la app LIQUIDWAVE. Tiene una píldora arriba con el nombre de la escena, botones redondos, la tarjeta de lo que suena abajo a la izquierda y el selector de escenas abajo a la derecha. Los controles se ocultan solos.
- **Otros:** Wake Lock, pantalla completa, gestos (deslizar para cambiar de escena, tocar para ocultar la interfaz) y atajos de teclado.
- **Archivos:** `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png` e `icon-512.png`.

## Restricciones de Spotify que hay que respetar
- Spotify no deja leer su audio, por eso el visualizador depende del micrófono o del audio del sistema.
- Los endpoints Audio Features y Audio Analysis están cerrados para apps nuevas desde noviembre de 2024.
- En Development Mode, el dueño de la app necesita Spotify Premium (cambio de febrero de 2026).
- El Redirect URI debe coincidir exactamente con `location.origin + location.pathname`, por ejemplo `https://USUARIO.github.io/pulso/`, y debe usar https.

## Pendiente
1. Publicarla en GitHub Pages (repositorio `pulso`, rama `main`, carpeta raíz).
2. Crear la app en developer.spotify.com/dashboard con ese Redirect URI y la Web API marcada.
3. Probar en el iPad real: el permiso del micrófono, el inicio de sesión de Spotify al usarla desde la pantalla de inicio, y si iPadOS baja o pausa Spotify cuando el micrófono está activo.
4. Mejoras opcionales: más escenas, pasar las escenas a WebGL si alguna va lenta en el iPad, ajustar la detección de golpes.
