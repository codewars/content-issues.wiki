From Rust 1.50, we stopped concatenating preloaded code and started to use `preloaded.rs`. This fixes the line number mismatch, minimizes the awkwardness, and makes it easier for users to solve locally.

This breaks existing solutions for kata using preloaded because the solution must include `mod preloaded;` now. But it's better to do this now considering how Rust is getting more and more popular on Codewars.

This page lists affected kata and what we can do about them. Fortunately, it looks like many of them can avoid breaking existing solutions.

For affected kata, also consider fixing any unidiomatic Rust because it's a breaking change anyway.

## Valid

These kata seems to have a valid use case for `preloaded` module and will be affected by the change.

1. [Algebraic Lists](https://www.codewars.com/kata/529a92d9aba78c356b000353/rust)
1. [Cafeteria](https://www.codewars.com/kata/59f6a855bee845d3cd000046/rust)
1. [Telephone Pictionary](https://www.codewars.com/kata/5ee2ae78c603d3001fc42f5e/rust) (beta)
1. [Rust Quiz: We Can Prove It!](https://www.codewars.com/kata/5dd6999d3f75880020af31a2/rust) (beta)

---

1. [Find the Capitals](https://www.codewars.com/kata/53573877d5493b4d6e00050c/rust)

This one is awkward. `Capital` struct _should_ have either `country` or `state` set. There's nothing preventing them to be unset or both set.

<details>
<summary>Current preloaded</summary>

```rust
struct Capital<'a> {
    capital: &'a str,
    country: Option<&'a str>,
    state: Option<&'a str>,
}

impl<'a> Capital<'a> {
    fn new_country(capital: &'a str, country: &'a str) -> Capital<'a> {
        Capital {
            capital: capital,
            country: Some(country),
            state: None,
        }
    }
    
    fn new_state(capital: &'a str, state: &'a str) -> Capital<'a> {
        Capital {
            capital: capital,
            country: None,
            state: Some(state),
        }
    }
}
```

</details>


Constructors are only used in tests, and using `Into<String>` is less awkward.

<details>
<summary>Preloaded for 1.50</summary>

```rust
pub struct Capital {
    pub capital: String,
    pub country: Option<String>,
    pub state: Option<String>,
}
impl Capital {
    fn new_country<S: Into<String>>(capital: S, country: S) -> Capital {
        Capital {
            capital: capital.into(),
            country: Some(country.into()),
            state: None,
        }
    }

    fn new_state<S: Into<String>>(capital: S, state: S) -> Capital {
        Capital {
            capital: capital.into(),
            country: None,
            state: Some(state.into()),
        }
    }
}
```

</details>

`enum` is more Rusty:
```rust
pub enum Capital {
  State { state: String, capital: String },
  Country { country: String, capital: String },
}
```

---

These are valid, but might not worth using `preloaded` and also use `PascalCase` for variants:

1. [Directions Reduction](https://www.codewars.com/kata/550f22f4d758534c1100025a/rust)
    ```rust
    #[derive(Clone, Copy, Debug, PartialEq, Eq)]
    enum Direction { NORTH, SOUTH, WEST, EAST }
    ```

These should use `once_cell`:

1. [Decode the Morse code ](https://www.codewars.com/kata/54b724efac3d5402db00065e/rust)
1. [Decode the Morse code, advanced](https://www.codewars.com/kata/54b72c16cd7f5154e9000457/rust)


## Unidiomatic Rust?

1. [Transforming Maze Solver](https://www.codewars.com/kata/5b86a6d7a4dcc13cd900000b/rust) Return empty `Vec` when no solution.
1. [My smallest code interpreter (aka Brainf\*\*k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/rust) Takes `Vec<u8>`

## Missing Random Tests

1. [Help your granny!](https://www.codewars.com/kata/5536a85b6ed4ee5a78000035/rust)
1. [Molecule to atoms](https://www.codewars.com/kata/52f831fa9d332c6591000511/rust)
1. [Moves in squared strings (IV)](https://www.codewars.com/kata/56dbf59b0a10feb08c000227/rust)
1. [My smallest code interpreter (aka Brainf\*\*k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/rust)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/rust)

## Use `rand`

These have custom prng, should use `rand`.

1. [Point in Polygon](https://www.codewars.com/kata/530265044b7e23379d00076a/rust)

## Use `float_eq`

[`float_eq`](https://docs.rs/float_eq/0.5.0/float_eq/) was added to Rust 1.50. The following kata have tests matching `/assert_fuzzy/`, so it should probably be replaced.

1. [Braking well](https://www.codewars.com/kata/565c0fa6e3a7d39dee000125/rust)
1. [Euler's method for a first-order ODE](https://www.codewars.com/kata/56347fcfd086de8f11000014/rust)
1. [Floating-point Approximation (I)](https://www.codewars.com/kata/58184387d14fc32f2b0012b2/rust)
1. [Floating-point Approximation (III)](https://www.codewars.com/kata/5b0c0ec907756ffcff00006e/rust)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c/rust)
1. [Magnet particules in boxes](https://www.codewars.com/kata/56c04261c3fcf33f2d000534/rust)
1. [Parabolic Arc Length](https://www.codewars.com/kata/562e274ceca15ca6e70000d3/rust)
1. [Positions Average](https://www.codewars.com/kata/59f4a0acbee84576800000af/rust)
1. [Probabilities for Sums in Rolling  Cubic Dice](https://www.codewars.com/kata/56f78a42f749ba513b00037f/rust)
1. [Rainfall](https://www.codewars.com/kata/56a32dd6e4f4748cc3000006/rust)
1. [Robinson Crusoe](https://www.codewars.com/kata/5d95b7644a336600271f52ba/rust)
1. [Simpson's Rule - Approximate Integration](https://www.codewars.com/kata/565abd876ed46506d600000d/rust)
1. [Which x for that sum?](https://www.codewars.com/kata/5b1cd19fcd206af728000056/rust)