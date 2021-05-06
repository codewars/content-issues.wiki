> NOTE: Simply remove the kata from the list after updating.

Crystal 1.0 was added, but the following are not compatible. Please help updating them.

- [List of Kata](#list-of-kata)
  - [Grouped by Translator](#grouped-by-translator)

---

Common fixes:

- Replace `/` with `//` (floored division)
- Refactor the fixed tests if it is assigning the same variable inside `describe` but outside `it`, e.g:

```crystal
def square(n) n*n end

describe "Test" do
  n = 1
  it "{n}" do
    square(n).should eq 1
  end
  n = 5
  it "{n}" do
    square(n).should eq 25
  end
end
```

Would fail because `it` blocks are run asynchronously(?), hence when all `it` blocks are run they all receive the last `n`. Either put `n` inside `it` block or refactor the test into a list iteration:

```crystal
def square(n) n*n end

describe "Test" do
  test_cases = [[1,1], [5,25]]
  test_cases.each do |(n, ex)|
    it "#{n}" do
      square(n).should eq ex
    end
  end
end
```

---

Many of the translations by one user have nested `it`, and apparently have been displaying a corrupted output for many years (these does have very low completions considering the age). Nested `it` is a compile error in newer Crystal. These are also poorly structured, lacks proper indents, and the reference solution is "one-liner". So, please consider improving them as well. If the reference solution is difficult to understand, and prevents upgrade, replace with a better one.

---

## List of Kata

1. [Alex & snooker: points earned.](https://www.codewars.com/kata/58b96d99404be9187c000003/crystal)
1. [Arrays and hex color codes](https://www.codewars.com/kata/597a660f59873cc353000061/crystal)
1. [Balanced Number (Special Numbers Series #1 ) ](https://www.codewars.com/kata/5a4e3782880385ba68000018/crystal)
1. [Basics 08: Find next higher number with same Bits (1's)](https://www.codewars.com/kata/56bdd0aec5dc03d7780010a5/crystal)
1. [Binary operations #1](https://www.codewars.com/kata/560e80734267381a270000a2/crystal)
1. [Bonuses](https://www.codewars.com/kata/5d68d05e7a60ba002b0053f6/crystal)
1. [Boolean logic from scratch](https://www.codewars.com/kata/584d2c19766c2b2f6a00004f/crystal)
1. [Casino chips](https://www.codewars.com/kata/5e0b72d2d772160011133654/crystal)
1. [Christmas baubles on the tree](https://www.codewars.com/kata/5856c5f7f37aeceaa100008e/crystal)
1. [Color Choice](https://www.codewars.com/kata/55be10de92aad5ef28000023/crystal)
1. [Computer problem series #1: Fill the Hard Disk Drive](https://www.codewars.com/kata/5d49c93d089c6e000ff8428c/crystal)
1. [Consecutive k-Primes](https://www.codewars.com/kata/573182c405d14db0da00064e/crystal)
1. [Convert number to reversed array of digits](https://www.codewars.com/kata/5583090cbe83f4fd8c000051/crystal)
1. [Correct the time-string](https://www.codewars.com/kata/57873ab5e55533a2890000c7/crystal)
1. [Creating a string for an array of objects from a set of words](https://www.codewars.com/kata/5877786688976801ad000100/crystal)
1. [Custom Christmas Tree](https://www.codewars.com/kata/5a405ba4e1ce0e1d7800012e/crystal)
1. [D&D Character generator #1: attribute modifiers and spells](https://www.codewars.com/kata/596a690510ffee5c0b00006a/crystal)
1. [D&D Character generator #2: psion power points](https://www.codewars.com/kata/596b1d44224071b9f5000010/crystal)
1. [Dan's great power generator](https://www.codewars.com/kata/582c42e0f000e54a7d000086/crystal)
1. [Diamonds and Toads](https://www.codewars.com/kata/57fa537f8b0760c7da000407/crystal)
1. [Diophantine Equation](https://www.codewars.com/kata/554f76dca89983cc400000bb/crystal)
1. [Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/crystal)
1. [Easy Diagonal](https://www.codewars.com/kata/559b8e46fa060b2c6a0000bf/crystal)
1. [Elections: Weighted Average](https://www.codewars.com/kata/5827d31b86f3b0d9390001d4/crystal)
1. [Eliminate the intruders! Bit manipulation](https://www.codewars.com/kata/5a0d38c9697598b67a000041/crystal)
1. [Estimating Amounts of Subsets](https://www.codewars.com/kata/584703d76f6cf6ffc6000275/crystal)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/crystal)
1. [Fibonacci, Tribonacci and friends](https://www.codewars.com/kata/556e0fccc392c527f20000c5/crystal)
1. [Forth](https://www.codewars.com/kata/5e29d57ac6b9af00333abd19/crystal)
1. [Frank's Sticky Calculator ](https://www.codewars.com/kata/5900750cb7c6172207000054/crystal)
1. [Generic numeric template formatter](https://www.codewars.com/kata/59901fb5917839fe41000029/crystal)
1. [Get the Middle Character](https://www.codewars.com/kata/56747fd5cb988479af000028/crystal)
1. [Getting along with Integer Partitions](https://www.codewars.com/kata/55cf3b567fc0e02b0b00000b/crystal)
1. [Hello World - Without Strings](https://www.codewars.com/kata/584c7b1e2cb5e1a727000047/crystal)
1. [Help your fellow warrior!](https://www.codewars.com/kata/5660aa6fa60f03856c000045/crystal)
1. [How many e-mails we sent today?](https://www.codewars.com/kata/58a369fa5b3daf464200006c/crystal)
1. [How many numbers III?](https://www.codewars.com/kata/5877e7d568909e5ff90017e6/crystal)
1. [Integers: Recreation One](https://www.codewars.com/kata/55aa075506463dac6600010d/crystal)
1. [Is  my friend cheating?](https://www.codewars.com/kata/5547cc7dcad755e480000004/crystal)
1. [k-Primes](https://www.codewars.com/kata/5726f813c8dcebf5ed000a6b/crystal)
1. [Longest palindrome](https://www.codewars.com/kata/5a0178f66f793bc5b0001728/crystal)
1. [Master your primes: sieve with memoization](https://www.codewars.com/kata/58603c898989d15e9e000475/crystal)
1. [Median fun fun](https://www.codewars.com/kata/582609930626631a9600003e/crystal)
1. [Mutate My Strings](https://www.codewars.com/kata/59bc0059bf10a498a6000025/crystal)
1. [New £5 notes collectors!](https://www.codewars.com/kata/58029cc9af749f80e3001e34/crystal)
1. [Ninety Nine Thousand Nine Hundred Ninety Nine](https://www.codewars.com/kata/5463c8db865001c1710003b2/crystal)
1. [No ifs no buts](https://www.codewars.com/kata/592915cc1fad49252f000006/crystal)
1. [Number Format](https://www.codewars.com/kata/565c4e1303a0a006d7000127/crystal)
1. [Order of weight](https://www.codewars.com/kata/59ff4709ba2a14501500003a/crystal)
1. [Pair of gloves](https://www.codewars.com/kata/58235a167a8cb37e1a0000db/crystal)
1. [Parametric to Rectangular Equation](https://www.codewars.com/kata/5b13530f828fab68820000c4/crystal)
1. [Parsing JSON leaves](https://www.codewars.com/kata/59b065ba8173abcf92000135/crystal)
1. [Password generator](https://www.codewars.com/kata/58ade2233c9736b01d0000b3/crystal)
1. [Password System](https://www.codewars.com/kata/57a23e3753ba332b8e0008da/crystal)
1. [PRNG: Linear Congruential Generator](https://www.codewars.com/kata/594979a364becbc1ab00003a/crystal)
1. [Progressive Spiral Number Branch](https://www.codewars.com/kata/5a26ca51e1ce0e987b0000ee/crystal)
1. [Quadruple M](https://www.codewars.com/kata/57e56c416cb50810f300002d/crystal)
1. [Queue time counter [hard core version]](https://www.codewars.com/kata/5b56fdf94c82f1f1c3000cd3/crystal)
1. [Reducing by rules to get the result](https://www.codewars.com/kata/585ba6dff59b3cef3f000132/crystal)
1. [Reducing by steps](https://www.codewars.com/kata/56efab15740d301ab40002ee/crystal)
1. [Resistor Color Codes](https://www.codewars.com/kata/57cf3dad05c186ba22000348/crystal)
1. [Resistor Color Codes, Part 2](https://www.codewars.com/kata/5855777bb45c01bada0002ac/crystal)
1. [Return 1, 2, 3 randomly](https://www.codewars.com/kata/593e84f16e836ca9a9000054/crystal)
1. [SCHEDULE YOUR DA(RRA)Y](https://www.codewars.com/kata/581de9a5b7bad5d369000150/crystal)
1. [Scramblies](https://www.codewars.com/kata/55c04b4cc56a697bb0000048/crystal)
1. [SHA-256 Cracker](https://www.codewars.com/kata/587f0abdd8730aafd4000035/crystal)
1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/crystal)
1. [Statistics for an Athletic Association](https://www.codewars.com/kata/55b3425df71c1201a800009c/crystal)
1. [String subpattern recognition III](https://www.codewars.com/kata/5a4a2973d8e14586c700000a/crystal)


### Grouped by Translator

[GiacomoSorbi](https://www.codewars.com/users/548b6d3d513505233f000f1c)
1. [Arrays and hex color codes](https://www.codewars.com/kata/597a660f59873cc353000061/crystal)
1. [Balanced Number (Special Numbers Series #1 ) ](https://www.codewars.com/kata/5a4e3782880385ba68000018/crystal)
1. [Binary operations #1](https://www.codewars.com/kata/560e80734267381a270000a2/crystal)
1. [Boolean logic from scratch](https://www.codewars.com/kata/584d2c19766c2b2f6a00004f/crystal)
1. [Christmas baubles on the tree](https://www.codewars.com/kata/5856c5f7f37aeceaa100008e/crystal)
1. [Correct the time-string](https://www.codewars.com/kata/57873ab5e55533a2890000c7/crystal)
1. [Creating a string for an array of objects from a set of words](https://www.codewars.com/kata/5877786688976801ad000100/crystal)
1. [Custom Christmas Tree](https://www.codewars.com/kata/5a405ba4e1ce0e1d7800012e/crystal)
1. [D&D Character generator #1: attribute modifiers and spells](https://www.codewars.com/kata/596a690510ffee5c0b00006a/crystal)
1. [D&D Character generator #2: psion power points](https://www.codewars.com/kata/596b1d44224071b9f5000010/crystal)
1. [Dan's great power generator](https://www.codewars.com/kata/582c42e0f000e54a7d000086/crystal)
1. [Estimating Amounts of Subsets](https://www.codewars.com/kata/584703d76f6cf6ffc6000275/crystal)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/crystal)
1. [Frank's Sticky Calculator ](https://www.codewars.com/kata/5900750cb7c6172207000054/crystal)
1. [Generic numeric template formatter](https://www.codewars.com/kata/59901fb5917839fe41000029/crystal)
1. [Help your fellow warrior!](https://www.codewars.com/kata/5660aa6fa60f03856c000045/crystal)
1. [How many e-mails we sent today?](https://www.codewars.com/kata/58a369fa5b3daf464200006c/crystal)
1. [Longest palindrome](https://www.codewars.com/kata/5a0178f66f793bc5b0001728/crystal)
1. [Master your primes: sieve with memoization](https://www.codewars.com/kata/58603c898989d15e9e000475/crystal)
1. [Median fun fun](https://www.codewars.com/kata/582609930626631a9600003e/crystal)
1. [Mutate My Strings](https://www.codewars.com/kata/59bc0059bf10a498a6000025/crystal)
1. [New £5 notes collectors!](https://www.codewars.com/kata/58029cc9af749f80e3001e34/crystal)
1. [Ninety Nine Thousand Nine Hundred Ninety Nine](https://www.codewars.com/kata/5463c8db865001c1710003b2/crystal)
1. [Number Format](https://www.codewars.com/kata/565c4e1303a0a006d7000127/crystal)
1. [Order of weight](https://www.codewars.com/kata/59ff4709ba2a14501500003a/crystal)
1. [Pair of gloves](https://www.codewars.com/kata/58235a167a8cb37e1a0000db/crystal)
1. [Password generator](https://www.codewars.com/kata/58ade2233c9736b01d0000b3/crystal)
1. [Password System](https://www.codewars.com/kata/57a23e3753ba332b8e0008da/crystal)
1. [PRNG: Linear Congruential Generator](https://www.codewars.com/kata/594979a364becbc1ab00003a/crystal)
1. [Progressive Spiral Number Branch](https://www.codewars.com/kata/5a26ca51e1ce0e987b0000ee/crystal)
1. [Queue time counter [hard core version]](https://www.codewars.com/kata/5b56fdf94c82f1f1c3000cd3/crystal)
1. [Reducing by rules to get the result](https://www.codewars.com/kata/585ba6dff59b3cef3f000132/crystal)
1. [Return 1, 2, 3 randomly](https://www.codewars.com/kata/593e84f16e836ca9a9000054/crystal)
1. [SCHEDULE YOUR DA(RRA)Y](https://www.codewars.com/kata/581de9a5b7bad5d369000150/crystal)
1. [Scramblies](https://www.codewars.com/kata/55c04b4cc56a697bb0000048/crystal)
1. [String subpattern recognition III](https://www.codewars.com/kata/5a4a2973d8e14586c700000a/crystal)


[g964](https://www.codewars.com/users/545207bac8e60b30fc000942)
1. [Color Choice](https://www.codewars.com/kata/55be10de92aad5ef28000023/crystal)
1. [Consecutive k-Primes](https://www.codewars.com/kata/573182c405d14db0da00064e/crystal)
1. [Diophantine Equation](https://www.codewars.com/kata/554f76dca89983cc400000bb/crystal)
1. [Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/crystal)
1. [Easy Diagonal](https://www.codewars.com/kata/559b8e46fa060b2c6a0000bf/crystal)
1. [Getting along with Integer Partitions](https://www.codewars.com/kata/55cf3b567fc0e02b0b00000b/crystal)
1. [Integers: Recreation One](https://www.codewars.com/kata/55aa075506463dac6600010d/crystal)
1. [Is  my friend cheating?](https://www.codewars.com/kata/5547cc7dcad755e480000004/crystal)
1. [k-Primes](https://www.codewars.com/kata/5726f813c8dcebf5ed000a6b/crystal)
1. [Reducing by steps](https://www.codewars.com/kata/56efab15740d301ab40002ee/crystal)
1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/crystal)
1. [Statistics for an Athletic Association](https://www.codewars.com/kata/55b3425df71c1201a800009c/crystal)


[user8436785](https://www.codewars.com/users/5cfd59bfaa824b0014e5246a)
1. [Basics 08: Find next higher number with same Bits (1's)](https://www.codewars.com/kata/56bdd0aec5dc03d7780010a5/crystal)
1. [Bonuses](https://www.codewars.com/kata/5d68d05e7a60ba002b0053f6/crystal)
1. [Casino chips](https://www.codewars.com/kata/5e0b72d2d772160011133654/crystal)
1. [Convert number to reversed array of digits](https://www.codewars.com/kata/5583090cbe83f4fd8c000051/crystal)
1. [Eliminate the intruders! Bit manipulation](https://www.codewars.com/kata/5a0d38c9697598b67a000041/crystal)
1. [Hello World - Without Strings](https://www.codewars.com/kata/584c7b1e2cb5e1a727000047/crystal)


[nekokat](https://www.codewars.com/users/57fdd57c54685badcc000298)
1. [Alex & snooker: points earned.](https://www.codewars.com/kata/58b96d99404be9187c000003/crystal)
1. [Resistor Color Codes](https://www.codewars.com/kata/57cf3dad05c186ba22000348/crystal)
1. [Resistor Color Codes, Part 2](https://www.codewars.com/kata/5855777bb45c01bada0002ac/crystal)


[nbeck](https://www.codewars.com/users/56fc0666fca8b93cf6001463)
1. [Diamonds and Toads](https://www.codewars.com/kata/57fa537f8b0760c7da000407/crystal)
1. [Fibonacci, Tribonacci and friends](https://www.codewars.com/kata/556e0fccc392c527f20000c5/crystal)
1. [Quadruple M](https://www.codewars.com/kata/57e56c416cb50810f300002d/crystal)


[narayanswa30663](https://www.codewars.com/users/5768d907977245e20a001bc5)
1. [Elections: Weighted Average](https://www.codewars.com/kata/5827d31b86f3b0d9390001d4/crystal)
1. [Parametric to Rectangular Equation](https://www.codewars.com/kata/5b13530f828fab68820000c4/crystal)


[0u0](https://www.codewars.com/users/58d5146dba7462bd2e00028a)
1. [No ifs no buts](https://www.codewars.com/kata/592915cc1fad49252f000006/crystal)
1. [SHA-256 Cracker](https://www.codewars.com/kata/587f0abdd8730aafd4000035/crystal)


[albertogcmr](https://www.codewars.com/users/5bc4a53707951327c1000080)
1. [Computer problem series #1: Fill the Hard Disk Drive](https://www.codewars.com/kata/5d49c93d089c6e000ff8428c/crystal)


[canhascodez](https://www.codewars.com/users/595a65b7ef5cfd0cad0000d9)
1. [Forth](https://www.codewars.com/kata/5e29d57ac6b9af00333abd19/crystal)


[hlaaftana](https://www.codewars.com/users/598d4e0bdb7de66606000021)
1. [Get the Middle Character](https://www.codewars.com/kata/56747fd5cb988479af000028/crystal)


[Firefly2002](https://www.codewars.com/users/57e6c929eae959b9650002a8)
1. [How many numbers III?](https://www.codewars.com/kata/5877e7d568909e5ff90017e6/crystal)


[opensas](https://www.codewars.com/users/53b20142b98727bad900107b)
1. [Parsing JSON leaves](https://www.codewars.com/kata/59b065ba8173abcf92000135/crystal)