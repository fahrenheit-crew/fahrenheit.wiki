Functions in the game and other libraries are called and hooked using [`FhCallHandle<T>`](https://github.com/fahrenheit-crew/fahrenheit/blob/6a077ffdf3d9888bad66c74a2740effca4acb36e/src/core/handles.cs#L248). 

This page describes where to find them and how to use them.

## Call prerequisites

To call a function, two pieces of information are needed:
- The function's signature.
- The function's location.

### Call type
To obtain the handle for a call, its signature must be specified. 

The _signature_ is a conjunction of a function's calling convention, return types, and argument types.

In C#, the signature is provided by a [delegate](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/), which is the `T` in `FhCallHandle<T>`.

### Call location
To obtain a handle for a call, its location must be specified in a `FhCallLocation`.

Several types of functions can be targeted depending on the constructor you use:
| `FhCallLocation` constructor | Call type                 |
| ---------------------------- | ------------------------- |
| (`nint`, `nint`)             | A pair of functions identical in both games.                |
| (`string`, `nint`)           | A function at an offset in a given library.                 |
| (`string`, `string`)         | A named function exported from a given library.             |
| (`nint`)                     | A function at an absolute address, ex. an object's vftable. |

A call location targeting an identical function pair will pick the correct function based on the currently active game.

## Call library
To avoid the need for users painstakingly finding this information by hand, Fahrenheit provides a _call library_. 

It contains location information for _all_ functions in both FF X and X-2/LM, as well as signature information for functions that have been manually reversed.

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

## Hooking
Use the `hook(FhModule, T hook_method)` method. You **must** do so in your module's initializer. See [Startup](Startup).

For example:
```cs
public override bool init(FhModContext mod_context, FileStream global_state_file) {
    something_else();

    return FhCall.CDfileSize_PC.hook(this, h_fsize_pc);
}
``` 
Hooks, with rare exceptions, execute in load order.

Hook methods:
- **Must** be decorated with the correct [`[UnmanagedCallConv]`](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.unmanagedcallconvattribute?view=net-10.0#examples) attribute.
- **Must** have the same return and argument types as the call they are hooking.
- **Must** either directly return **or** forward execution to the next hook by chaining.

For example:
```cs
[UnmanagedFunctionPointer(CallingConvention.Cdecl)]
internal delegate nint d_CDfileSize_PC(int arg1);
internal static FhMethodHandle<d_CDfileSize_PC> CDfileSize_PC => // ...

// CallConvs equal to [UnmanagedFunctionPointer] of delegate
[UnmanagedCallConv(CallConvs = [ typeof(CallConvCdecl) ] )] 
private nint h_fsize_pc(int arg1) { } // <--- Equal return and argument types to delegate
```

## Chaining from hooks
In a hook, to execute the next call in the chain, use the `chain_from(T)` method, then invoke the call handle. 

For example:
```cs
[UnmanagedCallConv(CallConvs = [ typeof(CallConvCdecl) ] )]
private nint h_fsize_pc(int arg1) {
    // ...
    nint rv = FhCall.CDfileSize_PC.chain_from(h_fsize_pc).fnptr!(arg1); // <---
    // ...
}
```

> [!IMPORTANT]
> There is a limited exception to the rule that hooking must be done in a module's initializer.
>
> **If and only if** there are no hooks on a function when the initialization phase of startup has finished, it may be hooked at any later point.
> **However**, such late hooks execute in insertion order, **not** in load order.