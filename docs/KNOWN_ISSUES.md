# Problemas conocidos y preguntas abiertas

1. **Apertura no visible en el dispositivo objetivo.** El código usa `ActivityOptions.makeScaleUpAnimation`; falta identificar si la causa está en el origen de coordenadas, insets, configuración de ventana, forma de lanzamiento o comportamiento de XOS.
2. **Regreso genérico.** La animación actual escala/desvanece toda la pantalla de inicio, sin interpolar desde el icono de origen.
3. **Coordenadas de inicio aún no verificadas en dispositivo.** `WindowBounds` está definido en `ui/library/AppLibrary.kt` y usa `LayoutCoordinates.boundsInWindow()`. `MainActivity` usa esos valores con `window.decorView` como referencia de `makeScaleUpAnimation`. No se ha medido si el origen coincide en XOS. La API define las coordenadas respecto al View de origen; no hay base para añadir un offset arbitrario.
4. **Sin prueba automatizada específica de animaciones.** Hay una suite JVM extensa, pero no se identificó cobertura de lanzamiento de actividades ni de transiciones entre ventanas.
5. **CI sin resultado confirmado para esta rama.** El workflow está configurado para push a cualquier rama, pero la consulta de Actions no mostró ejecuciones correspondientes a los commits de documentación. No se debe marcar build como exitoso.
6. **Limitación de verificación.** CI no puede reproducir el comportamiento gráfico de XOS; la validación final requiere que el usuario instale la APK y pruebe apertura/regreso.
7. **Transición inversa remota restringida.** AOSP exige `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` para registrar animaciones remotas; el permiso está limitado a aplicaciones firmadas por la plataforma, privilegiadas o Recents. Launcher3 solo registra sus animaciones de cierre cuando tiene ese permiso. Una APK launcher ordinaria no puede asumir que lo tendrá. Esto descarta usar RemoteAnimationDefinition como solución universal para retorno app→home.
Fuentes:
- https://android.googlesource.com/platform/frameworks/base/+/main/core/res/AndroidManifest.xml
- https://android.googlesource.com/platform/frameworks/base/+/a228b8f9c8ebb75ba24830bdc12a935225715e47/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- https://android.googlesource.com/platform/packages/apps/Launcher3/+/f23e2d1e16/quickstep/src/com/android/launcher3/QuickstepTransitionManager.java
