# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Último commit de configuración: `085df8d06d59e596b0c39df3f357eed5c8f1f1cb`.
- Kotlin Compose plugin: 2.5.0; la corrección se conserva.
- CI run `48239044786`: conclusión `success`; compiló debug y release, ejecutó unit tests y lint.
- Artifact `ZFL-Launcher-release`: 1,897,534 bytes; SHA-256 `d911757e53300dea1d3a5892cd9ba2f9d3c1bc8919c73d27588fe410b95e30c2`; expira 2026-12-23.
- Artifact `ZFL-Launcher-debug`: 18,197,781 bytes; SHA-256 `ad74778ca62d06c0a98f101aa1d1cddc818800f76915753e8997f4ff5da4377c`; expira 2026-12-23.
- El usuario instaló el APK release y reportó que el problema persiste. Aún no se precisó si persisten ambos síntomas (cierre inesperado y pérdida de fluidez) o solo uno; no se ha obtenido logcat.
- La release de CI usa la firma debug como fallback; es una build de prueba, no una publicación con clave de distribución.
- No se ha modificado código de la aplicación desde upstream; las diferencias siguen limitadas a configuración de Gradle/workflow y documentación.
- `main` permanece en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se fusionó ni publicó release.

## Hechos confirmados
- `HomeIcon.kt` reporta límites del icono.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt` y usa `LayoutCoordinates.boundsInWindow()`.
- `MainActivity.kt` crea `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)` y lanza con `LauncherApps.startMainActivity`.
- El regreso anima la capa completa de Home (escala 1.15→1.0 y alfa 0→1).
- Configuración: AGP 9.4.1, Gradle Wrapper 9.8.1, Kotlin Compose 2.5.0, compile/target SDK 37, min 31, JVM 17.
- CI run `48235190430`: build debug, unit tests y lint completados correctamente.
- CI run `48239044786`: build debug, build release, unit tests y lint completados correctamente.
- Debug: `isDebuggable=true`, sin minificación ni reducción de recursos. Release: `isDebuggable=false`, minificación y reducción de recursos activadas.
- No hay mediciones de profiler, logcat ni causa raíz identificada para el crash o la caída de fluidez.
- El test release en el dispositivo del usuario no resolvió el problema, según su reporte.

## Próximos pasos
1. Precisar cuál de los síntomas persiste en release: crash al abrir/usar, caída de FPS/fluidez, o ambos.
2. Obtener un registro del cierre (Android bug report o logcat) si persiste el crash; sin stack trace no atribuir causa.
3. Si el síntoma es rendimiento, medir/aislar con monitor de uso de batería/servicios y opciones del launcher, cambiando una variable por vez.
4. Revisar código fuente solo después de contar con evidencia del síntoma concreto y su traza.
5. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Verificado CI exitoso para debug + release, unit tests y lint. El usuario probó el APK release y reportó que sigue fallando. No se aplicaron cambios de app; causa raíz pendiente de identificar.
