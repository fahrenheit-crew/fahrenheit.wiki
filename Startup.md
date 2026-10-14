In Fahrenheit, startup is a two-stage process from a module's perspective. First comes _construction_, then _initialization_.

It is important to understand which actions are valid to take at which time.

### Construction
Construction, true to its name, is the stage at which module constructors run.

During construction, you **must**:
- Initialize your module's local variables.
- If your module has settings, create an instance of its `FhSettingProvider<T>`. See [Settings](Settings).

During construction, you **cannot**:
- Link with other modules.
- Call or hook game functions.
- Utilize any member or method of `FhApi`.

### Initialization
Initialization, true to its name, is the stage at which modules' `init` methods run. It has several special properties.

During initialization, you **must**:
- Subscribe to any events you wish to respond to.

During initialization, you **can**:
- Link with other modules.

> [!IMPORTANT]
> All modules have loaded by initialization time. If a module is not loaded by then, it never will be, and vice versa.

During initialization, you **cannot**:
- Call or hook game functions.
