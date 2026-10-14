In Fahrenheit, startup is a two-stage process from a module's perspective. First comes _construction_, then _initialization_.

It is important to understand which actions are valid to take at which time.

## Construction
Construction is the stage at which a module's constructor runs. These restrictions apply to it, and anything it calls.

During construction, you **must**:
- Initialize your module's local variables.
- If your module has settings, create an instance of its `FhSettingProvider<T>`. See [Settings](Settings).

During construction, you **cannot**:
- Use module handles, and hence interact with other modules.
- Call or hook game functions.
- Call any member or method of `FhApi`.

## Initialization
Initialization is the stage at which a module's `init` method runs. These restrictions apply to it, and anything it calls.

During initialization, you **must**:
- Subscribe to any events you wish to respond to.
- Hook game functions. See [Method handles](Method-handles).

During initialization, you **cannot**:
- Call game functions.

During and after initialization, you **can**:
- Use module handles, and hence interact with other modules.
- Call any member or method of `FhApi`.

> [!IMPORTANT]
> All modules have loaded by initialization time. If a module is not loaded by then, it never will be.
