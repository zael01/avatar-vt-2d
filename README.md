# AVATAR VT 2D — proyecto inicial Android

## Qué incluye esta primera versión
- Pantalla principal oscura y moderna.
- Personaje de prueba usando los PNG proporcionados.
- Detección básica de nivel de voz con el micrófono.
- Cambio de imagen entre boca cerrada y boca abierta según el volumen.
- Importación de una imagen PNG desde el dispositivo.

## Abrir el proyecto
1. Instala Android Studio.
2. Abre la carpeta `AvatarVT2D`.
3. Deja que Android Studio sincronice Gradle.
4. Conecta un teléfono Android o inicia un emulador.
5. Ejecuta la aplicación con el botón Run.

Requiere Android 8.0 (API 26) o superior. La primera compilación necesita conexión a Internet para descargar dependencias.

## Estado de funciones
- [x] Interfaz inicial.
- [x] Avatar PNG de cuatro estados suministrados.
- [x] Reacción básica de boca al nivel del micrófono.
- [x] Importación de imagen.
- [ ] Parpadeo automático integrado en la animación.
- [ ] Ventana flotante (requiere permiso especial de superposición).
- [ ] Grabación de vídeo.
- [ ] Salida compatible con OBS.

La importación de un PNG único lo muestra como imagen estática; para animación de boca/parpadeo se usan los cuatro estados del personaje integrado. La detección de voz es por umbral de volumen, no reconocimiento de palabras.


## Fase 2: ventana flotante
- Se añadió un servicio Android en primer plano para mostrar el avatar encima de otras aplicaciones.
- El avatar flotante se puede arrastrar por la pantalla.
- La primera activación abre el ajuste especial de Android para autorizar "Mostrar sobre otras aplicaciones".
- Al regresar a la app, pulsa de nuevo "ACTIVAR VENTANA FLOTANTE".
- Para quitarlo, vuelve a la app y pulsa "CERRAR AVATAR FLOTANTE".

Nota: esta ventana flotante muestra por ahora el estado de reposo del personaje. La reacción de voz dentro de la ventana, la grabación y la integración con OBS se implementarán en fases posteriores. La compilación debe validarse en Android Studio y probarse en un dispositivo real; las políticas de servicios en primer plano pueden variar según la versión de Android.


## Fase 3: grabación de pantalla
- Se añadió captura de pantalla Android con MediaProjection.
- El sistema solicita confirmación explícita antes de cada sesión de grabación.
- El vídeo se guarda como MP4 en el almacenamiento privado externo de la app:
  `Android/data/com.avatarvt2d/files/Movies/AvatarVT2D/`.
- Usa los botones "GRABAR PANTALLA" y "DETENER Y GUARDAR VÍDEO".
- Esta implementación graba la pantalla del dispositivo; el audio no se incluye todavía.
- Android muestra un indicador/notificación del sistema mientras se graba. Algunas capas de fabricante pueden limitar la captura o el acceso a esa carpeta.

La grabación debe probarse en un dispositivo físico y compilarse con Android Studio. La función OBS aún no está implementada.


## Crear la APK usando solo un teléfono Android
Este proyecto incluye un flujo de compilación en GitHub Actions para generar la APK en la nube, sin instalar Android Studio en el teléfono.

1. En el navegador del teléfono, inicia sesión o crea una cuenta de GitHub.
2. Crea un repositorio nuevo, por ejemplo `avatar-vt-2d`.
3. Sube el contenido de este ZIP al repositorio (descomprime el ZIP primero; incluye también la carpeta oculta `.github`).
4. Abre la pestaña **Actions** del repositorio y permite ejecutar workflows si GitHub lo solicita.
5. En **Build AVATAR VT 2D APK**, pulsa **Run workflow**.
6. Espera a que el trabajo termine correctamente.
7. En el resultado de esa ejecución, baja a **Artifacts** y descarga `AVATAR-VT-2D-debug-APK`.
8. Descomprime el artefacto y encontrarás `app-debug.apk`. Ábrelo en Android para instalarlo.

La APK será una compilación de depuración (debug), no una versión firmada para publicación en Play Store. GitHub puede solicitar verificación de cuenta o permisos. No compartas contraseñas ni tokens.

Si la compilación falla, abre el registro del trabajo en Actions y comparte el texto del primer error rojo para corregirlo.
