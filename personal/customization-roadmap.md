# Roadmap de Personalizacion de ZeroClaw

Camino progresivo para dominar y extender el agente. Ordenado de menor a mayor complejidad.

---

## Fase 1: Observar (donde estamos)

- [x] Entender la estructura general
- [x] Entender los traits y como se conectan
- [x] Entender el flujo de mensajes
- [ ] Leer una implementacion concreta de Provider (ej: Anthropic)
- [ ] Leer una implementacion concreta de Channel (ej: Telegram)
- [ ] Leer el sistema de seguridad
- [ ] Leer el sistema de memoria
- [ ] Entender los tests existentes

## Fase 2: Modificar lo existente (primer contacto con el codigo)

- [ ] Modificar un system prompt o template
- [ ] Ajustar configuracion del agente (temperature, max_iterations, etc.)
- [ ] Cambiar comportamiento de un tool existente
- [ ] Agregar un hook simple al message pipeline

## Fase 3: Crear tools custom

Referencia: `src/tools/traits.rs` -> implementar `Tool`

- [ ] Estudiar un tool existente como modelo (ej: shell tool)
- [ ] Crear un tool simple (ej: consulta a una API propia)
- [ ] Registrar el tool en la factory (`src/tools/mod.rs`)
- [ ] Escribir tests para el tool

## Fase 4: Crear un channel custom

Referencia: `src/channels/traits.rs` -> implementar `Channel`

- [ ] Estudiar un channel existente (Telegram es buen modelo)
- [ ] Crear un channel para una plataforma propia
- [ ] Manejar threading y typing indicators
- [ ] Registrar en la factory

## Fase 5: Personalizar el agent loop

Referencia: `src/agent/loop_.rs`

- [ ] Modificar logica de compactacion de historial
- [ ] Agregar pre/post processing a las respuestas
- [ ] Implementar routing inteligente de modelos
- [ ] Customizar memory injection

## Fase 6: Avanzado

- [ ] Crear un provider custom (wrapper de API propia)
- [ ] Implementar un memory backend custom
- [ ] Extender el gateway con endpoints propios
- [ ] Modificar el sistema de seguridad/policies

---

## Referencias clave para cada fase

| Que quiero hacer | Archivo principal | Doc de referencia |
|------------------|-------------------|-------------------|
| Nuevo tool | `src/tools/traits.rs` | `docs/contributing/change-playbooks.md` |
| Nuevo channel | `src/channels/traits.rs` | `docs/contributing/change-playbooks.md` |
| Nuevo provider | `src/providers/traits.rs` | `docs/contributing/change-playbooks.md` |
| Nuevo memory backend | `src/memory/traits.rs` | `docs/contributing/change-playbooks.md` |
| Security changes | `src/security/` | Alto riesgo, revisar con cuidado |
| Config changes | `src/config/schema.rs` | Agregar schema + defaults |
