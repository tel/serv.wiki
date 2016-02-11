[Servant](https://hackage.haskell.org/package/servant) is another Haskell library with a similar use case and design to Serv. In fact, Serv was heavily inspired by Servant's design.

This page describes the differences in design between the two libraries and helps you to decide which you would prefer to use.

# Overview

|                  | Servant    | Serv        |
| ---------------- | ---------- | ----------- |
| Maturity         | Production | Development |
| Server           | ✔️          | ✔️          |
| Type-safe routes | ✔️          | ❌          |
| Mock server      | ✔️          | ❌          |
| Haskell client   | ✔️          | ❌          |
| Markdown docs    | ✔️          | ❌          |
| Swagger docs     | ✔️          | ❌          |

|                | Servant    | Serv        |
| -------------- | ---------- | ----------- |
| **Design**     |            |             |
| API type       | extensible | kind fixed  |
| Implementation | type-class | singletons and type functions |
| Status codes   | implicit   | explicit    |
| Server type    | concrete   | generic     |
| Header typing  | stringly   | strongly    |

# Deeper dives

## Status and use cases

Servant is an older library and is in active use at large scale and in multiple settings. In this regard it's less likely to contain bugs and more likely to serve your use case. In particular, various authors have submitted adapters—essentially, means for using API types described in Servant—for a variety of use cases.

Serv intends to serve many of these use cases as well but is younger. It is also not known to be in active deployment in any large projects.

## API types

Servant's API type is of kind `*`. Most of the combinators which are used to construct API types consume types of kind `*` as well. In this way, Servant's API types are unikinded or dynamically kinded. On the side of pros this means that Servant's APIs can be freely extended with new modifiers, verbs, path segments, what-have-you. On the side of cons, consumers of Servant API types must be aware of all of these extensions or be designed to intentionally ignore them.

Generally, one can expect similar arguments to the use of dynamic types versus static types raised up to the level of the Haskell type system.

That said, Haskell's support for kinds other than `*` is fairly experimental and requires the use of (even more) language pragmas than normal. The picture here is improving somewhat in GHC 8.0, but one can generally expect hairier error messages and less established documentation on how to work with sophisticated kinds in your types.

## Implementation technology

Both Servant and Serv must leverage tools Haskell has available in order to perform some amount of dependently typed programming and type-level programming. In essence, we'd like to write whole classes of functions which are parameterized on types as though they were arguments.

Servant achieves this through older and fairly standardized techniques of using Haskell's typeclass solver machinery to generate the appropriate highly generic functions. Serv uses a more modern technique which relies on the fixedness arising from using concrete kinding called "[singletons](http://hackage.haskell.org/package/singletons)". Essentially, we construct representatives of types we're interested in as normal values (and ensure that they always match) and then pattern match on those values like normal.

The impact of this difference of implementation is large and accounts for many cosmetic differences between the two libraries.

## Status codes

Serv's API type design includes the necessity to explicitly state every status code each endpoint may return with. This is annoyingly explicit and prevents you from, e.g., returning server errors from your endpoint handlers without explicitly stating (and therefore documenting) that they might arise. This extra layer of explicitness trades a bit of annoyance for comprehensiveness in reporting. It also better matches the Swagger API documentation design which is advantageous.

## Server type

Servant's server generation function returns a concrete server type, essentially an `EitherT` returning an error or the appropriate response. From here one uses the [`Enter`](https://hackage.haskell.org/package/servant-server-0.4.4.6/docs/Servant-Server-Internal-Enter.html#t:Enter) system to apply different effect stacks in your implementation as needed.

Serv skips this in favor of a more `mtl`-like approach where most things are done generically over a set of constraints on the monad stack that is eventually used. The author feels this is a highly adroit way to do effect type management in Haskell.

## Header typing

Serv's header types are *complex* providing one header type for each standard header (plus one for extensions). Compare this to the much simpler "stringly typed" (or perhaps `Symbol`ically typed) headers in Servant. Generally the same dynamic typing versus static typing arguments will apply here again.