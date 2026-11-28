# Sitio de las aplicaciones de la Escuela Primaria María G. de Ortiz No. 2571

Páginas de presentación, **política de privacidad** y **descargas** de las aplicaciones
Android de uso interno de la dirección del plantel (Meoqui, Chihuahua).

| Aplicación | Páginas |
|---|---|
| **Gestor Escolar** | `/` · [descargas](descargas.html) · [historial](historial.html) · [privacidad](privacidad.html) |
| **Sello Digital 2571** | [`/sello/`](sello/) · [descargas](sello/descargas.html) · [historial](sello/historial.html) · [privacidad](sello/privacidad.html) |
| **Dioses y Varitas** (juego de cartas, no es de la escuela) | [`/dioses-y-varitas/`](dioses-y-varitas/) · [privacidad](dioses-y-varitas/privacidad.html) · [condiciones](dioses-y-varitas/terminos.html) — se publican con `sitio/publicar.sh` desde el repositorio privado `dioses-y-varitas` |
| **RunicMusic** (reproductor de música, no es de la escuela) | [`/runicmusic/`](runicmusic/) · [descargas](runicmusic/descargas.html) · [historial](runicmusic/historial.html) · [privacidad](runicmusic/privacidad.html) · [condiciones](runicmusic/terminos.html) — se publican con `publicar.sh` desde el repositorio privado `RunicMusic-Android` |
| **Audioteca** (audiolibros, no es de la escuela) | [`/audioteca/`](audioteca/) · [descargas](audioteca/descargas.html) · [historial](audioteca/historial.html) · [privacidad](audioteca/privacidad.html) · [condiciones](audioteca/terminos.html) — se publican con `publicar.sh` desde el repositorio privado `Audioteca-Android` |

Existen porque Google Cloud las exige para publicar el consentimiento de OAuth: las apps
respaldan en Google Drive con el permiso `drive.file` y, sin una página principal y una
política de privacidad publicadas, el permiso de la cuenta caduca cada siete días.

Cada app publica además un `version.json` con la última versión y un `historial.json` con
todas. Las apps consultan ese archivo para avisar solas cuando hay una versión nueva; los
APK van en las *releases* de este repositorio, con la etiqueta `v<versión>-<build>` para
Gestor Escolar y `sello-v<versión>-<build>` para Sello Digital.

Aquí no hay ningún dato de la escuela: son páginas estáticas.
