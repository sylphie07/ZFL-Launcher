# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Último commit de código/configuración: `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`.
- CI asociado: run `48235190430`, conclusión `success`.
- Documentación técnica persistente en `docs/`.
- Corrección de configuración Gradle aplicada: plugin Compose Kotlin 2.4.21 → 2.5.0.
- Build debug, pruebas unitarias JVM y lint terminaron correctamente en GitHub Actions.
- Artifact debug `ZFL-Launcher-debug` generado (17,? MB; descarga disponible desde la ejecución CI hasta el 2026-12-23).
- Ningún archivo Kotlin, XML, manifest o recurso visual de la aplicación fue modificado en esta etapa.

## Objetivo inmediato
Descargar e instalar el APK debug generado por CI en el Infinix X6886 (Android 16/XOS) y comprobar el comportamiento real de apertura y regreso de aplicaciones. Después continuar el diagnóstico de animaciones.

## Hechos confirmados
- `HomeIcon.kt` reporta los límites del icono.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; guarda `LayoutCoordinates` mediante `onPlaced` y consulta `boundsInWindow()`.
- `MainActivity.kt` convierte esos límites a `android.graphics.Rect` y crea `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`.
- La API oficial define startX/startY relativos a la vista de origen. La implementación AOSP suma la posición de esa vista en pantalla. Falta comprobar el alineamiento exacto en el dispositivo.
- El lanzamiento se realiza mediante `LauncherApps.startMainActivity`.
- El tema principal tiene fondo transparente y `windowIsTranslucent=false`.
- El regreso actual anima la capa completa de Home (escala 1.15→1.0 y alfa 0→1).
- Ajustes `openCloseAnimation` y `resumeAnimation` existen.
- AOSP exige un permiso de nivel firma/privilegiado/Recents para registrar animaciones remotas; no es una base viable para una APK launcher normal.
- Configuración: AGP 9.4.1, Gradle Wrapper 9.8.1, Kotlin Compose plugin 2.5.0, compile/target SDK 37, min 31, JVM 17.
- La matriz oficial de Kotlin 2.5.0 cubre Gradle 9.8.1 y AGP 9.4.1.
- CI run `48235190430`, commit `0539fb2ae4631b8d74b82dcf854e1c03b958e0f1`: éxito. El job `Build, test, lint` completó todos sus pasos, incluyendo build debug, unit tests, lint y subida de artefactos.
- Artifact `ZFL-Launcher-debug`: 18,197,795 bytes; SHA-256 `722e4872baeb99a8686f4a789859c3a0851ee12bb526959db0b48609941013d5`; expira el 2026-12-23.
- `main` permanece en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se fusionó ni publicó release.

## Pendientes
1. Descargar el artifact `ZFL-Launcher-debug` desde la ejecución CI.
2. Instalar y probar en Infinix X6886: apertura de apps, regreso al launcher, animaciones activadas/desactivadas.
3. Registrar qué aplicaciones se probaron y el comportamiento observado; no inferir resultados antes de la prueba.
4. Analizar insets y coordenadas en la ventana real de Android 16/XOS.
5. Revisar si XOS respeta `ActivityOptions.makeScaleUpAnimation` al iniciar apps por `LauncherApps`.
6. Definir una animación de regreso visual sin control remoto de la ventana externa.
7. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Corrección Kotlin Compose 2.5.0 validada por CI. Build debug, pruebas JVM y lint completados con éxito. Artifact generado y disponible temporalmente en GitHub Actions. No hay todavía validación visual en el dispositivo.