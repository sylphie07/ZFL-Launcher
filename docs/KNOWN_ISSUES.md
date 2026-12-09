# Problemas conocidos y preguntas abiertas

1. **Cierre inesperado reportado en Infinix X6886 / Android 16 / XOS.** El usuario probó primero debug y luego release; reportó que release también “sigue fallando”. Falta precisar si release también se cierra o si solo persiste la lentitud. No hay stack trace/logcat.
2. **Caída marcada de fluidez mientras ZFL está activo.** El usuario reportó que el teléfono recupera fluidez inmediatamente al cerrar ZFL. No hay mediciones que identifiquen CPU, GPU, memoria o composición como causa.
3. **La variante release no resolvió el problema.** CI run `48239044786` construyó release correctamente y el usuario la instaló; reporta persistencia del fallo. Por ello, debug sin optimización no es explicación suficiente.
4. **Sin logcat del cierre.** No se ha obtenido excepción, stack trace, tombstone ni bug report. No se debe adivinar la causa.
5. **Sin medición de rendimiento.** No se han recogido FPS, uso de CPU/GPU, memoria PSS, consumo energético ni trazas de sistema.
6. **Animaciones aún no validadas.** La apertura usa `ActivityOptions.makeScaleUpAnimation`; el regreso anima la capa completa de Home. No se ha medido su rendimiento ni su comportamiento en XOS.
7. **Firma del artifact release de CI.** Si no se proporciona `ZFL_KEYSTORE_FILE`, `app/build.gradle.kts` usa la firma debug como fallback. Este APK es para prueba y no debe considerarse una release de distribución.
8. **Transición inversa remota restringida.** AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; una APK launcher ordinaria no puede asumir que tendrá ese permiso.

## Fuentes
- Compatibilidad Kotlin/Gradle/AGP: https://kotlinlang.org/docs/gradle-configure-project.html
- Plugin Compose 2.5.0: https://plugins.gradle.org/plugin/org.jetbrains.kotlin.plugin.compose/2.5.0
- Permiso AOSP: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- ActivityTaskManager: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Launcher3: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java
