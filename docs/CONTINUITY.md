# Continuidad — Sylphra Launcher

## Estado actual
- Rama activa: `sylphra-development`.
- Rama base: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- HEAD inspeccionado al continuar: `67ab4e3a18e29cb130160407c4c5d232a093ace5`.
- Kotlin Compose plugin: 2.5.0; corrección conservada.
- CI run `48239044786`: build debug + release, unit tests y lint exitosos.
- El usuario probó ambos APK (debug y release). Confirma que en release persisten los tres síntomas: cierre inesperado de ZFL, pérdida marcada de fluidez mientras ZFL está activo y recuperación inmediata del teléfono al salir de ZFL.
- Release artifact: 1,897,534 bytes; SHA-256 `d911757e53300dea1d3a5892cd9ba2f9d3c1bc8919c73d27588fe410b95e30c2`; expiraba 2026-12-23.
- La release de CI usa la firma debug como fallback; sirve para pruebas, no distribución.
- Comparación verificada `main...sylphra-development`: 20 commits ahead, 0 behind; únicos archivos distintos de la app son `.github/workflows/ci.yml`, `build.gradle.kts` y documentación. No hay cambios en fuentes Kotlin, recursos o manifest respecto a `main`.
- Diferencia funcional de configuración frente a base: plugin Compose Kotlin 2.4.21 → 2.5.0. Es una variable que merece aislamiento; aún no está demostrado que cause los síntomas.
- `main` permanece en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se modificó.

## Hechos técnicos revisados
- `HomeScreen.kt` crea una copia gráfica del contenido para el desenfoque de overlays mediante `rememberGraphicsLayer`, `recordHomeContent` y `BlurredHomeCopy`. El registro se activa cuando hay overlay y `homeBlur`; el nodo de copia no dibuja si el progreso es cero.
- `HomeBlur.kt` aplica `BlurEffect` a la copia y anima alfa. Esto es un área razonable para medir en GPU, pero no hay evidencia de que sea la causa.
- `WallpaperBlur.kt` genera bitmaps reducidos y blur CPU en `Dispatchers.Default`; la carga y memoria asociadas deben medirse, no asumirse como causa.
- `MainActivity.kt` registra sensor de inclinación solo cuando el modo Liquid Glass, el ajuste de inclinación y una fuente de wallpaper lo requieren; también refresca wallpaper/widgets al volver a primer plano.
- No se han obtenido logcat, bug report, stack trace, Perfetto, FPS, CPU/GPU ni memoria PSS.
- CI exitoso valida compilación, unit tests y lint, no rendimiento ni estabilidad en el Infinix X6886 / Android 16 / XOS.

## Próximos pasos
1. Obtener la traza del cierre (Android bug report o logcat) desde el dispositivo.
2. Medir el coste en reposo y al abrir overlays, con blur y Liquid Glass activados/desactivados de forma aislada.
3. Considerar una compilación de control con la configuración del plugin Compose de upstream para aislar 2.5.0, sin atribuirle causalidad antes de probar.
4. No modificar efectos ni código de app hasta tener una traza o una prueba A/B que señale un componente.
5. Mantener cambios en `sylphra-development`; no fusionar ni modificar `main` sin autorización.

## Último estado de trabajo
Auditoría de repositorio y código realizada. Confirmado que las fuentes de app son idénticas a `main`; la release no resuelve el problema según el usuario. Causa raíz pendiente. No se aplicaron cambios de código de aplicación.
