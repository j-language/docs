# J Language

**Universal programming language for everything beyond the metal.**

J is a statically-typed, VM-based language **designed from the ground up to be embedded in other programs**. Write once, run anywhere - from backend servers to game mods.

## Design Philosophy: Embedding First

J is fundamentally an **embeddable language**, similar to how JavaScript is embedded in browsers and other programs. The language itself provides only a minimal core with intrinsic operations (`@something()`), and the **host program provides the standard library**.

**The embedding model:**
- Multiple VM instances can share a single pool (in readonly mode for safe concurrent access)
- A single VM instance can manage multiple pools
- Pools can contain closures and be passed or copied between VM instances
- Per-pool garbage collection control for fine-grained memory management
- Host program injects standard library functions and capabilities

**For standalone use**, J comes with the **Aether runtime** that acts as the standard library provider - similar to how Node.js and Deno provide runtime environments for JavaScript. This makes J practical for general-purpose programming while maintaining its embedding-focused architecture.

## Philosophy

- **Embedding by design** - Minimal core, host-provided standard library
- **Developer productivity first** - Ergonomic syntax when paired with a runtime
- **Type safety without ceremony** - Strong type inference, minimal annotations
- **Flexible deployment** - Embedded scripting or standalone with Aether runtime
- **Performance when it matters** - JIT optimization with optional AOT compilation

## Key Features

- **Garbage collected** - Automatic memory management with per-pool GC control
- **Rich type system** - Generics, higher-kinded types, traits, pattern matching
- **Lightweight concurrency** - Goroutine-style green threads, actor model support
- **Multi-pool VM architecture** - Flexible memory isolation and sharing between instances
- **Minimal core, extensible runtime** - Only intrinsics in core, stdlib from host/runtime
- **Incremental compilation** - Fast iteration with compile caching

## When to Use J

**As an embedded scripting language:**
- Game scripting and modding systems
- Application plugins and extensions
- In-app automation and customization
- Sandboxed user code execution
- Multi-tenant script isolation (via separate pools)

**As a standalone language (with Aether runtime):**
- Web backends and APIs
- Command-line tools and utilities
- Desktop and mobile applications
- Data processing and automation

## The Complete Pair

J and K together form a **minimal but complete** programming environment.

**J handles most of your work:**
- Web backends and microservices
- CLI tools and automation
- Desktop and mobile applications
- Data processing and analytics
- Game scripting and modding
- Application plugins

**K handles the foundation:**
- The Aether runtime that provides J's standard library
- Host programs that embed J (game engines, applications, etc.)
- Operating system kernels
- Device drivers
- Performance-critical libraries

**Two languages. 99.999% coverage.**

J is designed for developer productivity - it's the language you'll use 99% of the time. K exists for that 1% where you need direct hardware access, implement host programs that embed J, or build the runtime itself.
