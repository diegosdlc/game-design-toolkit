# Pipeline de arte 3D: Blender + Godot desde tablet

Estándar para proyectos con recursos 3D; no obliga a incorporar Blender a juegos 2D ni a modelar todos los recursos con él.

## Flujo
1. Definir pieza, escala, orientación, silueta y concepto en Art Bible. Aprobar el concepto antes de producir.
2. Versionar scripts Python de Blender o modelos manuales .blend en el repositorio. Usar `main` por defecto; abrir PR solo a petición del propietario.
3. CI sin interfaz gráfica: instalar una versión registrada de Blender, ejecutar con --background --factory-startup --python-exit-code 1, guardar fuente editable y exportar GLB.
4. Importar GLB en Godot antes de las pruebas/exportación web. Las escenas .tscn contienen pivotes, colisiones, anclajes y lógica; no duplicar reglas en el modelo.
5. Publicar taller de modelos en Pages (main o preview por PR cuando se solicite) (rotación, zoom, comparación y descarga GLB); probar también el juego web en tablet.
6. Revisar visualmente, ejecutar pruebas y comprobar CI; si se solicita PR, aprobarla antes del merge.

## Convenciones
- art/concepts/: referencias y licencias.
- art/scripts/: generadores y exportadores.
- art/blender/overrides/: fuentes manuales autorizadas; prevalecen frente al generador.
- art/generated/: fuentes .blend reproducibles, descargables como artefacto CI; no sobreescribir overrides.
- game/assets/models/generated/: GLB de ejecución; no versionar artefactos reproducibles salvo decisión documentada. Si el editor local requiere archivos, descargar artefacto de CI y extraerlo en la raíz.
- Identificadores estables por asset, variante y versión; manifest o catálogo, sin depender de nombres de usuario.
- Unidades métricas, pivote en contacto con suelo, Blender Z arriba; exportación glTF Y arriba. Fijar frente y tamaño según proyecto.
- Preferir low-poly, materiales simples, texturas compactas, sin plugins de Blender obligatorios. Registrar límites concretos por proyecto, medir rendimiento y memoria WebGL.
- Archivos manuales grandes: valorar Git LFS según coste, cuotas y compatibilidad del runner; nunca publicar material privado en Pages.
- Scripts generativos y fuentes manuales son editables, pero los binarios no se fusionan bien: una persona por asset durante su edición.
- No ejecutar código de PR en workflows privilegiados; build en CI de solo lectura y publicar exclusivamente artefactos de commits autorizados y comprobados.

## Desde tablet
ChatGPT + GitHub para conceptos, scripts, PR y revisión de previews. Godot Android puede editar escenas y consumir GLB sin Blender. Para edición manual avanzada, Blender de escritorio o remoto; guardar el .blend en overrides mediante PR. Mantener artefactos descargables y un fallback local cuando proceda.

## Criterios de aceptación
- CI exporta e importa modelos sin errores; fuentes manuales no se alteran.
- Taller accesible con gestos táctiles y rutas relativas bajo el prefijo de Pages.
- Preview web jugable y pruebas existentes verdes; sin cambios de lógica por sustituir modelos.
- Fuente editable recuperable y versión de herramienta registrada. Verificar límites de tamaño y orientación por asset.
