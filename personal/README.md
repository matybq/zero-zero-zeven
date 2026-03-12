# ZeroClaw — Base de Conocimiento Personal

## Sobre mí

- Programador con experiencia en **Ruby, Python y Java**
- Aprendiendo **Rust** estudiando el codebase de ZeroClaw
- Objetivo: dominar el proyecto para luego **personalizar y extender** mi agente

## Estado actual del aprendizaje

- [x] Estructura general del proyecto (módulos, carpetas)
- [x] Los 7 traits principales y cómo se conectan
- [x] Flujo completo de un mensaje (canal → agente → LLM → respuesta)
- [x] Patrones de Rust del proyecto (async_trait, Box/Arc, Builder, factories...)
- [x] Sistema de wiring: cómo se ensambla todo al iniciar
- [ ] Lectura profunda de una implementación concreta de Provider
- [ ] Lectura profunda de una implementación concreta de Channel
- [ ] Sistema de seguridad y políticas
- [ ] Sistema de memoria y embeddings
- [ ] Testing patterns del proyecto
- [ ] Crear mi primer tool custom
- [ ] Crear mi primer channel custom
- [ ] Modificar el agent loop

## Archivos en esta carpeta

| Archivo | Contenido |
|---------|-----------|
| `architecture.md` | Arquitectura completa: módulos, traits, flujo de mensajes |
| `rust-patterns.md` | Patrones de Rust del proyecto con equivalencias Java/Ruby/Python |
| `customization-roadmap.md` | Roadmap para personalizar el agente |
| `journal/` | Bitácora de sesiones de estudio |

## Instrucciones para Claude (léeme siempre)

Cuando inicies una nueva conversación conmigo en este proyecto:

1. **Lee este README** para saber quién soy y en qué punto estoy
2. **Consulta la memoria del proyecto** en `~/.claude/projects/` para contexto adicional
3. **No me expliques Rust básico** — sé programar, necesito las explicaciones en términos de equivalencias con Java/Ruby/Python
4. **Siempre persiste conocimiento nuevo** en esta carpeta `personal/`, no solo en memoria local de Claude
5. **Actualiza el checklist** de estado de aprendizaje cuando completemos un tema
6. **Habla en español** conmigo

## Multi-dispositivo

Trabajo desde distintas computadoras. Esta carpeta `personal/` es la fuente de verdad.
La memoria local de Claude (`~/.claude/`) es un complemento que puede reconstruirse leyendo estos archivos.
