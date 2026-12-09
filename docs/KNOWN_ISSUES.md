# Problemas conocidos y preguntas abiertas

1. **Apertura no visible en el dispositivo objetivo.** El código usa `ActivityOptions.makeScaleUpAnimation`; falta identificar si el origen está en coordenadas, insets, configuración de ventana, forma de lanzamiento o comportamiento de XOS.
2. **Regreso genérico.** La animación actual escala/desvanece toda la pantalla de inicio, sin interpolar desde el icono de origen.
3. **Coordenadas no auditadas por completo.** `HomeIcon` declara límites en coordenadas de ventana y `MainActivity` los convierte directamente a rectángulo Android. Falta revisar la implementación real de `WindowBounds`, densidad, decor view e insets.
4. **Pruebas en dispositivo no disponibles desde CI.** La CI puede compilar y ejecutar pruebas instrumentadas/unidades que el proyecto tenga, pero no reproduce XOS.
5. **Documentación upstream ausente.** No se encontró carpeta `docs/` en el árbol inicial del fork.
