State is arbitrary data [modules](Modules) may save between game sessions. It comes in two varieties:
- Global state, applicable at all times
- Local state, specific to each save file

## Global state
In its [`init`](Startup#Initialization) method, each module receives a `FileStream` of their global state file.

The module may store the handle and use this file as it deems fit. The format of global state is not prescribed.

> [!IMPORTANT]
> The framework will not close the file handle at any point. If the module does, it must reopen it itself.

## Local state
Local state is loaded and saved alongside a save game. It allows per-save data to be stored without modifying the save itself.

To use local state, a module must implement the `load_local_state` and `save_local_state` callbacks. For example:
```cs
public override void save_local_state(FileStream local_state_file) {
    MyModState state = new();
    JsonSerializer.Serialize(local_state_file, state);
    local_state_file.SetLength(local_state_file.Position);
}

public override void load_local_state(FileStream local_state_file, FhLocalStateInfo local_state_info) {
    MyModState loaded_state = JsonSerializer.Deserialize<MyModState>(local_state_file);
    // ...
}
```
These callbacks **must**:
- Handle faults gracefully. Any exceptions that arise must be handled.
- Not store the `local_state_file` handle. The framework closes it after the callback completes.

> [!IMPORTANT]
> **Never** store your mod's data directly in the save file. **Always** use local state for per-save data storage.
>
> Failing to do so makes saves impossible to load safely in the absence of your mod. 