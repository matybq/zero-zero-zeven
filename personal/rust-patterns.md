# Patrones de Rust en ZeroClaw

Referencia de patrones encontrados en el codebase, con equivalencias a Java/Ruby/Python.
Se expande sesion a sesion.

---

## 1. `#[async_trait]` — async en traits

```rust
#[async_trait]
pub trait Provider: Send + Sync {
    async fn chat(&self, ...) -> Result<ChatResponse>;
}
```

**Problema:** Rust estable no soporta `async fn` en traits directamente con trait objects (`dyn Trait`). Se estabilizo parcialmente en 1.75 pero con limitaciones.

**Solucion:** `async_trait` es un macro que convierte el `async fn` en un metodo que retorna `Pin<Box<dyn Future>>`. Estandar de facto en el ecosistema.

**Equivalencia:** En Java seria como si toda interfaz que devuelve `CompletableFuture<T>` necesitara un wrapper. En Ruby/Python no existe este problema porque async es dinamico.

**Donde aparece:** Todos los traits principales excepto `Observer` y `RuntimeAdapter` (que son sincronos).

---

## 2. `Send + Sync` bounds — seguridad entre threads

```rust
pub trait Channel: Send + Sync { ... }
```

**Problema:** Tokio mueve tasks entre threads del pool.

**Que significan:**
- `Send` = "puedo mover este valor a otro thread"
- `Sync` = "puedo compartir una referencia (&T) entre threads"

**Por que importa:** Si tu struct tiene un `Rc` (no thread-safe), no compila. Esto es algo que en Java/Python descubririas como race condition en produccion. Rust lo detecta en compilacion.

**Equivalencia:** No hay equivalente directo. Es como si el compilador de Java te obligara a usar `ConcurrentHashMap` en vez de `HashMap` cuando detecta acceso multi-thread.

---

## 3. `Box<dyn Trait>` vs `Arc<dyn Trait>` — dispatch dinamico

```rust
// Ownership exclusivo
let provider: Box<dyn Provider> = create_provider("openai");

// Shared ownership para async tasks
let provider: Arc<dyn Provider> = Arc::from(create_provider("openai"));
```

**`dyn Trait`** = vtable dispatch, equivalente a una interface reference en Java.

**`Box`** = un solo dueno (como unique_ptr en C++). Cuando el Box se destruye, el valor se libera.

**`Arc`** = reference counting atomico. Multiples duenos, thread-safe. Cuando el ultimo Arc se destruye, el valor se libera.

**Regla en ZeroClaw:**
- `Box<dyn Trait>` en factories y tests (ownership simple)
- `Arc<dyn Trait>` cuando se comparte entre tasks de Tokio (la mayoria del runtime)

**Equivalencia Java:** `Box` ~ variable local con `Interface` type. `Arc` ~ `AtomicReference<Interface>` compartida. La diferencia es que Rust te obliga a elegir — no hay GC.

---

## 4. Builder pattern

```rust
let agent = AgentBuilder::new()
    .provider(provider)
    .tools(tools)
    .memory(memory)
    .observer(observer)
    .build()?;
```

**Por que:** Rust no tiene constructores con parametros nombrados ni valores default implicitos. El Builder resuelve esto.

**Equivalencia:** Identico al patron en Java (Lombok `@Builder`), pero en Rust es mas comun porque no hay overloading de constructores ni parametros opcionales nativos.

**Donde aparece:** `AgentBuilder` en `src/agent/agent.rs`.

---

## 5. Factory functions — DI manual

```rust
pub fn create_provider(name: &str, api_key: &str) -> Box<dyn Provider> {
    match name {
        "openai" => Box::new(OpenAiProvider::new(api_key)),
        "anthropic" => Box::new(AnthropicProvider::new(api_key)),
        _ => panic!("unknown provider"),
    }
}
```

**Por que:** No hay framework DI. El `match` sobre strings es el despacho. Es explicito, sin magia, y el compilador verifica que todas las ramas retornan el mismo tipo.

**Equivalencia:** Un `switch` en Java que reemplaza a Spring `@Autowired`. Decision deliberada del ecosistema Rust: preferir codigo explicito sobre frameworks magicos.

**Donde aparece:** `src/providers/mod.rs`, `src/memory/mod.rs`, `src/runtime/mod.rs`, `src/observability/mod.rs`.

---

## 6. `anyhow::Result<T>` — error handling pragmatico

```rust
pub async fn chat(&self, ...) -> Result<ChatResponse> { ... }
```

**Que es:** `anyhow::Result<T>` = `Result<T, anyhow::Error>`. Permite propagar cualquier error con `?` sin definir tipos propios.

**Por que:** Para una aplicacion (no una libreria), es la eleccion pragmatica. Las librerias usan `thiserror` para errores tipados.

**Equivalencia:** Como `throws Exception` en Java pero sin checked exceptions. O como dejar que las excepciones bubujeen en Python/Ruby.

**El operador `?`:** Equivalente a un `try/catch` implicito que propaga el error al caller. Si la funcion retorna `Result`, pones `?` despues de cualquier llamada que pueda fallar.

---

## 7. Feature gates — compilacion condicional

```toml
[features]
channel-nostr = ["dep:nostr-sdk"]
hardware = ["nusb", "tokio-serial"]
```

```rust
#[cfg(feature = "channel-nostr")]
mod nostr;
```

**Que hace:** El codigo dentro de `#[cfg(...)]` directamente no se compila si el feature no esta activo.

**Por que:** Zero-cost. Si no necesitas hardware, no compilas GPIO. Reduce tiempo de compilacion y tamano del binario.

**Equivalencia:** No hay equivalente exacto. Es como si Maven pudiera eliminar clases del bytecode segun un flag. Lo mas cercano en Java son los profiles de Maven pero operan a nivel de dependencias, no de codigo fuente.

---

## 8. `OnceLock` + `RwLock` — estado global lazy

```rust
static CACHE: OnceLock<RwLock<HashMap<String, Client>>> = OnceLock::new();
```

**Problema:** Rust no permite mutable statics sin sincronizacion (seria un data race).

**Solucion:**
- `OnceLock` = inicializacion lazy thread-safe (se inicializa una sola vez, la primera vez que se accede)
- `RwLock` = multiples lectores concurrentes, un solo escritor exclusivo

**Equivalencia:**
- `OnceLock` ~ `lazy val` en Scala, o `Lazy<T>` en Kotlin
- `RwLock` ~ `ReadWriteLock` en Java
- Juntos ~ `ConcurrentHashMap` con lazy init en Java

---

## 9. `tokio::sync::mpsc` — canales de mensajes

```rust
let (tx, rx) = tokio::sync::mpsc::channel::<ChannelMessage>(100);
// tx.send(msg).await — envia (bloquea si buffer lleno)
// rx.recv().await    — recibe (bloquea si buffer vacio)
```

**Que es:** Canal multi-producer, single-consumer con buffer limitado (100 mensajes).

**Por que:** Back-pressure natural. Si el consumer no procesa, los producers se bloquean. No hay riesgo de memoria infinita.

**Equivalencia:** `BlockingQueue<T>` en Java. Pero async — no bloquea el thread del OS, solo la task de Tokio.

**En ZeroClaw:** Cada channel envia `ChannelMessage` por el `tx`. El dispatch loop lee del `rx` y procesa.

---

## Patrones por explorar

- [ ] Lifetime annotations (cuando aparezcan en el codigo)
- [ ] Error handling con `thiserror` (si lo usan en algun modulo)
- [ ] Closures y `Fn`/`FnMut`/`FnOnce` traits
- [ ] `impl Trait` vs `dyn Trait` (monomorphization vs vtable)
- [ ] Macros declarativos y procedurales
- [ ] Pin y Unpin (en contexto de futures)
