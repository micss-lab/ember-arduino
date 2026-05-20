# `ember-arduino``

A C++ wrapper around [ember-bindings](../ember-bindings/README.md) for use in Arduino ESP32
projects. The library exposes ember's multi-agent framework through idiomatic C++ - classes, RAII
resource management, and the familiar Arduino library conventions - so that researchers working in
C++ can use ember without writing directly against the FFI layer.

> **This library is highly unstable.** It depends on `ember-bindings`, which itself wraps an
> evolving Rust API. Breaking changes should be expected, and not all ember features are
> guaranteed to be exposed here. The structure of this project is also still being settled.

---

## Library: `Ember`

The core library lives under `libraries/Ember/` and is structured as a standard Arduino library.
The precompiled ember core is provided as `esp32/libEmberCore.a` and linked at build time.

### Provided abstractions

**Agents and container**

- `Container` - Hosts agents and drives the message dispatch loop.
- `Agent` - Base class for user-defined reactive (behaviour-based) agents.

**Behaviours**

| Class | Description |
|---|---|
| `CyclicBehaviour` | Executes repeatedly for the lifetime of the agent |
| `OneShotBehaviour` | Executes once, then removes itself |
| `TickerBehaviour` | Executes on a fixed time interval |
| `FsmBehaviour` | Finite state machine with user-defined states and transitions |
| `SequentialBehaviour` | Runs a sequence of child behaviours in order |

**Messaging**

- `Message` - Construct and send ACL messages between agents.
- `Filter` - Match incoming messages by performative, sender, or content.

**Communication channels**

- `EspNow` - ESP-NOW channel backed by the Arduino ESP-NOW library (not the Rust `ember-acc`
  driver); registered with the container via the `Acc` interface.

**Supporting types**

- `Context` - The agent's handle to the runtime (send messages, access the container)
- `Object`, `Unit` - Base types used across the library.
- `EmberCore.h` - Public api of the `ember-bindings` static library.

Additional helper libraries are included under `libraries/`:

- `HttpParse` - Minimal HTTP request parser, used in the `http_server` case study.
- `Utils` - General utilities shared across examples.

---

## Examples

Basic examples demonstrating individual features:

| Example | Description |
|---|---|
| `behaviour_ticker` | Agent with a time-driven ticker behaviour |
| `block_behaviour` | Behaviour that suspends pending a message |
| `sequential` | Sequential composition of behaviours |
| `message_agent` | Sending and receiving messages between agents |
| `message_parent` | Messaging from a child behaviour to its parent agent |
| `remove_agent` | Agent self-removal from the container |
| `stop_container` | Orderly container shutdown |
| `espnow_communication` | Two-device ESP-NOW message exchange (`agent_a` / `agent_b`) |

## Getting Started

Install the `Ember`, `HttpParse`, and `Utils` libraries into your Arduino libraries folder, or
point the Arduino IDE at the `libraries/` directory. Then include the top-level header:

```cpp
#include <Ember.h>
```

Refer to the examples for usage patterns. The case studies in particular show how to structure
a multi-agent application across multiple header files.

---

## Prerequisites

- Arduino IDE or CLI with ESP32 board support
- ESP32 target (Wokwi can be used for simulation)
- `ember-bindings` compiled for `xtensa-esp32-arduino-elf` (the `.a` is bundled for ESP32)

---

## License

To be determined. Please contact the authors before reuse or redistribution.
