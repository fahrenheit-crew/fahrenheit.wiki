Functions in the game and other libraries are called and hooked using [`FhCallHandle<T>`](https://github.com/fahrenheit-crew/fahrenheit/blob/6a077ffdf3d9888bad66c74a2740effca4acb36e/src/core/handles.cs#L248). 

This page describes the mechanics of their use.

## Call handle types


## Call library
Call handles are obtained through Fahrenheit's call library, `FhCall`.

It is divided as such:
| Call type                   | Call library namespace    |
| --------------------------- | ------------------------- |
| Identical in both games     | `Fahrenheit.FhCall`       |
| Exclusive to FF X           | `Fahrenheit.FFX.FhCall`   |
| Exclusive to FF X-2 and LM  | `Fahrenheit.FFX2.FhCall`  |

> [!IMPORTANT]
> A function is 'identical in both games' **only if** all of its instructions and argument types are identical in both games.

> [!IMPORTANT]
> Not every function in the games has been reversed yet.
>
> Functions whose type is `d_UnknownFn` have not been reversed, and you will likely not be able to call them successfully.
>
> Raise an issue or contact us directly if you need a function to be reversed.

## Calling a function

## Hooking, and chaining from hooks
Use the `hook(FhModule, T)` method. Except in one specific case, you must do so in your module's initializer. See [Startup](Startup).

For example:
```cs
public override bool init(FhModContext mod_context, FileStream global_state_file) {
    something_else();

    return FhCall.fiosUnifyFilename.hook(this, h_fiosUnifyFilename);
}
``` 