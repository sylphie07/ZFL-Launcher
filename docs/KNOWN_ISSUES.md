# Problemas conocidos y preguntas abiertas

1. **Apertura no visible en el dispositivo objetivo.** El código usa `ActivityOptions.makeScaleUpAnimation`; falta identificar si la causa está en el origen de coordenadas, insets, configuración de ventana, forma de lanzamiento o comportamiento de XOS.
2. **Regreso genérico.** La animación actual escala/desvanece toda la pantalla de inicio, sin interpolar desde el icono de origen.
3. **Coordenadas de inicio aún no verificadas en dispositivo.** `WindowBounds` está definido en `ui/library/AppLibrary.kt` y usa `LayoutCoordinates.boundsInWindow()`. `MainActivity` usa esos valores con `window.decorView` como referencia de `makeScaleUpAnimation`. No se ha medido si el origen coincide en XOS.
4. **Sin prueba automatizada específica de animaciones.** Hay una suite JVM extensa, pero no se identificó cobertura de lanzamiento de actividades ni de transiciones entre ventanas.
5. **CI sin resultado confirmado para esta rama.** El workflow está configurado para push a cualquier rama, pero la consulta de Actions no mostró ejecuciones correspondientes a los commits de documentación. No se debe marcar build como exitoso.
6. **Limitación de verificación.** CI no puede reproducir el comportamiento gráfico de XOS; la validación final requiere que el usuario instale la APK y pruebe apertura/regreso.
7. **Transición inversa de ventana.** No se ha identificado aún una API pública que permita al launcher animar de forma fiable la ventana de otra aplicación de vuelta al icono sin privilegios de sistema.
