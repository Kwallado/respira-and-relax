# Respiración: apnea y sueño

Página web sencilla para guiar la respiración, con dos prácticas:

- **Apnea**: ciclos de respiración lenta con retención, con los pulmones llenos o vacíos. Se pueden ajustar los tiempos, el número de respiraciones y la duración total.
- **Dormir**: sesión de 10 minutos con cuencos tibetanos de fondo y un ritmo que se va alargando para ayudar a conciliar el sueño. Incluye los programas *Hacia el sueño*, *4-7-8* y *Lenta 5-5*, un sonido de ola que sigue la respiración, una voz guía opcional y atenuación de pantalla.

La app está en `index.html`; `manifest.webmanifest`, `sw.js` y los iconos permiten instalarla en el móvil y usarla sin conexión. El sonido se genera en el propio navegador con Web Audio, así que no hace falta ningún archivo de audio.

## Publicarla con GitHub Pages

1. Crea un repositorio público en GitHub y sube todos los archivos sueltos (sin carpeta).
2. Ve a **Settings → Pages**.
3. En *Source*, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. Al cabo de un minuto la página estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

Para abrir directamente una pestaña, añade `#apnea` o `#dormir` al final de la dirección.

## Instalarla en el móvil

Abre la dirección en Chrome, pulsa el menú ⋮ y elige **Instalar app**. Ábrela una vez con conexión; después funciona también sin internet. Si mantienes pulsado el icono, aparecen accesos directos a *Apnea* y *Dormir*.

## Uso local

Abre `index.html` con doble clic en cualquier navegador moderno.

## Aviso

Haz los ejercicios siempre sentado o tumbado, nunca en el agua ni conduciendo. Si notas mareo, vuelve a respirar con normalidad.
