# Decisiones técnicas

## D-001 — Mantener un fork del proyecto original
**Estado:** Adoptada.

Se trabaja sobre el fork público `sylphie07/ZFL-Launcher` para conservar historial y procedencia upstream.

## D-002 — Rama de desarrollo aislada
**Estado:** Aplicada.

La rama `sylphra-development` se crea desde el commit `f760a4862e3235ae71fdb9fe834bcccb32edbb86`. La rama `main` no se usa para cambios propios.

## D-003 — No reescribir el sistema de launcher antes de completar la auditoría
**Estado:** Adoptada.

Primero se debe comprender el flujo de coordenadas, insets, opciones de actividad, temas de ventana y ciclo de vida. No se añadirá una librería de animación sin demostrar que resuelve una limitación real.

## D-004 — No asumir que una animación Compose equivale a una transición entre ventanas
**Estado:** Adoptada.

La animación de regreso actual escala y desvanece el contenido del launcher; no se considerará una transición inversa del icono.

## D-005 — Validación en dispositivo
**Estado:** Pendiente.

La compilación CI verifica que el código compila, pero la percepción y compatibilidad de las animaciones requieren prueba en el Infinix X6886 con Android 16/XOS.

## D-006 — No depender de animaciones remotas privilegiadas
**Estado:** Adoptada.

AOSP protege el registro de animaciones remotas de actividad con `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS`, reservado a firma/sistema/privilegios/Recents. Launcher3 comprueba explícitamente que tiene ese permiso antes de registrar transiciones. Sylphra, como APK convencional, no debe depender de esa API para animar el cierre de otras aplicaciones.
Fuentes:
- https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java

## D-007 — No modificar coordenadas sin evidencia
**Estado:** Adoptada.

La API oficial define las coordenadas de escala relativas a la vista de origen. ZFL usa `boundsInWindow()` junto a `window.decorView`. Antes de introducir compensaciones por insets, densidad o status bar, se debe comprobar la posición real en dispositivo.
Fuente: https://developer.android.com/reference/android/app/ActivityOptions#makeScaleUpAnimation(android.view.View,int,int,int,int)

## D-008 — Alinear Kotlin Compose con AGP y Gradle instalados
**Estado:** Aplicada; CI pendiente.

El repositorio usa AGP 9.4.1 y Gradle 9.8.1. Kotlin 2.4.21 tiene compatibilidad completa declarada solo hasta AGP 9.3.1 y Gradle 9.7.0; Kotlin 2.5.0 cubre AGP 9.4.1 y Gradle 9.8.1. Se actualiza `org.jetbrains.kotlin.plugin.compose` a 2.5.0 en el build raíz. La ejecución CI debe confirmar que la resolución y compilación funcionan.
Fuente: https://kotlinlang.org/docs/gradle-configure-project.html
