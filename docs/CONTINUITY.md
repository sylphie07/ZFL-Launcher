# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Último commit inspeccionado antes de esta corrección: `b13e4c021ad3320832f604322efd4abedfe979b1`.
- Documentación técnica persistente en `docs/`.
- Corrección de configuración Gradle aplicada en esta rama: plugin Compose Kotlin 2.4.21 → 2.5.0.
- Ningún archivo Kotlin, XML, manifest o recurso visual de la aplicación fue modificado.
- La nueva versión aún no ha sido validada por CI.

## Objetivo inmediato
Confirmar que la configuración Gradle se resuelve con Kotlin Compose 2.5.0 y que CI completa build debug, pruebas JVM y lint. Después continuar diagnóstico de animaciones Android 16/XOS.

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
- Configuración: AGP 9.4.1, Gradle Wrapper 9.8.1, Kotlin Compose plugin actualizado a 2.5.0, compile/target SDK 37, min 31, JVM 17.
- La matriz oficial de Kotlin 2.5.0 cubre Gradle 9.8.1 y AGP 9.4.1.
- CI run 48234637269 falló en configuración raíz al resolver el marcador del plugin Compose 2.4.21; build, tests y lint no llegaron a ejecutarse. La versión 2.4.21 existe en Plugin Portal, así que no se documenta como versión inexistente.

## Pendientes
1. Revisar la siguiente ejecución CI tras el cambio a Kotlin Compose 2.5.0.
2. Si CI falla, leer el primer error real del nuevo log antes de tocar más dependencias.
3. Analizar insets y coordenadas en la ventana real de Android 16/XOS.
4. Revisar si XOS respeta `ActivityOptions.makeScaleUpAnimation` al iniciar apps por `LauncherApps`.
5. Evaluar opciones públicas de lanzamiento como pruebas comparativas, no como soluciones verificadas.
6. Definir una animación de regreso visual sin control remoto de la ventana externa.
7. Probar APK en Infinix X6886 cuando CI genere un artefacto válido.
8. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Corrección de compatibilidad de la versión del plugin Compose aplicada en `build.gradle.kts`; documentación de arquitectura, incidencias, decisiones, contexto, continuidad y registro actualizada. Resultado de CI posterior al cambio: pendiente.
