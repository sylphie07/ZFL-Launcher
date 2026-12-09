# Arquitectura técnica (auditoría inicial)

## Plataforma y compilación
- Aplicación Android nativa, Kotlin y Jetpack Compose.
- Módulo principal: `:app`.
- `compileSdk = 37`, `targetSdk = 37`, `minSdk = 31`.
- Java/Kotlin bytecode target: JVM 17.
- Android Gradle Plugin: 9.4.1.
- Kotlin Compose Compiler Gradle plugin: 2.5.0 (alineado con la matriz de compatibilidad de AGP 9.4.1 y Gradle 9.8.1).
- Gradle Wrapper: 9.8.1.
- Compose BOM: `2026.09.00`.
- Gradle CI: `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`.

### Compatibilidad de herramientas
La documentación oficial de Kotlin indica compatibilidad completa de Kotlin 2.5.0 con Gradle 8.14–9.8.1 y AGP 8.8.2–9.4.1. Kotlin 2.4.21 llega hasta Gradle 9.7.0 y AGP 9.3.1; por eso se actualizó el plugin Compose a 2.5.0 para que coincida con las versiones AGP/Gradle del repositorio.
- Matriz: https://kotlinlang.org/docs/gradle-configure-project.html
- Plugin Compose 2.5.0: https://plugins.gradle.org/plugin/org.jetbrains.kotlin.plugin.compose/2.5.0

## Flujo de apertura
1. `HomeIcon.kt` mantiene un `WindowBounds` para el icono y llama `onTap` con `iconBounds.current()`.
2. `WindowBounds` está definido en `ui/library/AppLibrary.kt`. Usa `Modifier.onPlaced` para guardar `LayoutCoordinates` y obtiene `boundsInWindow()` al solicitarlo.
3. `HomeCallbacks.kt` entrega el rectángulo a `LauncherActions.launch(app, iconBounds)`.
4. `MainActivity.kt` convierte los límites Compose a `android.graphics.Rect` redondeando sus cuatro coordenadas.
5. Si `openCloseAnimation` está activo, construye `ActivityOptions.makeScaleUpAnimation(window.decorView, left, top, width, height)`.
6. Inicia la actividad con `LauncherApps.startMainActivity(component, user, source, options)`.

### Semántica de coordenadas
La referencia oficial indica que `startX/startY` son relativos al `source View`. La implementación AOSP consultada obtiene la posición de esa vista en pantalla y suma las coordenadas recibidas. ZFL pasa `boundsInWindow()` y `window.decorView`; hay que verificar que ambos sistemas de coordenadas coincidan en el dispositivo antes de cambiar offsets. No se debe asumir un error de densidad: `boundsInWindow()` ya entrega coordenadas de layout en píxeles físicos al convertirse a `Rect` Android.
- API: https://developer.android.com/reference/android/app/ActivityOptions#makeScaleUpAnimation(android.view.View,int,int,int,int)
- Implementación AOSP: https://android.googlesource.com/platform/frameworks/base/+/e277433/core/java/android/app/ActivityOptions.java

## Flujo de regreso
1. `MainActivity.onStop()` marca `leftHome = true`.
2. En `onResume()`, si `leftHome` sigue activo, emite `vm.returnedHome`.
3. `HomeScreen.kt` escucha el evento y, si `resumeAnimation` está activo, anima un `Animatable` de 0 a 1 con `Motion.expand()`.
4. La capa raíz del Home aplica escala 1.15→1.0 y alfa 0→1.

Esta animación afecta al escritorio completo; no tiene una referencia espacial al icono de origen.

## Restricción para transiciones remotas
AOSP define `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` como permiso `signature|privileged|recents` (según la rama del framework consultada) y `ActivityTaskManagerService` exige ese permiso al registrar animaciones remotas. Launcher3 registra sus transiciones de cierre solo si `hasControlRemoteAppTransitionPermission()` devuelve verdadero. Por tanto, no se puede basar una función genérica de retorno app→home en `RemoteAnimationDefinition` para una APK normal de terceros.
- Permiso: https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- Verificación en servicio: https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Uso condicional en Launcher3: https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java

## Ventana y manifest
- `Theme.ZFL` usa `windowShowWallpaper=true`, fondo transparente y `windowIsTranslucent=false`.
- `MainActivity` usa `singleTask`, orientación portrait, `excludeFromRecents=true`, `resizeableActivity=false`, `taskAffinity=""` y filtro HOME.
- La pantalla de ajustes usa un tema opaco independiente.
- Estas decisiones afectan el contexto de ventana y deben conservarse durante las pruebas.

## CI y pruebas existentes
- `.github/workflows/ci.yml` ejecuta build debug, unit tests y lint en cada push a ramas, PR o ejecución manual; publica APK debug y reportes como artifacts.
- `.github/workflows/release.yml` publica releases únicamente desde `main` cuando cambia la versión y requiere secretos de firma.
- Existen numerosas pruebas JVM bajo `app/src/test`; no se encontró una prueba dedicada a la transición de lanzamiento/regreso.
- Primera ejecución manual CI: run 48234637269, commit `b13e4c021ad3320832f604322efd4abedfe979b1`, falló durante la resolución del plugin Compose `2.4.21` en la configuración raíz. No alcanzó compilación, pruebas ni lint.
- El plugin 2.4.21 sí existe en Gradle Plugin Portal; el log no demuestra que la versión sea inexistente. La configuración del repositorio sí usaba Kotlin 2.4.21 con AGP 9.4.1/Gradle 9.8.1, combinación fuera de la matriz de compatibilidad completa de Kotlin 2.4.21. Se actualizó el plugin Compose a 2.5.0, compatible con ambos.
- Segunda ejecución CI: run 48235190430, commit `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`, conclusión `success`. El job completó build debug, unit tests, lint y subida de artifacts. APK debug generado; hash y caducidad registrados en `docs/DEVELOPMENT_LOG.md`.

## Archivos relevantes
- `app/src/main/java/com/zfl/launcher/MainActivity.kt`
- `app/src/main/java/com/zfl/launcher/ui/home/HomeIcon.kt`
- `app/src/main/java/com/zfl/launcher/ui/home/HomeCallbacks.kt`
- `app/src/main/java/com/zfl/launcher/ui/home/HomeScreen.kt`
- `app/src/main/java/com/zfl/launcher/ui/library/AppLibrary.kt` (`WindowBounds`)
- `app/src/main/java/com/zfl/launcher/settings/SettingsState.kt`
- `app/src/main/java/com/zfl/launcher/ui/settings/PreferenceScreens.kt`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/res/values/themes.xml`
- `build.gradle.kts`
- `app/build.gradle.kts`
- `.github/workflows/ci.yml`

## Pendiente
- Obtener CI después de actualizar Kotlin Compose a 2.5.0.
- Comprobar origen de coordenadas/insets en el dispositivo.
- Identificar si XOS ignora o sustituye la animación solicitada.
- Evaluar una alternativa visual de regreso que no dependa de permisos de transición remota.
