# Problemas conocidos y preguntas abiertas

1. **Cierre inesperado en Infinix X6886 / Android 16 / XOS.** Confirmado por reporte del usuario tanto en debug como en release. No hay stack trace/logcat ni causa raíz.
2. **Degradación marcada de fluidez mientras ZFL está activo.** Confirmada por reporte del usuario; el teléfono recupera fluidez inmediatamente al cerrar ZFL. No hay mediciones de CPU, GPU, memoria o FPS.
3. **La variante release no resuelve el problema.** CI run `48239044786` construyó release correctamente; el usuario instaló ese APK y confirmó los tres síntomas.
4. **Fuentes de la app iguales a upstream.** La comparación de `main...sylphra-development` no muestra diferencias en Kotlin, recursos o manifest. La única diferencia funcional de configuración de app es el plugin Compose Kotlin 2.4.21 → 2.5.0; su impacto en runtime no está aislado.
5. **Copia gráfica de Home para blur.** `HomeScreen.kt`/ `HomeBlur.kt` capturan contenido en un `GraphicsLayer` y aplican blur a una copia cuando hay overlay y el ajuste está activo. Posible coste a medir, no causa demostrada.
6. **Carga/procesamiento del wallpaper.** `WallpaperBlur.kt` crea bitmaps y ejecuta box blur en dispatcher Default. No se han medido latencia ni memoria.
7. **Sin telemetría diagnóstica.** No hay bug report, logcat, Perfetto, FPS, CPU/GPU ni memoria PSS. No atribuir el crash o la lentitud a una ruta concreta.
8. **Animaciones aún no validadas.** Apertura usa `ActivityOptions.makeScaleUpAnimation`; regreso anima la capa completa de Home. No se ha medido su rendimiento ni comportamiento en XOS.
9. **Firma del artifact release de CI.** Sin `ZFL_KEYSTORE_FILE`, `app/build.gradle.kts` usa la firma debug como fallback. APK solo de prueba.
10. **Transición inversa remota restringida.** AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; una APK launcher ordinaria no puede asumir ese permiso.

## Fuentes
- Compatibilidad Kotlin/Gradle/AGP: https://kotlinlang.org/docs/gradle-configure-project.html
- Plugin Compose 2.5.0: https://plugins.gradle.org/plugin/org.jetbrains.kotlin.plugin.compose/2.5.0
- Permiso AOSP: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- ActivityTaskManager: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Launcher3: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java
