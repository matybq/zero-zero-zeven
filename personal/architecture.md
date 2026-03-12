# Arquitectura de ZeroClaw

## Vista de pájaro

```
src/
├── main.rs          → CLI entrypoint (clap), ruteo de comandos
├── lib.rs           → re-exporta todos los módulos
├── config/          → esquema TOML, carga y merge de configuración
├── agent/           → loop de orquestación (LLM <-> tools)
│   ├── agent.rs     → struct Agent + AgentBuilder
│   ├── loop_.rs     → run_tool_call_loop() — el corazón del agente
│   ├── dispatcher.rs→ parseo de tool calls (nativo / XML)
│   ├── prompt.rs    → construcción de system prompt
│   └── memory_loader.rs → inyección de contexto de memoria
├── providers/       → backends LLM (OpenAI, Anthropic, Gemini, Ollama...)
├── channels/        → plataformas de mensajería (Telegram, Discord, Slack...)
├── tools/           → capacidades del agente (shell, archivos, browser...)
├── memory/          → persistencia (SQLite, Postgres, Markdown, Qdrant)
├── gateway/         → servidor HTTP para webhooks
├── security/        → políticas, sandbox, secretos
├── observability/   → métricas y eventos (log, Prometheus, OTel)
├── runtime/         → adaptadores de entorno (native, docker)
├── peripherals/     → hardware (STM32, RPi GPIO)
└── daemon/          → supervisión de procesos
```

Cada módulo sigue el mismo patrón interno:
- `traits.rs` → define la interfaz (trait)
- `mod.rs` → función factory `create_*()` que despacha por nombre
- `*.rs` → implementaciones concretas

---

## Los 7 traits principales

| Trait | Archivo | Métodos clave |
|-------|---------|---------------|
| `Provider` | `src/providers/traits.rs` | `chat()`, `chat_with_system()`, `capabilities()` |
| `Channel` | `src/channels/traits.rs` | `listen(tx)`, `send(msg)`, `health_check()` |
| `Tool` | `src/tools/traits.rs` | `name()`, `execute()`, `parameters_schema()` |
| `Memory` | `src/memory/traits.rs` | `store()`, `recall()`, `forget()`, `list()` |
| `Observer` | `src/observability/traits.rs` | `record_event()`, `record_metric()` |
| `RuntimeAdapter` | `src/runtime/traits.rs` | `has_shell_access()`, `build_shell_command()` |
| `Peripheral` | `src/peripherals/traits.rs` | `connect()`, `tools()`, `health_check()` |

Todos requieren `Send + Sync` para funcionar con Tokio multi-thread.

---

## Flujo de un mensaje (end-to-end)

```
                         ┌─────────────────────────────────────────┐
                         │           CHANNEL (Telegram)            │
                         │                                         │
  Usuario escribe ──────>│  listen(tx: Sender<ChannelMessage>)     │
  "Que hora es?"         │     ↓ crea ChannelMessage {             │
                         │       sender, content, channel, ...     │
                         │     }                                   │
                         │     tx.send(msg).await ─────────────────┼──>
                         └─────────────────────────────────────────┘   │
                                                                       │
                         ┌─────────────────────────────────────────┐   │
                         │       DISPATCH LOOP (channels/mod.rs)   │<──┘
                         │                                         │
                         │  rx.recv().await -> msg                 │
                         │  semaphore.acquire() // control concurr.│
                         │  tokio::spawn(process_channel_message)  │
                         └──────────────┬──────────────────────────┘
                                        │
                         ┌──────────────v──────────────────────────┐
                         │    PROCESS MESSAGE                      │
                         │                                         │
                         │  1. Hooks (on_message_received)         │
                         │  2. Comandos runtime (/models, /session)│
                         │  3. Auto-save a memory (>20 chars)      │
                         │  4. Cargar historial de conversacion     │
                         │  5. Recall memories relevantes          │
                         │  6. Construir system prompt             │
                         └──────────────┬──────────────────────────┘
                                        │
                         ┌──────────────v──────────────────────────┐
                         │    AGENT LOOP (agent/loop_.rs)          │
                         │    run_tool_call_loop()                 │
                         │                                         │
                         │  loop {                                 │
                         │    response = provider.chat(            │
                         │      messages, tools                    │
                         │    ).await                              │
                         │                                         │
                         │    if response.tool_calls.is_empty() {  │
                         │      break; // respuesta final          │
                         │    }                                    │
                         │                                         │
                         │    for call in tool_calls {             │
                         │      result = tool.execute(call).await  │
                         │      messages.push(tool_result)         │
                         │    }                                    │
                         │  } // max 10 iteraciones                │
                         └──────────────┬──────────────────────────┘
                                        │
                         ┌──────────────v──────────────────────────┐
                         │    RESPUESTA                            │
                         │                                         │
                         │  channel.send(SendMessage {             │
                         │    content: "Son las 15:30",            │
                         │    recipient: msg.reply_target,         │
                         │    thread_ts: msg.thread_ts,            │
                         │  }).await                               │
                         │                                         │
                         │  Actualizar historial de conversacion   │
                         │  observer.record_event(TurnComplete)    │
                         └─────────────────────────────────────────┘
```

### Tipos de datos en transito

| Etapa | Tipo | Descripcion |
|-------|------|-------------|
| Canal -> Dispatch | `ChannelMessage` | id, sender, content, channel, timestamp |
| Dispatch -> Agent | `Vec<ChatMessage>` | historial con role: user/assistant/system/tool |
| Agent -> Provider | `ChatRequest` | messages + tool specs |
| Provider -> Agent | `ChatResponse` | text + tool_calls + usage |
| Agent -> Tool | `ToolCall` | name + arguments (JSON) |
| Tool -> Agent | `ToolResult` | success + output |
| Agent -> Canal | `SendMessage` | content + recipient + thread_ts |

---

## Como se ensambla todo al iniciar

```rust
// En start_channels() — el "main" real del runtime
let provider = create_resilient_provider(&config);     // Factory
let observer = create_observer(&config.observability); // Factory
let runtime  = create_runtime(&config.runtime);        // Factory
let memory   = create_memory(&config.memory);          // Factory
let security = SecurityPolicy::from_config(&config);   // Directo
let tools    = all_tools_with_runtime(                 // Factory compuesta
    config, &security, runtime, memory, ...
);
let channels = collect_configured_channels(&config);   // Factory

// Todo envuelto en Arc<dyn Trait> para compartir entre tasks async
// Luego inicia el dispatch loop que conecta channels <-> agent <-> provider
```

Equivalencia Java: un `main()` que instancia beans manualmente en vez de usar Spring `@Autowired`. Mas verboso pero 100% explicito.

---

## Decisiones arquitectonicas

| Decision | Alternativa rechazada | Razon |
|----------|----------------------|-------|
| Traits + factories manuales | Framework DI | Explicito, sin overhead de reflexion |
| `async_trait` | Async fn in traits (inestable) | Compatibilidad con trait objects |
| `anyhow::Result` | Tipos de error por modulo | Pragmatismo — es una app, no una lib |
| `Arc<dyn Trait>` | Generics monomorphized | Necesita dispatch dinamico (config-driven) |
| `mpsc::channel` | Shared queue con mutex | Back-pressure natural, idiomatic Tokio |
| Feature gates | Runtime feature flags | Zero-cost: codigo no compilado no existe |
| Builder pattern | Muchos `new()` con params | Flexibilidad sin overloading |
