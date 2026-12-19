## ADDED Requirements
### Requirement: Tablet-first 3D asset pipeline
The toolkit SHALL document an optional-for-2D, standardized pipeline for 3D games with editable Blender sources, GLB exports and PR previews.

#### Scenario: Artist reviews a model from a tablet
- **WHEN** a model is changed in a PR
- **THEN** the project provides a browser preview and recoverable editable source without requiring local Blender.

#### Scenario: Manual edit
- **WHEN** an artist supplies an authoritative blend override
- **THEN** automated generation preserves that source and exports its GLB.
