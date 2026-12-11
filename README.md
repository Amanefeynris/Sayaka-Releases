# Sayaka

App local de anime para Windows 10/11. Se ejecuta en una ventana nativa con WebView2 y cuenta con actualizaciones automáticas.

## Instalación

1. Descarga **`Sayaka-win-Setup.exe`** desde la sección [Releases](../../releases/latest).
2. Ejecuta el instalador (si Windows SmartScreen muestra una advertencia por falta de firma digital, selecciona *Más información* → *Ejecutar de todas formas*).
3. Abre **Sayaka** desde el menú Inicio.
4. En **Ajustes**, configura tu conexión con **qBittorrent** y tu proveedor de búsqueda.

> **Datos y modo portable:** Tus ajustes y seguimiento se guardan en `%APPDATA%\Sayaka` para que las actualizaciones nunca los sobrescriban. Si prefieres una instalación portable, define la variable de entorno `SAYAKA_DATA_DIR` antes de abrir la aplicación.

## Funciones principales

* **Home:** Continuar viendo, temporada actual y tu lista de AniList.
* **Search:** Búsqueda en AniList filtrada por título.
* **Ficha de anime:** Lista de capítulos, seguimiento de progreso, búsqueda de fuentes y envío directo a qBittorrent.
* **Ajustes:** Configuración de qBittorrent, fuente, apariencia y comprobación de actualizaciones.

**Nota:** Esta es una aplicación personal desarrollada a medida. La integración de búsqueda está diseñada únicamente para un indexador privado específico compatible y no incluye soporte genérico para trackers públicos.

## Reproductor (Beta)

El reproductor integrado está en fase beta. Si experimentas problemas con video, audio o subtítulos, utiliza el botón **mpv** dentro de la app o abre el archivo descargado con tu reproductor externo favorito.

* **Requisitos opcionales:** `ffmpeg` / `ffprobe` en el `PATH` para el reproductor integrado; `mpv` para reproducción externa directa.

## Actualizaciones

Sayaka comprueba si hay nuevas versiones al iniciar y muestra un aviso en pantalla cuando hay una actualización disponible. La descarga e instalación solo se realizan cuando tú lo confirmas.
