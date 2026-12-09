# Arquitectura técnica (auditoría inicial)

## Plataforma y compilación
- Aplicación Android nativa, Kotlin y Jetpack Compose.
- Módulo principal: `:app`.
- `compileSdk = 37`, `targetSdk = 37`, `minSdk = 31`.
- Java/Kotlin bytecode target: JVM 17.
- Compose BOM: `2026.09.00`.
- Gradle CI: `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`.

## Flujo de apertura
1. `HomeIcon.kt` mantiene un `WindowBounds` para el icono y llama `onTap` con `iconBounds.current()`.
2. `WindowBounds` está definido en `ui/library/AppLibrary.kt` (no en un archivo propio). Usa `Modifier.onPlaced` para guardar `LayoutCoordinates` y obtiene `boundsInWindow()` al solicitarlo.
3. `HomeCallbacks.kt` entrega el rectángulo a `LauncherActions.launch(app, iconBounds)`.
4. `MainActivity.kt` convierte los límites Compose a `android.graphics.Rect` redondeando sus cuatro coordenadas.
5. Si `openCloseAnimation` está activo, construye `ActivityOptions.makeScaleUpAnimation(window.decorView, left, top, width, height)`.
6. Inicia la actividad con `LauncherApps.startMainActivity(component, user, source, options)`.

### Observación de coordenadas
El rectángulo procede de `boundsInWindow()` y se usa como coordenadas de inicio de una animación cuyo view de referencia es `window.decorView`. Esto parece una pareja intencional, pero aún no se ha verificado en ejecución la relación exacta entre el origen de coordenadas de Compose, el decor view y los insets en Android 16/XOS. No se debe alterar la conversión sin una prueba que demuestre el desfase.

## Flujo de regreso
1. `MainActivity.onStop()` marca `leftHome = true`.
2. En `onResume()`, si `leftHome` sigue activo, emite `vm.returnedHome`.
3. `HomeScreen.kt` escucha el evento y, si `resumeAnimation` está activo, anima un `Animatable` de 0 a 1 con `Motion.expand()`.
4. La capa raíz del Home aplica escala 1.15→1.0 y alfa 0→1.

Esta animación afecta al escritorio completo; no tiene una referencia espacial al icono de origen.

## Ventana y manifest
- `Theme.ZFL` usa `windowShowWallpaper=true`, fondo transparente y `windowIsTranslucent=false`.
- `MainActivity` usa `singleTask`, orientación portrait, `excludeFromRecents=true`, `resizeableActivity=false`, `taskAffinity=""` y filtro HOME.
- La pantalla de ajustes usa un tema opaco independiente.
- Estas decisiones afectan el contexto de ventana y deben conservarse durante las pruebas.

## CI y pruebas existentes
- `.github/workflows/ci.yml` ejecuta build debug, unit tests y lint en cada push a ramas, PR o ejecución manual; publica APK debug y reportes como artifacts.
- `.github/workflows/release.yml` publica releases únicamente desde `main` cuando cambia la versión y requiere secretos de firma.
- Existen numerosas pruebas JVM bajo `app/src/test`; no se encontró una prueba dedicada a la transición de lanzamiento/regreso.
- No aparece una ejecución CI asociada a los commits de documentación en la consulta de Actions realizada durante esta sesión. Por tanto, no hay resultado de compilación verificado.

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
- `app/build.gradle.kts`
- `.github/workflows/ci.yml`

## Pendiente
- Comprobar origen de coordenadas/insets en el dispositivo.
- Identificar si XOS ignora o sustituye la animación solicitada.
- Evaluar API pública soportada para una transición de retorno vinculada a icono sin privilegios de sistema.
