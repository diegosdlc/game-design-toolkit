## ADDED Requirements

### Requirement: Plantillas reutilizables
El toolkit SHALL proporcionar plantillas Markdown independientes para GDD, TDD, Art Bible y Game Pitch.

#### Scenario: Iniciar un videojuego
- **WHEN** se crea un nuevo proyecto de videojuego
- **THEN** se pueden copiar las plantillas necesarias sin arrastrar información de otros juegos

### Requirement: Documentación visual versionada
El toolkit SHALL documentar el uso de imágenes con rutas relativas y recursos versionados.

#### Scenario: Añadir una referencia visual
- **WHEN** un juego incorpora una referencia gráfica a su documentación
- **THEN** se almacena junto a los documentos y se referencia con una ruta relativa válida

### Requirement: Desarrollo dirigido por especificaciones
El toolkit SHALL definir el flujo OpenSpec como estándar para nuevos repositorios.

#### Scenario: Implementar una funcionalidad nueva
- **WHEN** se propone una funcionalidad
- **THEN** se documentan sus requisitos y criterios de aceptación antes de implementar
- **AND** se verifica la implementación y se archiva el cambio cuando esté completado
