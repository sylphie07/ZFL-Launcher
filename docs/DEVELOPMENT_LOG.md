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
- CI run `48235190430` validó build debug, unit tests y lint.
- Inspeccionados `MainActivity.kt`, `HomeIcon.kt`, `HomeCallbacks.kt`, `HomeScreen.kt`, `AppLibrary.kt`, ajustes, manifest, tema y workflows.
- Apertura: `ActivityOptions.makeScaleUpAnimation`; regreso: animación Compose de escala/alfa aplicada a Home.
- AOSP limita las animaciones remotas de cierre a apps con permiso privilegiado.

### Primer test del usuario en dispositivo — reporte, no diagnóstico
- Dispositivo: Infinix X6886, Android 16/XOS.
- El usuario reportó cierre inesperado de ZFL y caída marcada de fluidez mientras estaba activo; al cerrar ZFL, el teléfono recupera fluidez inmediatamente.
- El usuario indicó que la versión original del repositorio rendía al 100%; no se documentó si la build original era debug o release.
- La comparación de archivos no encontró cambios de código fuente de la app en el fork; sí cambios de configuración y documentación.
- El APK inicialmente probado era debug, sin minificación/reducción de recursos.
- Causa del cierre y consumo no identificada. No hay logcat ni métricas de profiler.

### Compilación release para comparación
- Rama verificada antes de modificar: `sylphra-development`, HEAD previo `b571228217b4a53e53ab76aad162d354624cc5a5`.
- `main` verificada en `f760a4862e3235ae71fdb9fe834bcccb32edbb86`; no se modificó.
- Archivo modificado: `.github/workflows/ci.yml`.
- CI ejecuta `:app:assembleDebug`, `:app:assembleRelease`, `:app:testDebugUnitTest` y `:app:lintDebug`; sube artifacts debug, release y reportes.
- Commit: `085df8d06d59e596b0c39df3f357eed5c8f1f1cb`.
- CI run `48239044786`: conclusión `success`; build debug, build release, unit tests y lint completados.
- Artifact release: 1,897,534 bytes; SHA-256 `d911757e53300dea1d3a5892cd9ba2f9d3c1bc8919c73d27588fe410b95e30c2`; expiración 2026-12-23.
- Artifact debug: 18,197,781 bytes; SHA-256 `ad74778ca62d06c0a98f101aa1d1cddc818800f76915753e8997f4ff5da4377c`; expiración 2026-12-23.
- La firma release usa fallback de firma debug si no se configura `ZFL_KEYSTORE_FILE`; artifact solo para pruebas.

### Resultado de prueba release — reporte del usuario
- El usuario instaló el APK release generado por el run `48239044786`.
- Reportó: “sigue fallando”.
- No se ha aclarado si persisten los dos síntomas previos (cierre inesperado y pérdida marcada de fluidez) o solo uno.
- No se ha recibido logcat, bug report, stack trace ni medición de rendimiento.
- La hipótesis de que el problema fuera únicamente la configuración debug queda descartada como explicación suficiente, según la prueba del usuario.
- No se identifica todavía la causa raíz; no se aplicaron cambios de código de la app.

### Estado de verificación
- Aplicado: actualización del workflow para generar y subir release junto a debug.
- Verificado: CI completo exitosamente en ambas variantes, unit tests y lint.
- Reportado por usuario: release instalada y problema persistente.
- No verificado: naturaleza exacta del fallo en release, excepción asociada, consumo de RAM/GPU, FPS o causa raíz.

### Próximos pasos
1. Preguntar si release sigue cerrándose, si solo presenta lentitud o si presenta ambos.
2. Si hay crash, conseguir Android bug report/logcat con stack trace.
3. Si solo hay lentitud, aislar carga gráfica y procesos con medidas comparables; no retirar blur/animaciones sin evidencia.
4. Mantener todo en `sylphra-development`; no tocar `main`.
