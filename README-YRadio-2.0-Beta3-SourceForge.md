# YRadio 2.0 Beta 3 — Internet Radio for Linux

**The world on your desktop. One station, one click.**  
**El mundo en tu escritorio. Una emisora, un clic.**

Original application by **fredx181 and contributors** · Enhancements, bilingual help and Debian-family packaging by **PP4MNK**

[English](#english) | [Español](#español)

---

## English

### Rediscover internet radio

YRadio is a lightweight desktop radio player for people who want to listen to music, discover new stations or record their favourite broadcasts without having to leave a web browser open. Its simple, traditional interface puts the emphasis on the radio rather than on the application.

Originally developed by fredx181 for the Puppy Linux community, YRadio has evolved through contributions from several developers. PP4MNK's 2.0 Beta 3 enhancements bring a compact mini player, practical listening tools and bilingual help. This Debian-format edition takes the project beyond Puppy, targeting Debian, Ubuntu and their derivatives, including Vitalinux, with conventional package management.

### What's inside?

- **Listen worldwide:** explore bundled station lists and search Radio Browser by station, country or genre.
- **Your personal collection:** create playlists, save search results, add custom stream URLs and organise favourites.
- **Mini player:** a compact, always-on-top window with Play/Pause, Stop, Record and Volume controls. The main window is restored when the mini player is closed.
- **Recent and last station:** keep up to 100 recently selected stations and return to your last stream. The Recent category refreshes after restarting YRadio.
- **Record broadcasts:** select a station, choose a destination and start recording. MPV provides a fallback recording engine when Streamripper is absent or incompatible; individual-track splitting depends on available stream metadata.
- **Eco mode:** reduces metadata polling and suppresses automatic popups to help minimise background activity.
- **System tray:** playback, preferences, stream information and exit controls in compatible desktop environments.
- **Resilient online search:** bounded requests and alternative Radio Browser hosts.
- **Quick Help:** English and Spanish instructions directly from the Help button.

### What's new in the DEB edition?

The package uses the system's YAD and MPV rather than shipping a Puppy-specific executable. It installs a standard application-menu entry, declares dependencies for APT, uses GNU timeout instead of BusyBox, and runs without root privileges. Application files are placed in /usr/share/yradio; playlists and preferences remain in the user's home directory (~/.yradio). The single-instance lock is per user, temporary recording logs use unique names, and decorative YAD options are filtered when unavailable. The taskbar entry is visible by default for new profiles; hiding it is optional. PulseAudio/PipeWire's default sink is preferred for volume control when accessible.

### Download and install

| File | Intended system |
|---|---|
| yradio_2.0~beta3-1_all.deb | Debian, Ubuntu, Linux Mint (Ubuntu/Debian editions), MX Linux, antiX, Devuan, Vitalinux and other compatible DEB-based distributions |
| Original PET edition | Puppy Linux and other systems that support PET packages |

The DEB contains architecture-independent scripts and assets. It can be installed on architectures for which the declared dependencies are available (for example amd64 or arm64). It is **not** a universal package for RPM-based systems, Arch Linux or every Linux distribution.

Download the DEB, close any running copy of YRadio, and open a terminal in the download directory:

```bash
sudo apt update
sudo apt install ./yradio_2.0~beta3-1_all.deb
```

APT resolves dependencies automatically. Start **YRadio Internet Radio** from the multimedia menu, or type:

```bash
yradio
```

Do not launch it with sudo. For Vitalinux installations managed by a school or organisation, installation might require administrator authorisation. An X11 desktop session is recommended; on Wayland, tray integration and window hiding/restoration may be incomplete.

### Requirements

- Bash, YAD 0.37 or newer, curl, GNU awk and standard Linux command-line tools.
- MPV for default playback and the built-in recording fallback; MPlayer may be installed optionally.
- xdotool and X11 utilities for window management.
- ALSA or a working PulseAudio/PipeWire setup.
- Internet connectivity for streaming and station searches.
- Optional Streamripper for compatible streams.

### Upgrading, removing and troubleshooting

Back up ~/.yradio before testing a beta. The DEB package does not intentionally delete existing playlists during installation or removal. If an old PET or manually installed copy of YRadio is still installed, it may take precedence in your PATH; uninstall that version first or run /usr/bin/yradio explicitly.

```bash
sudo apt remove yradio
```

If a station fails, try another station: stream addresses and online directories change. If the mini player or tray does not behave as expected, use an X11 session and disable taskbar hiding. On a restricted school computer, network policies may block some internet streams.

### Release status and credits

This is **Beta 3**, Debian package revision 1. Package structure, Bash syntax, desktop-entry syntax and the YAD compatibility-filter logic have been checked. Full playback, recording, window management and installation with real dependencies on Vitalinux and other target distributions still need practical testing.

The original YRadio application was developed by **fredx181**, with contributions credited in its source code. **PP4MNK** is responsible for the 2.0 beta enhancements, bilingual help and this package adaptation. Please preserve attribution when distributing or modifying the project. Anyone considering a commercial integration of PP4MNK's work is welcome to contact PP4MNK to discuss it, without limiting any rights granted by the applicable upstream license.

The supplied PET did not contain a separate license declaration; consult the original project for its licensing terms before public redistribution. No new license is asserted for the original work.

Useful resources:
- [Radio Browser](https://www.radio-browser.info/)
- [Puppy Linux Community Forum](https://forum.puppylinux.com/)
- [PP4MNK on GitHub](https://github.com/pp4mnk)

Feedback and reports from Debian, Ubuntu and especially Vitalinux users are very welcome. Please include your distribution/version, desktop session, YAD version, MPV version and the behaviour observed.

---

## Español

### Redescubre la radio por Internet

YRadio es un reproductor ligero de radio por Internet para quienes desean escuchar música, descubrir emisoras o grabar sus programas favoritos sin tener que mantener abierto un navegador. Su interfaz tradicional y sencilla da protagonismo a la radio, no al programa.

Desarrollado originalmente por fredx181 para la comunidad Puppy Linux, YRadio ha evolucionado gracias a las aportaciones de diversos desarrolladores. Las mejoras de PP4MNK en la versión 2.0 Beta 3 incluyen un minirreproductor, herramientas prácticas y ayuda bilingüe. Esta edición en formato DEB amplía su alcance a Debian, Ubuntu y distribuciones derivadas, incluido Vitalinux, con una instalación convencional mediante el gestor de paquetes.

### Características principales

- **Radio de todo el mundo:** explora las listas incluidas y busca emisoras, países o géneros a través de Radio Browser.
- **Tu propia colección:** crea listas, guarda búsquedas, añade URL personalizadas y organiza favoritos.
- **Minirreproductor:** ventana compacta siempre visible con reproducción/pausa, parada, grabación y volumen. Al cerrar el mini se recupera la ventana principal.
- **Recientes y última emisora:** historial de hasta 100 emisoras seleccionadas y acceso a la última escuchada. La categoría Recent se actualiza al reiniciar YRadio.
- **Grabación:** selecciona una emisora y el destino de las grabaciones. MPV actúa como motor alternativo cuando Streamripper no está disponible o no admite la emisión. La separación en canciones depende de los metadatos de la emisora.
- **Modo Eco:** reduce la frecuencia de comprobación de metadatos y desactiva avisos automáticos.
- **Bandeja del sistema:** controles, preferencias, información y salida en escritorios compatibles.
- **Búsqueda más resistente:** tiempos de espera limitados y servidores alternativos de Radio Browser.
- **Ayuda bilingüe:** instrucciones rápidas en inglés y español mediante el botón Help.

### Novedades de la edición DEB

El paquete aprovecha YAD y MPV de la distribución. Incluye acceso en el menú, dependencias declaradas para APT, sustituye BusyBox por GNU timeout y funciona como usuario normal. Los archivos del programa se instalan en /usr/share/yradio y las listas y preferencias en ~/.yradio. Se añade un bloqueo de instancia por usuario, nombres temporales únicos para los registros de grabación y filtrado de opciones decorativas no disponibles en versiones antiguas de YAD. En perfiles nuevos, la ocultación de la barra de tareas queda desactivada por defecto. Se prioriza la salida de audio predeterminada de PulseAudio/PipeWire si está disponible.

### Descarga e instalación

| Archivo | Sistemas de destino |
|---|---|
| yradio_2.0~beta3-1_all.deb | Debian, Ubuntu, Linux Mint (ediciones Ubuntu/Debian), MX Linux, antiX, Devuan, Vitalinux y derivados compatibles |
| Edición PET original | Puppy Linux y otros sistemas compatibles con PET |

El DEB contiene scripts y recursos independientes de la arquitectura. Puede instalarse en arquitecturas con las dependencias disponibles (por ejemplo, amd64 o arm64). **No es un formato universal** para Fedora, Arch u otras familias de Linux.

Descarga el DEB, cierra YRadio si se está ejecutando y abre una terminal en la carpeta de descarga:

```bash
sudo apt update
sudo apt install ./yradio_2.0~beta3-1_all.deb
```

APT resolverá las dependencias automáticamente. Abre **YRadio Radio por Internet** desde Multimedia o ejecuta:

```bash
yradio
```

No ejecutes el reproductor con sudo. En equipos Vitalinux gestionados por un centro puede ser necesaria autorización para instalarlo. Se recomienda una sesión gráfica X11: con Wayland, algunas funciones de bandeja, ocultación y restauración podrían no funcionar.

### Requisitos

- Bash, YAD 0.37 o superior, curl, GNU awk y utilidades estándar.
- MPV para reproducción y grabación alternativa; MPlayer es opcional.
- xdotool y utilidades X11 para gestionar ventanas.
- ALSA o PulseAudio/PipeWire correctamente configurados.
- Conexión a Internet.
- Streamripper opcional para emisiones compatibles.

### Actualización, desinstalación y problemas

Realiza una copia de ~/.yradio antes de probar una beta. La instalación y la desinstalación no eliminan deliberadamente tus listas personales. Si conservas un PET o una instalación manual anterior, su ejecutable podría tener prioridad en PATH; desinstálalo antes de cambiar de edición o ejecuta directamente /usr/bin/yradio.

```bash
sudo apt remove yradio
```

Si una emisora falla, prueba otra: las direcciones cambian. Si la bandeja o el minirreproductor no funcionan como esperas, utiliza X11 y desactiva la ocultación en la barra de tareas. Las políticas de red de determinados centros también pueden bloquear emisiones.

### Estado, autoría y reconocimiento

Se trata de **Beta 3**, revisión 1 del paquete Debian. Se han comprobado la estructura del paquete, la sintaxis Bash, el acceso de escritorio y el filtro de compatibilidad para YAD. Quedan pendientes las pruebas reales de instalación con dependencias, reproducción, grabación e integración gráfica en Vitalinux y el resto de distribuciones.

La aplicación original pertenece a **fredx181** y sus colaboradores, reconocidos en el código original. Las mejoras de la beta 2.0, la ayuda bilingüe y esta adaptación del empaquetado corresponden a **PP4MNK**. Se ruega respetar este reconocimiento de autoría en cualquier redistribución o modificación. Quienes contemplen una incorporación comercial de las aportaciones de PP4MNK pueden contactar con él para tratarlo, sin restringir los derechos que conceda la licencia aplicable.

El PET recibido no incluye una declaración de licencia independiente; consulta las condiciones del proyecto original antes de su redistribución pública. No se asigna una licencia nueva al trabajo original.

Recursos:
- [Radio Browser](https://www.radio-browser.info/)
- [Foro de la comunidad Puppy Linux](https://forum.puppylinux.com/)
- [PP4MNK en GitHub](https://github.com/pp4mnk)

Son especialmente bienvenidas las opiniones de usuarios de Vitalinux, Debian y Ubuntu. Al informar de problemas, indica la versión de la distribución, sesión gráfica, versiones de YAD y MPV y comportamiento observado.

**Enjoy the radio! / ¡Que disfrutes de la radio!**
