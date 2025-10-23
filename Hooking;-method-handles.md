### Note

_This is written as a explain-like-I'm-five guide. Many simplifications, even incorrect ones, are made to present the point more easily._

## The basic flow of game execution

At the most fundamental level, game execution (or the execution of any other program, for that matter) begins at its _entry point_. From there, execution advances through various _functions_- logical groups of instructions for the processor to execute. Execution can advance along several _threads_ at once, which represent the concept of _concurrency_- doing multiple things simultaneously. Multiple threads advance along their own flows of execution independently.

These functions, taken as a whole, are responsible for the game's behavior, including _limitations_ such as inventory size, maximum party size, and many, many more. A term for these is _hard-coded_ limitations, or _hard-coded_ behavior; behavior that cannot be altered by simply modifying data files. While you can modify the name of the 'Cheer' command through a data file, its actual _effect_ on the damage formula is hard-coded in the game executable.

## Hooking; the ability to modify hard-coded behavior

One of the most powerful and flexible features of Fahrenheit is that it allows hard-coded limitations to be overcome. It does so by allowing you to _hook_ game functions. To _hook_ is to impose your own function _over_ a game function- when execution would normally advance through the game function, _your_ function is called instead, and execution breaks into your code. The thread of execution which broke into your code can be considered paused at this instant.

You must now decide how to proceed. Execution must return to the caller (whichever function invoked the function you replaced), _but_ you decide how to get there.

You can:
- Modify the parameters the function was called with or do some action _before_ passing execution to the game function you overrode.
  - This is commonly termed a _prefix hook_.
- Pass execution to the game function you overrode, but intercept and/or modify its result or do some action _before_ returning execution to the game.
  - This is commonly termed a _postfix hook_.
- Entirely replace the game function you overrode, by performing whatever _you_ wish instead then returning execution to the game.
  - This is simply referred to as a hook, or a _replacement_.

The important thing to note is that taking control of execution in this way implies _responsibility_ for what occurs next. If you cause an error or throw an exception without handling it, it will propagate and crash the game process. If you return a value the caller does not expect, that will also more likely than not crash the game. 

## Method handles

Fahrenheit exposes hooking through the concept of _method handles_. A method handle is an object that _represents_ a function with a given signature at a given location, and allows a function with an identical signature to be installed as a hook over it. The _signature_ of a function is a set of:
- the function's return value type
- the type, number and order of the function's parameters
- the calling convention of the function


