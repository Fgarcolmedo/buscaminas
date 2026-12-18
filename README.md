# Buscaminas

Buscaminas minimalista con estética Apple, para móvil, iPad y escritorio.
Es una página web estática: no necesita servidor, ni instalación, ni cuentas de pago.

## Subirlo a GitHub (gratis, en 5 minutos)

1. Entra en [github.com](https://github.com) y pulsa **New repository**.
   Ponle un nombre (por ejemplo `buscaminas`), márcalo como **Public** y pulsa **Create repository**.
2. En el repositorio nuevo, pulsa **uploading an existing file**.
3. **Arrastra todo lo que hay dentro de esta carpeta** (`index.html`, `manifest.webmanifest`, `sw.js` y la carpeta `icons`) a la ventana del navegador.
   Importante: arrastra el *contenido*, no la carpeta contenedora, para que `index.html` quede en la raíz.
4. Pulsa **Commit changes**.
5. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa **Save**.
6. Espera uno o dos minutos. Tu juego estará en:
   `https://fgarcolmedo.github.io/buscaminas/`

## Instalarlo como app

- **iPhone / iPad (Safari):** botón Compartir → **Añadir a pantalla de inicio**.
- **Android (Chrome):** menú ⋮ → **Instalar app** (o *Añadir a pantalla de inicio*).
- **Escritorio (Chrome / Edge):** icono de instalar en la barra de direcciones.

Una vez instalado funciona también sin conexión.

## Cómo se juega

- **Móvil / iPad:** toca para descubrir, mantén pulsado para poner bandera. El botón de modo invierte los gestos.
- **Escritorio:** clic para descubrir, clic derecho para poner bandera.
- Tocar un número ya descubierto con todas sus banderas puestas abre las casillas vecinas.
- La primera casilla nunca tiene mina.

## Notas

- **Vibración:** funciona en Android y, en iPhone, en las versiones recientes de Safari. Se puede desactivar en Ajustes.
- **Actualizar el juego:** sustituye los archivos en GitHub. Si cambias algo y no lo ves, cierra la app y vuelve a abrirla.
- Tema claro, oscuro o automático, y récords por dificultad, se guardan en el propio dispositivo.
