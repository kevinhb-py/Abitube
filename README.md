# AbiTube

Aplicación personal basada en RustTube 1.4.1 (`d9841c4`). El código original conserva su licencia MIT en `LICENSE`.

## Cambios

- No se cargan ni muestran comentarios o chat en directo. También se elimina el botón de comentarios de Shorts.
- Las descripciones de videos, sus enlaces y los capítulos siguen disponibles.
- Inicio muestra hasta 12 videos por selección. Para cambiar la selección, actualiza Inicio.
- La caché de imágenes tiene un presupuesto de 12 MiB. Las imágenes visibles pueden superar ese presupuesto. Se decodifica un solo fotograma por imagen.
- Una sola pestaña y un solo reproductor. Se muestran hasta cinco sugerencias durante la reproducción y se reproducen en orden automáticamente. La lista se completa con nuevas sugerencias al avanzar.
- No se precargan videos al pasar el cursor. La reproducción automática se puede desactivar en Ajustes o desde la lista de sugerencias.
- La calidad inicial es 720p y puede cambiarse en los ajustes. La decodificación por hardware está activada por defecto.
- SponsorBlock, RYD, anotaciones y reproducción en segundo plano quedan desactivados por defecto. Las descargas manuales siguen disponibles.
- El búfer de lectura de mpv baja a 24 MiB y el de retroceso a 6 MiB. La precarga se limita a 20 segundos.
- Las vistas previas al pasar el mouse, el modo ambiente, las miniaturas de la barra de reproducción y la precarga de Shorts quedan desactivados por defecto.
- El perfil se guarda en una carpeta propia llamada `RustTube Solo Videos`. Las actualizaciones automáticas están desactivadas.

Un búfer menor puede causar más pausas con conexiones lentas. Los límites de caché no representan el consumo total de RAM, que también depende del video, la GPU y Windows.

## Uso en Windows

Ejecuta `abitube.exe` desde la carpeta de la compilación junto con `libmpv-2.dll` y sus archivos auxiliares. Cierra antes RustTube Solo Videos o RustTube Continuo, ya que comparten el perfil existente `RustTube Solo Videos` con AbiTube.

## AbiTube Granate

- Tema granate y logo adaptado desde logo.webp.
- El botón Imagen en imagen y la tecla I abren la ventana flotante sobre otras aplicaciones.
- La apertura automática al minimizar se activa en Configuración, Reproductor.
- El logo de Acerca de contiene un apartado personal que se muestra u oculta con cinco clics.

Doble clic en el logo de la cabecera de Inicio muestra el mensaje personal durante 32 segundos y luego se desvanece. También sigue disponible en Configuración, Acerca de.
