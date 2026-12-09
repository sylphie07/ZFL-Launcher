# Problemas conocidos y preguntas abiertas

1. **Cierre inesperado reportado en Infinix X6886 / Android 16 / XOS.** El usuario instaló el APK debug generado por CI y Android mostró “ZFL Launcher se ha detenido”. No se dispone aún de stack trace ni logcat; causa desconocida.
2. **Caída marcada de fluidez mientras ZFL está activo.** El usuario reporta que el teléfono recupera la fluidez inmediatamente al cerrar ZFL. Esto apunta a un problema asociado al proceso/ventana del launcher, pero no identifica si es CPU, GPU, memoria, composición o una interacción con XOS.
3. **Comparación original vs fork no equivalente todavía.** El usuario informa que la versión original del repositorio rendía al 100%. La rama actual no modifica código fuente de la app: la comparación GitHub `main...sylphra-development` muestra cambios únicamente en `build.gradle.kts` (versión del plugin Compose) y documentación.
4. **APK probada es debug.** El workflow CI solo ejecuta `:app:assembleDebug`. En `app/build.gradle.kts`, debug usa `isDebuggable=true`, `isMinifyEnabled=false`, `isShrinkResources=false`; release usa `isDebuggable=false`, minificación y reducción de recursos. El rendimiento de debug puede diferir de release. Es necesario probar release antes de atribuir la regresión a la aplicación.
5. **Sin logcat del cierre.** No se ha obtenido excepción, stack trace, tombstone ni bug report. No se debe adivinar la causa.
6. **Animaciones aún no validadas.** La apertura usa `ActivityOptions.makeScaleUpAnimation`; el regreso anima la capa completa de Home. No se ha medido su rendimiento ni su comportamiento en XOS.
7. **Transición inversa remota restringida.** AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; el permiso está limitado a aplicaciones firmadas por la plataforma, privilegiadas o Recents. Una APK launcher ordinaria no puede asumir que lo tendrá.

## Fuentes
- Compatibilidad Kotlin/Gradle/AGP: https://kotlinlang.org/docs/gradle-configure-project.html
- Plugin Compose 2.5.0: https://plugins.gradle.org/plugin/org.jetbrains.kotlin.plugin.compose/2.5.0
- Permiso AOSP: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- ActivityTaskManager: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Launcher3: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java
