# Registro cronológico de desarrollo

## 2026-12-09 — Inicio y auditoría de Sylphra Launcher

### Inspección inicial
- Repositorio: `sylphie07/ZFL-Launcher`.
- Rama predeterminada: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Fork público del upstream `nihmadev/ZFL-Launcher`.
- Licencia declarada: GPL-3.0.
- No existía carpeta documental `docs/` en el árbol inicial.

### Cambios aplicados
- Creada la rama `sylphra-development` desde el commit base.
- Añadidos `docs/CONTEXT.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `KNOWN_ISSUES.md`, `DEVELOPMENT_LOG.md` y `CONTINUITY.md`.
- Actualizada la documentación tras la inspección de build, CI, tema y límites de ventana.
- Añadida investigación sobre las restricciones de las animaciones remotas del sistema.

### Investigación realizada
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, `SettingsState.kt`, `PreferenceScreens.kt`, `AndroidManifest.xml`, `themes.xml`, `app/build.gradle.kts`, `build.gradle.kts`, `ci.yml` y `release.yml`.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; almacena `LayoutCoordinates` con `onPlaced` y devuelve `boundsInWindow()`.
- Apertura: `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`; la API define las coordenadas relativas al View de origen. La implementación AOSP añade la posición de ese View en pantalla.
- Regreso: evento de ciclo de vida y animación Compose de escala/alfa aplicada a la capa completa de Home.
- Tema principal: fondo transparente, `windowShowWallpaper=true`, `windowIsTranslucent=false`.
- Configuración inicial: compile/target SDK 37, min SDK 31, JVM 17, AGP 9.4.1, Gradle 9.8.1 y Kotlin Compose 2.4.21.
- AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; Launcher3 condiciona el registro a disponer del permiso. No es una solución general para launcher de terceros.

### Fuentes técnicas consultadas
- Android ActivityOptions: https://developer.android.com/reference/android/app/ActivityOptions#makeScaleUpAnimation(android.view.View,int,int,int,int)
- AOSP ActivityOptions: https://android.googlesource.com/platform/frameworks/base/+/e277433/core/java/android/app/ActivityOptions.java
- Permisos Android: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- ActivityTaskManager: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Launcher3 Quickstep: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java

### Primera ejecución CI y diagnóstico
- El usuario ejecutó manualmente el workflow CI en la rama `sylphra-development`.
- Run: https://github.com/sylphie07/ZFL-Launcher/actions/runs/48234637269
- Commit probado: `b13e4c021ad3320832f604322efd4abedfe979b1`.
- Checkout, configuración de Java, Android SDK y setup Gradle finalizaron correctamente.
- Falló el paso `Build debug APK, run unit tests and lint` durante la configuración de plugins del archivo raíz `build.gradle.kts:1`.
- Mensaje principal: Gradle no pudo resolver `org.jetbrains.kotlin.plugin.compose:org.jetbrains.kotlin.plugin.compose.gradle.plugin:2.4.21` desde Google, Maven Central y Gradle Plugin Portal.
- Verificación externa: la versión Kotlin Compose 2.4.21 sí está publicada. Por tanto, el log no demuestra que la versión no exista; no se afirma que el artefacto esté retirado.
- La matriz oficial de compatibilidad indica Kotlin 2.4.21 hasta Gradle 9.7.0 y AGP 9.3.1, mientras que el repo usa Gradle 9.8.1 y AGP 9.4.1.
- Kotlin 2.5.0 es compatible con Gradle 9.8.1 y AGP 9.4.1, por lo que se seleccionó para alinear la configuración y evitar una combinación fuera de matriz.

### Corrección aplicada
- Archivo modificado: `build.gradle.kts`.
- Cambio: `org.jetbrains.kotlin.plugin.compose` 2.4.21 → 2.5.0.
- No se modificaron archivos Kotlin, XML, manifest ni recursos.
- Documentación actualizada: `docs/ARCHITECTURE.md`, `CONTINUITY.md`, `DEVELOPMENT_LOG.md`, `KNOWN_ISSUES.md`, `DECISIONS.md` y `CONTEXT.md`.
- Estado inicial tras el commit: aplicada; la segunda ejecución CI posterior la validó con éxito (detalles abajo).

### Decisiones, errores y limitaciones
- No se añadió ningún offset a las coordenadas de transición: falta evidencia del dispositivo.
- No se implementó animación remota privilegiada: no es accesible a un launcher ordinario.
- No hay acceso a una sesión Android/XOS para observar la transición en tiempo real.
- `main` permanece sin cambios; el trabajo se limita a `sylphra-development`.

### Próximos pasos
1. Comprobar el resultado del CI disparado por el commit de corrección.
2. Si vuelve a fallar la resolución del plugin, revisar logs detallados de Gradle y disponibilidad de repositorios; no cambiar versiones al azar.
3. Si la compilación avanza, corregir los siguientes errores reales de build/tests/lint.
4. Obtener el APK debug y probar apertura/regreso en Infinix X6886.
5. Continuar con el diagnóstico de coordenadas/insets solo tras validar el build.

### Segunda ejecución CI — corrección validada
- Ejecución: https://github.com/sylphie07/ZFL-Launcher/actions/runs/48235190430
- Evento: `push`, rama `sylphra-development`.
- Commit probado: `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`.
- Conclusión global: `success`.
- Job `Build, test, lint`: `success`.
- Pasos verificados como completados: checkout, setup Java, setup Android, setup Gradle, build debug + unit tests + lint, subida del APK debug y subida de reportes.
- Artifact `ZFL-Launcher-debug`: 18,197,795 bytes; SHA-256 `722e4872baeb99a8686f4a789859c3a0851ee12bb526959db0b48609941013d5`; expira el 2026-12-23.
- Artifact adicional `reports`: 136,256 bytes; expira el 2026-12-23.
- Resultado: la corrección Kotlin Compose 2.5.0 queda validada por CI. No se afirma que las animaciones funcionen en XOS: eso requiere instalación y prueba en el dispositivo.
- Rama `main` verificada sin cambios: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Próximo paso: descargar el artifact debug e instalarlo en el Infinix X6886; registrar pruebas de apertura/regreso.
