# Quase-lang

## Pratical objectives

* Good tooling
* Good libraries
* Be fast
* Easy to learn
* Modular
* Compile targets:
	* WebAssembly
	* JavaScript

## Concept

- The compiler tries to prove safety and optimize as much as possible.
- The compiler shows how much and which code is using runtimes checks.
- You choose how much safety you want to impose.

```
 Static                  Dynamic
  code                    code
   |-----------------------|
No runtime              Runtimes
 checks                  checks
```

Code starts on the right, and the compiler tries to optimize it to the left.

## Types of correctness we might want to impose

- Runtime safety - Is it crash-free?
- Functional correctness - Gives the right results?
- Resource conformance - Does it operate effectively?
- Security conformance - Does it violate user privacy?
- Integrity conformance

## Language changes

The language should also be able to envolve and introduce breaking changes if necessary but with easy migration paths.

## Domains to consider

- Web development
- DevOps
- Systems programming
- Network programming
- Databases
- Security
- Data science
- Finance/Commerce
- Desktop/GUI applications
- Mobile
- Embedded devices/Internet of Things
- AI
- Academic/Scientific/Numeric
- Gaming

# Ideias for investigation

Just some random ideas that pop up in my head or concepts that I find.

- Hoare Logic/Separation Logic
  - Support inference
- Statically define or infer side-effects.
- Statically define or infer possible circular references.
- Statically define or infer the refinements that functions produce.
  - Inspiration:
    - https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards
- Behavioural types.
- Dependent types. Allow for manipulation of types like normal values.
- Deal with aliasing.
- Ownership
  - Inspiration:
    - https://github.com/Microsoft/TypeScript/issues/16148
    - Rust-lang
- Remove need for a garbage collector?
  - Should be optional.
- Types of functions
  - Pure: same arguments, same results, no side-effects
  - With idempotent side-effects
  - With any kind of side-effects
- Visibility
  - Advanced visibility options for functions or object methods (checked at compile time)
    - Example: `requires meta.caller === abc`
    - Example: `requires meta.caller.locPath.matches("./folder")`
- Concurrency
  - Study different paradigms: message passing, shared state, lock-free, functional.
  - Concurrent Revisions?
    - https://www.microsoft.com/en-us/research/project/concurrent-revisions/
- Help with objects that have references to other objects of the same type, and destroy those links.
- Help with data serialization
- Help with data storage
  - Change history, versions, know what changed, hashing
- Help with the problems of mutability?
  - Just go for immutability?
  - Observe changes?
  - History of what changed?
- Help with data and computations
  - Computations should be pure or declare all their dependencies.
  - Cancellation should be possible. After cancellation, no side-effects should be possible.
  - Cache results.
  - Support cache invalidation (active and/or passive).
  - Static computations and static dependencies could be detected by the compiler.
- Data dependencies, data consistency (also in concurrent environments), protocols with state, data history (save, undo, save in log), calculate data difference
- Advanced detection of data dependencies.
  - See what affects what
  - If the same kind of data is used in one place and what kind of optimizations can be made in that scenario
  - Example: to be able to use something like JSX to create a DOM element, and have the compiler just find out what EXACTLY will change if a certain variable changes value.
- Optimized databases or data structures for certain queries.
  - If a query is used a lot, cache the result and when something that the query depends on changes, invalidate that cache
  - Have a tool that automatically creates auxiliary data structures and keeps consistency between everything
    - Example: if we have a user database, and we need to ask what user has a certain phone number, it might be useful to keep a map from phone number to user.
- Optimize initial load.
  - Initial memory snapshot.
- Removal of dead code
  - Optional: show which code gets removed
- Allow compiler plugins
  - Linting
  - New type checking features
    - Type providers
- Optimizations
  - Caching of function results
  - Caching of function side-effects
    - Ignore side-effects that are not read later.
  - Move functions
    - A function that does not depend on state inside its scope, can be moved to an outer scope.
  - Optimize a function for certain parameters