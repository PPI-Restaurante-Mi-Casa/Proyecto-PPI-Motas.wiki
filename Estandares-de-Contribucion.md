# Estándares de Contribución y Commits

Para mantener un historial limpio y profesional, el equipo adopta la convención **Conventional Commits v1.0.0**.

## Estructura de Commits
Todo código subido al repositorio debe seguir este formato:
`<tipo>(<alcance>): <descripción>`
`Refs: #<numero_de_issue>`

### Tipos permitidos:
* **feat:** Una nueva característica (Ej. `feat(ui): integrar estilos` o `feat(db): crear modelos`).
* **fix:** Resolución de un error o bug.
* **chore:** Tareas de mantenimiento, configuración de dependencias o subida de recursos (`chore(assets): cargar imagenes`).

## Flujo de Pull Requests (PRs)
1. **Prohibido el Push Directo:** La rama `main` se encuentra protegida. Ningún desarrollador puede subir código directamente.
2. **Revisión de Código (Code Review):** Todo cambio debe enviarse mediante un Pull Request desde la rama individual (`miguel`, `ximena`, `tomas`).
3. **Aprobación Obligatoria:** Se requiere al menos **1 Approve** de otro miembro del equipo antes de que GitHub permita ejecutar el Merge.