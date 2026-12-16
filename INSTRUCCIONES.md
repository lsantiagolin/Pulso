# Pulso: instrucciones

## Lo que ya está hecho

- **La app completa:** está en `index.html` y funciona en PC y en iPad.
- **Ícono y manifiesto:** sirven para agregarla a la pantalla de inicio del iPad (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png` y `manifest.webmanifest`).
- **Conexión con Spotify:** muestra la canción, el artista, la portada y el progreso, y tiene botones de pausa, anterior y siguiente.
- **Visualizador:** reacciona con el micrófono y, en la PC, también con el audio del sistema. Si no hay sonido, se queda con una animación tranquila. Tiene una demo para probarlo sin conectar nada.
- **8 escenas de líneas finas sobre negro:** Órbita, Eco, Cresta, Plasma, Portada, Polvo, Línea y Espectro.
- **Colores:** pueden salir de la portada de la canción o usar las opciones Espectral y Blanco.
- **Controles:** se ocultan solos. Puedes deslizar para cambiar de escena, poner pantalla completa y activar el cambio automático de escena.
- **`CLAUDE.md`:** es el resumen técnico para que Claude Code siga desde aquí.

## Lo que falta

1. Publicar la app en GitHub Pages.
2. Crear tu app en Spotify for Developers.
3. Conectar Spotify dentro de Pulso.
4. Agregarla al iPad y probarla.

---

## Paso 1. Publicarla en GitHub Pages (gratis)

1. Crea una cuenta en https://github.com si no tienes una.
2. Toca **New repository**. Ponle de nombre `pulso`, déjalo como **Public** y toca **Create repository**.
3. En el repositorio nuevo, toca **uploading an existing file**.
4. Descomprime `Pulso.zip` y arrastra **todos** los archivos. Luego toca **Commit changes**.
5. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, luego la rama **main** y la carpeta **/ (root)**, y toca **Save**.
6. Espera uno o dos minutos. Tu app quedará en:
   `https://TU-USUARIO.github.io/pulso/`

> La página es pública, pero tu sesión de Spotify solo se guarda en tu navegador. Nadie más ve tu música.

## Paso 2. Crear la app en Spotify for Developers

Necesitas una cuenta de **Spotify Premium**, porque Spotify la exige desde febrero de 2026.

1. Entra a https://developer.spotify.com/dashboard con tu cuenta de Spotify.
2. Toca **Create app** y llena los campos:
   - **App name:** Pulso
   - **App description:** Visualizador personal
   - **Redirect URIs:** `https://TU-USUARIO.github.io/pulso/`
     Tiene que ser exactamente igual, con `https` y con la diagonal final. También puedes abrir Pulso, ir a **Ajustes** y copiarla de ahí.
   - **Which API/SDKs are you planning to use:** marca **Web API**.
3. Acepta los términos y toca **Save**.
4. Entra a la app y abre **Settings**. Copia el **Client ID**.

## Paso 3. Conectar Spotify en Pulso

1. Abre `https://TU-USUARIO.github.io/pulso/`.
2. Toca el botón de ajustes, el de arriba a la izquierda.
3. Pega tu **Client ID** y toca **Conectar Spotify**.
4. Acepta los permisos en la página de Spotify. Vas a regresar a Pulso con la sesión iniciada.
5. Pon una canción en Spotify. En unos segundos aparecen el título y la portada.

## Paso 4. Usarla

### En el iPad
1. Abre la dirección en **Safari**.
2. Toca **Compartir** y luego **Agregar a inicio**. Te queda un ícono como de app.
3. Ábrela desde ese ícono y toca **Empezar con micrófono**. Acepta el permiso.
4. Si Spotify suena en la bocina del mismo iPad, puede que iPadOS baje o pause la música al activar el micrófono. Si pasa, pon Spotify en una bocina Bluetooth o en la tele.
5. Si al conectar Spotify desde el ícono no se guarda la sesión, conéctalo una vez desde Safari y prueba otra vez.

### En la PC (Chrome o Edge)
- **Con micrófono:** toca **Empezar con micrófono**.
- **Con el audio de la PC:**
  - En **Windows**, toca **Usar audio de la PC**, elige **Toda la pantalla** y activa **Compartir audio del sistema**.
  - En cualquier sistema, también puedes abrir Spotify en una pestaña de open.spotify.com y elegir esa pestaña con **Compartir audio de la pestaña**.
- Teclas: Espacio para reproducir o pausar, ← → para cambiar de escena, M para el micrófono, A para el cambio automático y F para pantalla completa.

## Si algo falla

| Problema | Solución |
|---|---|
| Spotify dice *INVALID_CLIENT: Invalid redirect URI* | El Redirect URI de Spotify no coincide exactamente con tu dirección. Revisa `https` y la diagonal final. |
| Aparece "Nada sonando" | Pon una canción en Spotify en cualquier dispositivo. |
| Los botones de pausa o siguiente no funcionan | Necesitan Premium y que Spotify esté abierto en algún dispositivo. |
| El visualizador casi no se mueve | Sube la **Sensibilidad** en Ajustes o acerca el iPad a la bocina. |
| No pide el micrófono en el iPad | Revisa **Ajustes del iPad → Safari → Micrófono** y elige **Preguntar** o **Permitir**. |

## Seguir con Claude Code

Abre Claude Code en la carpeta con estos archivos. Leerá `CLAUDE.md` por su cuenta. Puedes pedirle, por ejemplo:

- "Ayúdame a publicar esto en GitHub Pages desde la terminal."
- "Agrega 4 escenas nuevas con el mismo estilo de líneas finas."
- "Optimiza las escenas para que vayan fluidas en el iPad."
