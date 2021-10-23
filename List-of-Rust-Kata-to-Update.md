List of Rust kata that needs to be updated. Note that the reason to update is not limited to the runner change. Any content issue that should be addressed can be listed here.

## Rust 2021 Edition

Rust 1.56 (`edition = "2021"`) will be added soon. This section lists the incompatible kata that was found during testing. Most of these can be updated to prepare for the update.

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