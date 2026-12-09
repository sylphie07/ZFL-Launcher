# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Último commit de código/configuración: `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`.
- Último commit documental previo: `a3070cca2d1028c99733d4a52a55b1c8c3c6802b`.
- CI asociado al código: run `48235190430`, conclusión `success`.
- Plugin Compose Kotlin actualizado de 2.4.21 a 2.5.0.
- CI produjo APK debug; no se ha generado ni probado una APK release.
- El usuario instaló el APK debug en su Infinix X6886 (Android 16/XOS): reportó cierre inesperado de ZFL y una caída marcada de fluidez mientras ZFL está activo. Al cerrar ZFL, el teléfono recupera la fluidez inmediatamente.
- Comparación GitHub `main...sylphra-development`: 17 commits ahead, 0 behind; los únicos archivos diferentes son `build.gradle.kts` y los seis documentos `docs/`. No hay cambios de código de la aplicación respecto a main/upstream.
- `main` permanece en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se fusionó ni publicó release.

## Hechos confirmados
- `HomeIcon.kt` reporta los límites del icono.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; guarda `LayoutCoordinates` mediante `onPlaced` y consulta `boundsInWindow()`.
- `MainActivity.kt` convierte esos límites a `android.graphics.Rect` y crea `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`.
- El lanzamiento se realiza mediante `LauncherApps.startMainActivity`.
- El regreso actual anima la capa completa de Home (escala 1.15→1.0 y alfa 0→1).
- AOSP exige un permiso de nivel firma/privilegiado/Recents para registrar animaciones remotas; no es una base viable para una APK launcher normal.
- Configuración: AGP 9.4.1, Gradle Wrapper 9.8.1, Kotlin Compose plugin 2.5.0, compile/target SDK 37, min 31, JVM 17.
- CI run `48235190430`, commit `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`: éxito. Build debug, unit tests y lint completados.
- Artifact debug: 18,197,795 bytes; SHA-256 `722e4872baeb99a8686f4a789859c3a0851ee12bb526959db0b48609941013d5`; expiración 2026-12-23.
- `app/build.gradle.kts`: debug tiene `isDebuggable=true`, `isMinifyEnabled=false`, `isShrinkResources=false`; release tiene `isDebuggable=false`, minificación y reducción de recursos activadas. El workflow CI actual solo construye `:app:assembleDebug`.
- La variante debug puede tener rendimiento y consumo distintos de release; todavía no hay una comparación equivalente con la versión original instalada por el usuario.
- La caída de fluidez y recuperación al cerrar ZFL son observaciones del usuario, no mediciones de profiler ni una causa raíz identificada.

## Próximos pasos
1. Preparar una ejecución CI que genere una APK release instalable, sin cambiar el código de la app.
2. Comparar debug y release en el Infinix con las mismas condiciones y observar si persisten el cierre y la caída de fluidez.
3. Si release también falla, obtener un informe de errores/logcat de Android inmediatamente después del cierre y revisar consumo de memoria/GPU.
4. No modificar efectos, desenfoque, animaciones ni otras partes de UI hasta tener evidencia de la causa.
5. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Auditoría de diferencias y registro del primer test real en dispositivo. No se aplicaron cambios de código. Pendiente comparar la variante release; la causa del cierre y del consumo excesivo sigue sin determinarse.
