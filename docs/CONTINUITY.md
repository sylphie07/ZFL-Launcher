# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base de upstream al iniciar: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Documentación inicial creada en `docs/`.
- No se ha cambiado código de la aplicación.
- No se ha verificado una compilación ni se ha descargado una APK.

## Objetivo inmediato
Completar el diagnóstico del comportamiento de `ActivityOptions.makeScaleUpAnimation` en Android 16/XOS antes de modificar código. Después diseñar una animación de regreso que tenga una relación visual con el icono de origen sin simular una API de sistema que no está disponible.

## Hechos confirmados
- `HomeIcon.kt` reporta los límites del icono.
- `WindowBounds` está definido en `ui/library/AppLibrary.kt`; guarda `LayoutCoordinates` mediante `onPlaced` y consulta `boundsInWindow()`.
- `MainActivity.kt` convierte esos límites a `android.graphics.Rect` y crea `ActivityOptions.makeScaleUpAnimation(window.decorView, ...)`.
- El lanzamiento se realiza mediante `LauncherApps.startMainActivity`.
- El tema principal tiene fondo transparente y `windowIsTranslucent=false`.
- El regreso actual anima la capa completa de Home (escala 1.15→1.0 y alfa 0→1).
- Ajustes `openCloseAnimation` y `resumeAnimation` existen.
- SDK configurado: compile/target 37, min 31; JVM 17.
- CI incluye build debug, unit tests y lint; la consulta de Actions no devolvió runs para los commits documentales.

## Pendientes
1. Analizar comportamiento oficial y límites de las opciones de transición disponibles a una aplicación launcher normal.
2. Revisar configuración de insets, edge-to-edge y comportamiento de ventana en Android 16.
3. Definir pruebas observables que el usuario pueda ejecutar en XOS (incluida una comparación de ajustes y lanzamientos).
4. Diseñar un cambio pequeño y reversible; no tocar coordenadas hasta confirmar un desfase.
5. Ejecutar CI con un evento que GitHub Actions registre y verificar resultados/artifacts.
6. Probar APK en Infinix X6886.
7. No fusionar a `main` ni publicar release sin autorización.

## Último estado de trabajo
Auditoría de arquitectura ampliada y documentación actualizada. Ningún archivo Kotlin/XML/Gradle de la aplicación ha sido modificado.
