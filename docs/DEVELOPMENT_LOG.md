# Registro cronológico de desarrollo

## 2026-12-09 — Inicio y auditoría de Sylphra Launcher

### Inspección inicial
- Repositorio: `sylphie07/ZFL-Launcher`.
- Rama predeterminada: `main`.
- Commit base: `f760a4862e3235ae71fdb9fe834bcccb32edbb86`.
- Fork público del upstream `nihmadev/ZFL-Launcher`.
- Licencia declarada: GPL-3.0.

### Cambios y análisis previos
- Creada la rama `sylphra-development` desde el commit base.
- Añadidos seis documentos de continuidad y arquitectura en `docs/`.
- Modificado `build.gradle.kts`: plugin Compose Kotlin 2.4.21 → 2.5.0.
- CI run `48235190430` validó build debug, unit tests y lint; generó artifact debug.
- No se modificaron fuentes Kotlin, XML, manifest ni recursos de la aplicación.
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, ajustes, manifest, tema y workflows.
- Apertura: `ActivityOptions.makeScaleUpAnimation`; regreso: animación Compose de escala/alfa aplicada a Home.
- AOSP limita las animaciones remotas de cierre a apps con permiso privilegiado.

### Primer test del usuario en dispositivo — reporte, no diagnóstico
- Dispositivo: Infinix X6886, Android 16/XOS.
- El usuario reportó cierre inesperado de ZFL y caída marcada de fluidez mientras estaba activo; al cerrar ZFL, el teléfono recupera fluidez inmediatamente.
- El usuario indicó que la versión original del repositorio rendía al 100%; no se documentó si la build original era debug o release.
- Comparación GitHub previa: 17 commits ahead, 0 behind; solo diferencias de build config y docs, sin cambios de fuentes de app.
- El APK instalado fue debug: debuggable y sin minificación/reducción de recursos. La variante release tiene R8/minificación y reducción de recursos.
- Causa del cierre y consumo no identificada. No hay logcat ni métricas de profiler.

### Cambio aplicado en esta continuación
- Rama verificada antes de modificar: `sylphra-development`, HEAD `b571228217b4a53e53ab76aad162d354624cc5a5`.
- `main` verificada en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se modifica.
- Archivo funcional de workflow modificado: `.github/workflows/ci.yml`.
- La tarea Gradle del CI ahora ejecuta `:app:assembleDebug`, `:app:assembleRelease`, `:app:testDebugUnitTest` y `:app:lintDebug`.
- Se añadió la subida del artifact `ZFL-Launcher-release`, conservando `ZFL-Launcher-debug` y los reportes.
- No se modificó código de la aplicación ni la versión Kotlin Compose 2.5.0.
- La configuración de firma del proyecto usa la firma debug como fallback cuando `ZFL_KEYSTORE_FILE` no está definido. El artifact release del CI será una build de prueba instalable, no una publicación firmada con una clave de distribución propia.

### Estado de verificación
- Aplicado: actualización del workflow para compilar release y subir el artifact.
- Aplicado: actualización de continuidad y registro técnico.
- Pendiente de verificar: nuevo CI, existencia/descarga del artifact release, instalación y rendimiento en el dispositivo.
- No se declara éxito de build hasta que GitHub Actions termine.

### Próximos pasos
1. Verificar el nuevo run de Actions y el job.
2. Si compila, descargar `ZFL-Launcher-release` desde el run.
3. Instalar y comparar el comportamiento con debug/original en el Infinix.
4. Si falla, obtener logcat/bug report y perfilar; no quitar blur/animaciones a ciegas.
5. Mantener todo en `sylphra-development`; no tocar `main`.
