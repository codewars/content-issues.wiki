From the next version of Rust, we'll stop concatenating preloaded code and use `preloaded.rs`. This will fix the line number mismatch, minimize the awkwardness, and it'll be easier for users to solve locally.

This will break existing solutions for kata using preloaded because the solution must include `mod preloaded;` now. But it's better to do this now considering how Rust is getting more and more popular on Codewars.

This page lists affected kata and what we can do about them. Fortunately, it looks like many of them can avoid breaking existing solutions.

For affected kata, also consider fixing any unidiomatic Rust because it's a breaking change anyway.

## Remove preloaded

1. ~~[Round up to the next multiple of 5](https://www.codewars.com/kata/55d1d6d5955ec6365400006d/rust) solution in preloaded~~
1. ~~[Find Multiples of a Number](https://www.codewars.com/kata/58ca658cc0d6401f2700045f/rust) solution in preloaded~~
1. ~~[Nth power rules them all!](https://www.codewars.com/kata/58aed2cafab8faca1d000e20/rust) solution in preloaded~~
1. ~~[Reverse or rotate?](https://www.codewars.com/kata/56b5afb4ed1f6d5fb0000991/rust) `str_2_chunks` is only used in the reference solution?~~
  
1. ~~[Strings Mix](https://www.codewars.com/kata/5629db57620258aa9d000014/rust) functions only used by the reference solution?~~
1. [Moves in squared strings (IV)](https://www.codewars.com/kata/56dbf59b0a10feb08c000227/rust) functions only used by the reference solution?
1. [Simple assembler interpreter](https://www.codewars.com/kata/58e24788e24ddee28e000053/rust) don't do this
    ```rust
    use std::collections::HashMap;
    ```
1. ~~[String destroyer (plus extra credit)](https://www.codewars.com/kata/5872637c2eefcb1216000081/rust) don't do this~~
    ```rust
    use std::collections::HashSet;
    ```
1. ~~[Sum of Two Integers ](https://www.codewars.com/kata/5a9c35e9ba1bb5c54a0001ac/rust)
    Shouldn't be necessary to do this in preloaded for Rust:~~
    ```rust
    const SOLUTION: &str = include_str!("/workspace/solution.txt");
    ```
1. ~~[Word to initial number](https://www.codewars.com/kata/5bb148b840196d1be50000b1/rust) random word helper only used in submission tests~~

These are old translations that was written before having `rand` available, and can be replaced by using `rand`:

1. [A disguised sequence (I)](https://www.codewars.com/kata/563f0c54a22b9345bf000053/rust)
1. [A Rule of Divisibility by 13](https://www.codewars.com/kata/564057bc348c7200bd0000ff/rust)
1. ~~[Ball Upwards](https://www.codewars.com/kata/566be96bb3174e155300001b/rust)~~
1. ~~[Banker's Plan](https://www.codewars.com/kata/56445c4755d0e45b8c00010a/rust)~~
1. ~~[Braking well](https://www.codewars.com/kata/565c0fa6e3a7d39dee000125/rust)~~
1. ~~[Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/rust)~~
1. [Disguised sequences (II)](https://www.codewars.com/kata/56fe17fcc25bf3e19a000292/rust)
1. [Easy Cyclist's Training](https://www.codewars.com/kata/5879f95892074d769f000272/rust)
1. [Fibo akin](https://www.codewars.com/kata/5772382d509c65de7e000982/rust)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c/rust)
1. [John and Ann sign up for Codewars](https://www.codewars.com/kata/57591ef494aba64d14000526/rust)
1. [Magnet particules in boxes](https://www.codewars.com/kata/56c04261c3fcf33f2d000534/rust)
1. [Simpson's Rule - Approximate Integration](https://www.codewars.com/kata/565abd876ed46506d600000d/rust)

## Test Helpers

These might be better to duplicate the code to avoid breaking existing solutions instead:

1. [Esolang Interpreters #3 - Custom Paintf\*\*k Interpreter](https://www.codewars.com/kata/5868a68ba44cfc763e00008d/rust) `pretty_print`
1. [Esolang Interpreters #4 - Boolfuck Interpreter](https://www.codewars.com/kata/5861487fdb20cff3ab000030/rust) `brainfuck_to_boolfuck`
1. [My smallest code interpreter (aka Brainf\*\*k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/rust) `ez_vec`
1. [Wave Sorting](https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1/rust)
1. [Tiny Three-Pass Compiler](https://www.codewars.com/kata/5265b0885fda8eac5900093b/rust)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/rust)
1. [Help your granny!](https://www.codewars.com/kata/5536a85b6ed4ee5a78000035/rust) `hash_map!`
1. [String  array duplicates](https://www.codewars.com/kata/59f08f89a5e129c543000069/rust) `vec_of_strings!`

These also have some type aliases, so it'll be abreaking change. (move type aliases in solution setup?)

1. [Point in Polygon](https://www.codewars.com/kata/530265044b7e23379d00076a/rust) Type alias and test helpers
1. [Molecule to atoms](https://www.codewars.com/kata/52f831fa9d332c6591000511/rust) Type aliases and test helpers

## Valid

These kata seems to have valid use case for `preloaded` module and will be affected by the change.

1. [Algebraic Lists](https://www.codewars.com/kata/529a92d9aba78c356b000353/rust)
1. [Cafeteria](https://www.codewars.com/kata/59f6a855bee845d3cd000046/rust)
1. [Find the Capitals](https://www.codewars.com/kata/53573877d5493b4d6e00050c/rust)
1. [Telephone Pictionary](https://www.codewars.com/kata/5ee2ae78c603d3001fc42f5e/rust) (beta)
1. [Rust Quiz: We Can Prove It!](https://www.codewars.com/kata/5dd6999d3f75880020af31a2/rust) (beta)

These are valid, but might not worth using `preloaded` and also use `PascalCase` for variants:

1. [Directions Reduction](https://www.codewars.com/kata/550f22f4d758534c1100025a/rust)
    ```rust
    #[derive(Clone, Copy, Debug, PartialEq, Eq)]
    enum Direction { NORTH, SOUTH, WEST, EAST }
    ```

These should use `once_cell`:

1. [Decode the Morse code ](https://www.codewars.com/kata/54b724efac3d5402db00065e/rust)
1. [Decode the Morse code, advanced](https://www.codewars.com/kata/54b72c16cd7f5154e9000457/rust)


## Uses `mod preloaded {}`

These kata just requires removing `mod preloaded {}` and adding `mod preloaded;` to solution setup. (I should've approved these after making the change...)

1. [Street Fighter 2 - Character Selection](https://www.codewars.com/kata/5853213063adbd1b9b0000be/rust)
1. [Street Fighter 2 - Character Selection - Part 2](https://www.codewars.com/kata/58583922c1d5b415b00000ff/rust)
1. [If you can read this...](https://www.codewars.com/kata/586538146b56991861000293/rust)
1. [Transforming Maze Solver](https://www.codewars.com/kata/5b86a6d7a4dcc13cd900000b/rust)