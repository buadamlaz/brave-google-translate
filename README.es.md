![Haz clic derecho y traduce toda la página. Traducción de páginas completas con Google para Brave.](screenshots/hero.png)

# Traductor de Google para el navegador Brave

[English](README.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · **Español** · [Português (Brasil)](README.pt-BR.md)

**Haz clic derecho en cualquier página de Brave y tradúcela entera con el Traductor de Google.** La página se queda donde está: misma dirección, mismo diseño, misma sesión. Solo cambia el idioma.

**[Descargar](https://github.com/buadamlaz/brave-google-translate/releases)** · [Instalación](#install) · [Privacidad](#privacy)

Esta es una versión modificada de la [extensión oficial del Traductor de Google](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb) (basada en la versión 2.0.18). La extensión oficial deja la traducción de páginas en manos del traductor integrado de Chrome, que Brave sustituye por su propio Brave Translate. Esta versión añade a la extensión la traducción de páginas completas con Google.

## Traducir toda la página

**1. Haz clic derecho en una zona vacía y elige *Translate page with Google*.**

![Menú contextual con la opción Translate page with Google resaltada](screenshots/right-click-menu.png)

**2. La página se traduce ahí mismo.** Los enlaces siguen funcionando aunque cambie el orden de las palabras.

| Antes | Después |
|---|---|
| ![Página en español antes de la traducción](screenshots/page-original.png) | ![La misma página traducida al inglés](screenshots/page-translated.png) |

**3. Sigue bajando.** El resto se traduce a medida que llegas, así que en páginas largas puedes empezar a leer sin esperar.

**4. ¿Quieres el original?** Haz clic en *Show original* en la esquina y el texto vuelve a su estado inicial.

También funciona con:

- **Contenido que se carga después,** como comentarios nuevos o muros infinitos.
- **Páginas en las que has iniciado sesión.** Nada se abre a través de un sitio intermediario.
- **Código y campos de texto.** No se tocan, así que tus borradores y los ejemplos de código quedan intactos.

<sub>Las capturas de las páginas son reales. El menú contextual es un dibujo ilustrativo. Las opciones de menú que añadimos solo están en inglés y turco.</sub>

## Traducir el texto seleccionado

Selecciona un texto, haz clic derecho y elige *Translate selected text*. El icono que aparecía con cada selección ya no está, y la ventana de traducción admite ahora hasta 1000 caracteres en lugar de 250. Los textos más largos se abren en el Traductor de Google.

| Texto seleccionado | Ventana de la barra de herramientas |
|---|---|
| ![Ventana de traducción junto al texto seleccionado](screenshots/selection.png) | ![Ventana de la barra de herramientas con una traducción](screenshots/popup.png) |

<a name="privacy"></a>
## Cambios de privacidad

No encontramos analíticas ni seguimiento publicitario en la extensión oficial, pero compartía más de lo necesario para traducir. Eliminamos lo siguiente:

| Extensión oficial | Esta versión |
|---|---|
| Las solicitudes de traducción y audio revelan en qué sitio estás | Se envían en segundo plano, sin el nombre del sitio |
| Las traducciones de la ventana de la barra envían una cookie de Google (`NID`) | No se envía ninguna cookie |
| Al hacer clic en el icono se envía enseguida el texto seleccionado | El texto solo se copia en el cuadro; no se envía nada hasta que pulsas Intro |
| La fuente de la ventana y el icono de cerrar se cargan desde Google | Ya no se descargan |

Lo comprobamos registrando las solicitudes de red de la extensión en Brave. Al navegar, escribir y seleccionar texto no se envió nada.

**Lo que Google sigue recibiendo:** el texto que traduces, tu dirección IP y el hecho de que la solicitud viene de una extensión. Si se abre una pestaña del Traductor de Google, se aplican las cookies normales de Google. No traduzcas contraseñas, páginas bancarias ni mensajes privados.

<a name="install"></a>
## Instalación

1. Descarga el zip desde [Releases](https://github.com/buadamlaz/brave-google-translate/releases) y descomprímelo en una carpeta permanente.
2. Abre `brave://extensions` y activa el **Modo de desarrollador** (Developer mode).
3. Haz clic en **Cargar descomprimida** (Load unpacked) y elige la carpeta que contiene `manifest.json`.
4. Desactiva la extensión oficial del Traductor de Google si la tienes.
5. Abre las opciones de la extensión, elige tu idioma y guarda.
6. Recarga las pestañas que ya estaban abiertas.

No hay actualizaciones automáticas. Para actualizar, sustituye los archivos y haz clic en el icono de recargar en `brave://extensions`.

### Opcional: ocultar la opción de traducción propia de Brave (Windows)

Puede seguir en el menú aunque Brave Translate esté desactivado en los ajustes. Ejecuta esto en PowerShell **como administrador**:

```powershell
reg add "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /t REG_DWORD /d 0 /f
```

Después abre `brave://policy` y haz clic en el botón para volver a cargar las políticas (Reload policies). Es posible que Brave indique que tu organización administra el navegador; el motivo es esta política. Para deshacerlo:

```powershell
reg delete "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /f
```

## Limitaciones conocidas

- No se traduce el texto dentro de imágenes, marcos incrustados (iframes) ni páginas `brave://`.
- Hay que volver a traducir cada página nueva desde el menú.
- La traducción de páginas usa una dirección gratuita de Google sin garantías. Si ves `HTTP 429`, espera un poco y haz clic en *Try again*.

## Código fuente y licencia

El código que escribimos es de código abierto bajo la [licencia MIT](LICENSE): `sayfa_cevir.js` (traducción de páginas), `sayfa_arka.js` (menú y solicitudes en segundo plano) y nuestros cambios en otros archivos. Los bloques nuevos añadidos a los archivos originales están marcados con `EK`.

**La licencia MIT no cubre los archivos de Google.** El resto del código, los iconos y el nombre Google Translate pertenecen a Google LLC. No encontramos ninguna licencia de código abierto en el paquete oficial.
