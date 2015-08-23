Welcome to the rusty-checkers wiki!

## Why write a checkers game?
This is so much more than *just* a checkers game. Working on this project helped us learn skills that we were able to apply at our jobs. Implementing checkers provided us with several interesting challenges:
* **Decompose board positions** (`"A3"` and `"B4"`) into row and column indices (`r: 2, c: 0`and `r: 3, c: 1`). The code in the `input` module converts the files to columns and ranks to rows. The `input` module supports arbitrarily large files and ranks, e.g. file `"AAA"` is column `702`. It knows nothing about the checkers board or whether a move is valid or out of bounds. The `input` module simply converts one or more board positions to row column indices. Because of this, the `input` module complies with the **single responsibility principle**.

* The game currently enforces the rule that players have to make jumps if available. This requires us to **efficiently determine the available moves** for the current player in addition to determining whether or not the move provided by the user is valid.

* Determining the available jump moves is not trivial because jumps can be composed of multiple moves, each move depending on the previous. We created a **`JumpMoves` tree structure** to represent this concept. The root of this tree structure contains the current position and a vector of other `JumpMoves` that represent the destinations from the current position. Further, these child `JumpMoves` have their own vectors of `JumpMoves` that represent multi-jumps (double, triple, and deeper).

* Building the `JumpMoves` tree for men is different from building it for kings because the kings can move forward and backward. `JumpMoves` for men can contain only monotonically increasing or decreasing ranks. However, the **kings can move in a circle**, starting and stopping on the same tile, when presented with a particularly opportune sequence of jumps. This is problematic in the recursive creation of the tree structure. We needed a way of **preventing loops** while building of the tree structure to prevent the kings from becoming *infinitely dizzy*. In order to do this, we keep a list of the current tiles, because we can reasonably assume that each tile can only be jumped once. Note that keeping a list of the visited tiles would not work.

## What did we learn from this project?
* [Rust](https://rust-lang.org) programming language
* Problem decomposition
* Loosely coupled objects
* Intermediate git

## What practices were used in this project?
* Pair programming
* Code reviews
* Style conventions
* Unit testing

## 20 Move Game
Can you come up with a shorter game? Let's see it!

<img align="right" src="http://imgur.com/zleHaok.gif" alt="checkers in 20 moves"/>

```
g3 f4
f6 e5
c3 d4
e5 c3
d2 b4
b6 a5
e1 d2
a5 c3 e1
c1 d2
e1 g3 e5
e3 d4
e5 c3 e1
a3 b4
d6 e5
g1 f2
e1 g3
h2 f4 d6
e7 c5 a3 c1
a1 b2
c1 a3
```