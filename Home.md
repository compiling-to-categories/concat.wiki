Welcome to the _concat_ wiki!

[*Compiling to categories*]: http://conal.net/papers/compiling-to-categories "paper submitted to ICFP (2017)"

## Goal

Our goal is to be able to capture the design of things, other than computer programs, in [Haskell](https://wiki.haskell.org/Haskell).

## Strategy

Our strategy involves altering the behavior of the [GHC Haskell compiler](https://wiki.haskell.org/GHC), such that it broadens its notion of _compilation target_ to include any appropriately constrained category, not just _Functions_.
See [*Compiling to categories*], and follow the links there.

## Roadmap

The milestones marking our progress toward our goal include:

1. Solving the constrained categories problem, so as to make the GHC type checker happy.
1. Defining appropriately constrained _Cartesian Closed Category_ (CCC) instances for all desired compilation targets.
1. Develop a plug-in that allows GHC to target any one of our defined CCC instances, by making use of the equivalency between lambda abstractions and CCCs.

## Possibilities

Once GHC has been liberated from its restricted view of compilation target, myriad uses of Haskell as a design capture medium emerge, such as:

### Circuit Design and Timing Analysis

### SMT Solvers

### Machine Learning
