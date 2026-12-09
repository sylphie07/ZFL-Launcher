# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Último commit de código/configuración: `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`.
- Kotlin Compose plugin: 2.5.0; la corrección se conserva.
- El usuario reportó cierre inesperado y caída marcada de fluidez con el APK debug en Infinix X6886/Android 16/XOS; al cerrar ZFL recupera fluidez inmediatamente.
- Se modificó únicamente `.github/workflows/ci.yml` para construir y subir APK debug y release, manteniendo unit tests y lint.
- La variante release usa minificación y reducción de recursos según `app/build.gradle.kts`.
- En CI no se inyecta un keystore de publicación; el gradle script usa la firma debug como fallback para release. El APK release resultante sirve para pruebas, no para distribución pública.
- `main` permanece en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se fusionó ni publicó release.

## Hechos confirmados
- `HomeIcon.kt` reporta límites del icono.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt` y usa `LayoutCoordinates.boundsInWindow()`.
- `MainActivity.kt` crea `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)` y lanza con `LauncherApps.startMainActivity`.
- El regreso anima la capa completa de Home (escala 1.15→1.0 y alfa 0→1).
- Configuración: AGP 9.4.1, Gradle Wrapper 9.8.1, Kotlin Compose 2.5.0, compile/target SDK 37, min 31, JVM 17.
- CI anterior run `48235190430`: build debug, unit tests y lint completados correctamente. Artifact debug anterior: 18,197,795 bytes; SHA-256 `722e4872baeb99a8686f4a789859c3a0851ee12bb526959db0b48609941013d5`.
- Debug: `isDebuggable=true`, sin minificación ni reducción de recursos. Release: `isDebuggable=false`, minificación y reducción de recursos activadas.
- No hay mediciones de profiler ni causa raíz identificada para el crash o la caída de fluidez.

## Próximos pasos
1. Comprobar el resultado del CI que construye ambas variantes.
2. Descargar `ZFL-Launcher-release` y probarla en el Infinix X6886.
3. Comparar fluidez y cierres bajo las mismas condiciones.
4. Si release también falla, recopilar logcat/bug report y revisar memoria/GPU antes de modificar la UI.
5. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Workflow actualizado para producir APK release de prueba además de debug. Pendiente que GitHub Actions complete el nuevo run; todavía no hay APK release verificada ni prueba en dispositivo.
