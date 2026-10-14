Functions in the game and other libraries are called and hooked using [`FhCallHandle<T>`](https://github.com/fahrenheit-crew/fahrenheit/blob/6a077ffdf3d9888bad66c74a2740effca4acb36e/src/core/handles.cs#L248). 

This page describes the mechanics of their use.

## The call library
Call handles are obtained through Fahrenheit's call library, `FhCall`.

It is divided as such:
| Call type                   | Call library namespace    |
| --------------------------- | ------------------------- |
| Identical in both games     | `Fahrenheit.FhCall`       |
| Exclusive to FF X           | `Fahrenheit.FFX.FhCall`   |
| Exclusive to FF X-2 and LM  | `Fahrenheit.FFX2.FhCall`  |

> [!IMPORTANT]
> A function is considered 'identical in both games' only if all of its instructions
> **and** all of its argument types are identical in both games.

> [!IMPORTANT]
> Not every function in the games has been reversed yet.
>
> Functions whose type is `d_UnknownFn` have not been reversed, and you will likely not be able to call them successfully.
>
> Raise an issue or contact us directly if you need a function to be reversed.

## Calling a function

## Hooking, and chaining from hooks