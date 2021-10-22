List of Rust kata that needs to be updated. Note that the reason to update is not limited to the runner change. Any content issue that should be addressed can be listed here.

## Rust 2021 Edition

Rust 1.56 (`edition = "2021"`) will be added soon. This section lists the incompatible kata that was found during testing. Most of these can be updated to prepare for the update.

### format argument must be a string literal

[Panic macro consistency](https://doc.rust-lang.org/edition-guide/rust-2021/panic-macro-consistency.html)

Basically, `assert!(x, format!("{} {} {}", a, b, c));` should be `assert!(x, "{} {} {}", a, b, c);`.

1. [Bloxorz Solver](https://www.codewars.com/kata/5a2a597a8882f392020005e5)
1. [Braking well](https://www.codewars.com/kata/565c0fa6e3a7d39dee000125)
1. [Circle area inside square](https://www.codewars.com/kata/5899aa695401a83a5c0000c4)
1. [Euler's method for a first-order ODE](https://www.codewars.com/kata/56347fcfd086de8f11000014)
1. [Floating-point Approximation (I)](https://www.codewars.com/kata/58184387d14fc32f2b0012b2)
1. [Floating-point Approximation (III)](https://www.codewars.com/kata/5b0c0ec907756ffcff00006e)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c)
1. [Magnet particules in boxes](https://www.codewars.com/kata/56c04261c3fcf33f2d000534)
1. [Molecule to atoms](https://www.codewars.com/kata/52f831fa9d332c6591000511)
1. [Positions Average](https://www.codewars.com/kata/59f4a0acbee84576800000af)
1. [Probabilities for Sums in Rolling  Cubic Dice](https://www.codewars.com/kata/56f78a42f749ba513b00037f)
1. [Rainfall](https://www.codewars.com/kata/56a32dd6e4f4748cc3000006)
1. [Robinson Crusoe](https://www.codewars.com/kata/5d95b7644a336600271f52ba)
1. [Simpson's Rule - Approximate Integration](https://www.codewars.com/kata/565abd876ed46506d600000d)
1. [Symbolic differentiation of prefix expressions](https://www.codewars.com/kata/584daf7215ac503d5a0001ae)
1. [Telephone Pictionary](https://www.codewars.com/kata/5ee2ae78c603d3001fc42f5e)
1. [Transforming Maze Solver](https://www.codewars.com/kata/5b86a6d7a4dcc13cd900000b)
1. [Which x for that sum?](https://www.codewars.com/kata/5b1cd19fcd206af728000056)


### trait objects must include the `dyn` keyword

[`bare_trait_objects`](https://doc.rust-lang.org/edition-guide/rust-2021/warnings-promoted-to-error.html#bare_trait_objects)

```text
pub type Func<A, B> = Box<Fn(A) -> B>;
                          ^^^^^^^^^^
pub type Func<A, B> = Box<dyn Fn(A) -> B>;
                          +++
help: add `dyn` keyword before this trait
```

1. [Algebraic Isomorphism](https://www.codewars.com/kata/5917f22dd2563a36a200009c)

### mismatched types

Wait for 1.56. See [`IntoIterator` for arrays](https://doc.rust-lang.org/edition-guide/rust-2021/IntoIterator-for-arrays.html)

```
  --> src/lib.rs:14:11
  |
4 |       for &(string, reverse) in test_cases.into_iter() {
  |           ^^^^^^^^^^^^^^^^^^    ---------------------- this expression has type `(&str, &str)`
  |           |
  |           expected tuple, found reference
  |
  = note:  expected tuple `(&str, &str)`
          found reference `&_`
```

1. [Reversed Words](https://www.codewars.com/kata/51c8991dee245d7ddf00000e)


### timed out

1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f)


## Missing Random Tests

1. [Help your granny!](https://www.codewars.com/kata/5536a85b6ed4ee5a78000035/rust)
1. [Moves in squared strings (IV)](https://www.codewars.com/kata/56dbf59b0a10feb08c000227/rust)
1. [My smallest code interpreter (aka Brainf\*\*k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/rust)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/rust)
1. [Even or Odd](https://www.codewars.com/kata/53da3dbb4a5168369a0000fe/rust)
1. [Remove String Spaces](https://www.codewars.com/kata/57eae20f5500ad98e50002c5/rust)
1. [Square(n) Sum](https://www.codewars.com/kata/515e271a311df0350d00000f/rust)
1. [Counting sheep...](https://www.codewars.com/kata/54edbc7200b811e956000556/rust)
1. [Count of positives / sum of negatives](https://www.codewars.com/kata/576bb71bbbcf0951d5000044/rust)
1. [Count the Monkeys!](https://www.codewars.com/kata/56f69d9f9400f508fb000ba7/rust)
1. [Jenny's secret message](https://www.codewars.com/kata/55225023e1be1ec8bc000390/rust)
1. [Reversed Words](https://www.codewars.com/kata/51c8991dee245d7ddf00000e/rust)
1. [Beginner - Reduce but Grow](https://www.codewars.com/kata/57f780909f7e8e3183000078/rust)
1. [DNA to RNA Conversion](https://www.codewars.com/kata/5556282156230d0e5e000089/rust)
1. [MakeUpperCase](https://www.codewars.com/kata/57a0556c7cb1f31ab3000ad7/rust)
1. [Are You Playing Banjo?](https://www.codewars.com/kata/53af2b8861023f1d88000832/rust)
1. [Holiday VIII - Duty Free](https://www.codewars.com/kata/57e92e91b63b6cbac20001e5/rust)
1. [Thinkful - Logic Drills: Traffic light](https://www.codewars.com/kata/58649884a1659ed6cb000072/rust)
1. [Descending Order](https://www.codewars.com/kata/5467e4d82edf8bbf40000155/rust)
1. [Complementary DNA](https://www.codewars.com/kata/554e4a2f232cdd87d9000038/rust)
1. [Find the divisors!](https://www.codewars.com/kata/544aed4c4a30184e960010f4/rust)
1. [Don't give me five!](https://www.codewars.com/kata/5813d19765d81c592200001a/rust)
1. [Form The Minimum](https://www.codewars.com/kata/5ac6932b2f317b96980000ca/rust)
1. [Two Oldest Ages](https://www.codewars.com/kata/511f11d355fe575d2c000001/rust)
1. [Thinkful - String Drills: Repeater](https://www.codewars.com/kata/585a1a227cb58d8d740001c3/rust)
1. [Multiples of 3 or 5](https://www.codewars.com/kata/514b92a657cdc65150000006/rust)
1. [Duplicate Encoder](https://www.codewars.com/kata/54b42f9314d9229fd6000d9c/rust)
1. [Bit Counting](https://www.codewars.com/kata/526571aae218b8ee490006f4/rust)
1. [Create Phone Number](https://www.codewars.com/kata/525f50e3b73515a6db000b83/rust)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/rust)
1. [Highest Scoring Word](https://www.codewars.com/kata/57eb8fcdf670e99d9b000272/rust)
1. [Good vs Evil](https://www.codewars.com/kata/52761ee4cffbc69732000738/rust)
1. [Shortest Word](https://www.codewars.com/kata/57cebe1dc6fdc20c57000ac9/rust)
1. [Directions Reduction](https://www.codewars.com/kata/550f22f4d758534c1100025a/rust)