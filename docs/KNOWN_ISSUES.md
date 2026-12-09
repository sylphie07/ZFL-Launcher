# Problemas conocidos y preguntas abiertas

1. **Cierre inesperado reportado en Infinix X6886 / Android 16 / XOS.** El usuario instaló el APK debug y Android mostró “ZFL Launcher se ha detenido”. No se dispone aún de stack trace ni logcat; causa desconocida.
2. **Caída marcada de fluidez mientras ZFL está activo.** El usuario reporta recuperación inmediata al cerrar ZFL. No hay mediciones que identifiquen CPU, GPU, memoria o composición como causa.
3. **Comparación original vs fork no equivalente todavía.** El usuario informa que la versión original rendía al 100%. No se sabe si aquella build era debug o release.
4. **APK debug y release tienen optimizaciones distintas.** Debug es debuggable y no minifica ni reduce recursos; release desactiva debug y activa minificación y reducción de recursos. Se actualizó `.github/workflows/ci.yml` para compilar y subir ambas variantes, conservando unit tests y lint. El nuevo CI aún debe completarse.
5. **Firma del artifact release de CI.** Si no se proporciona `ZFL_KEYSTORE_FILE`, `app/build.gradle.kts` usa la firma debug como fallback. Este APK es para prueba y no debe considerarse una release de distribución.
6. **Sin logcat del cierre.** No se ha obtenido excepción, stack trace, tombstone ni bug report. No se debe adivinar la causa.
7. **Animaciones aún no validadas.** La apertura usa `ActivityOptions.makeScaleUpAnimation`; el regreso anima la capa completa de Home. No se ha medido su rendimiento ni su comportamiento en XOS.
8. **Transición inversa remota restringida.** AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; una APK launcher ordinaria no puede asumir que tendrá ese permiso.

## Fuentes
- Compatibilidad Kotlin/Gradle/AGP: https://kotlinlang.org/docs/gradle-configure-project.html
- Plugin Compose 2.5.0: https://plugins.gradle.org/plugin/org.jetbrains.kotlin.plugin.compose/2.5.0
- Permiso AOSP: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- ActivityTaskManager: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Launcher3: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java
