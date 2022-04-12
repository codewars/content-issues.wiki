The following kata failed to update to Java 17 automatically.

> If the kata uses `/home/codewarrior/solution.txt`, replace with `/workspace/solution.txt`, and fix any incompatibility.

1. [Are Module Boundaries also Security Boundaries?](https://www.codewars.com/kata/5d27fede89bffab4a48dedab/java)
1. [Bagels](https://www.codewars.com/kata/54bd6b4c956834c9870001a1/java)
1. [Broken Keyboard ](https://www.codewars.com/kata/5f887de2680827003373427c/java)
1. [Class Loader Bomb](https://www.codewars.com/kata/5d48eed05d7d3c001e8bc2e3/java)
1. [Coffee machine ](https://www.codewars.com/kata/5980de1a17d1fee3db000059/java)
1. [Exploit indirection to escalate permissions.](https://www.codewars.com/kata/5d29643e0abb7b00018ca140/java)
1. [Find nth Digit In a Infinite Addition Result](https://www.codewars.com/kata/59f6e1af3640ce12510000ad/java)
1. [FIXME: Static electrickery](https://www.codewars.com/kata/596c55fc7bd5476bf60000d5/java)
1. [FIXME: String == String](https://www.codewars.com/kata/5e9c3dc86ddf2f0024423b41/java)
1. [Four/Seven](https://www.codewars.com/kata/5ff50f64c0afc50008861bf0/java)
1. [Generator Functions](https://www.codewars.com/kata/59e7c7e5fc3c49d93f0000d3/java)
1. [Guess the function](https://www.codewars.com/kata/5692354f95f6b7c813000014/java)
1. [Java Hacking: Hijack a JVM](https://www.codewars.com/kata/5c6d5da8b3c7662bfbe33231/java)
1. [My friend time](https://www.codewars.com/kata/605f7759c8a98c0023833718/java)
1. [Numberless Number Representation](https://www.codewars.com/kata/59df8cdc49aaab7061000297/java)
1. [One-Semicolon Array Reversal](https://www.codewars.com/kata/59f0f9e127402fb0c4000110/java)
1. [One-Semicolon Cartesian Product](https://www.codewars.com/kata/59f7679d3640cef20e0000a0/java)
1. [One-Semicolon Fibonacci Stream](https://www.codewars.com/kata/59e625bf3d09a7471d00020e/java)
1. [One-Semicolon Matrix Multiplication](https://www.codewars.com/kata/59e779513d09a7b1090000b1/java)
1. [One-Semicolon Stream Zipping](https://www.codewars.com/kata/59ea2372772999e9fa001b25/java)
1. [One-Semicolon Vector Dot Product](https://www.codewars.com/kata/59e63e53a95427051400007b/java)
1. [Peano numbers](https://www.codewars.com/kata/5779b0f0ec883247b2000117/java)
1. [Psychic](https://www.codewars.com/kata/54bd79a7956834e767001357/java)
1. [Regular Expression for Binary Numbers Divisible by n](https://www.codewars.com/kata/5993c1d917bc97d05d000068/java)
1. [Square sums](https://www.codewars.com/kata/5a667236145c462103000091/java)
1. [String ends with?](https://www.codewars.com/kata/51f2d1cafc9c0f745c00037d/java)
1. [The Prediction](https://www.codewars.com/kata/52672d961283975bd70002b0/java)
1. [Thread Bomb](https://www.codewars.com/kata/5d4ae6bfe4e39d00240bc0ac/java)
1. [Throw without throwing](https://www.codewars.com/kata/5943db60800cebe12000003d/java)
1. [Triangle area](https://www.codewars.com/kata/59bd84b8a0640e7c49002398/java)
1. [Using Java libraries #1: Food to JSON and back](https://www.codewars.com/kata/5f44257d01e9c60010a3b58a/java)
1. [Where's the field?](https://www.codewars.com/kata/55dfb7be3a3603f32100005a/java)

The following **was using** `/home/codewarrior/solution.txt` which no longer exists in Java 17 environment, but **passed** the tests. Double check these because the test case might be invalid. Try changing the solution path back to `/home/codewariror/solution.txt` and see if the test fails.

1. [Array to ArrayList](https://www.codewars.com/kata/5dcc7067be0cc40001ec5336/java)
1. [Be Concise I - The Ternary Operator](https://www.codewars.com/kata/56f3f6a82010832b02000f38/java)
1. [calculate a ^ b % m](https://www.codewars.com/kata/595a49e1291e4f61b70000ad/java)
1. [Calculator for expressions with fractions](https://www.codewars.com/kata/5a2b093f8f27f23a100000ae/java)
1. [Concurrent task execution](https://www.codewars.com/kata/5b34ca5791c746079c000067/java)
1. [Java Code Golf: Large Factorials](https://www.codewars.com/kata/5a5817c4b3bfa8a8c900005e/java)
1. [Sum of Two Integers ](https://www.codewars.com/kata/5a9c35e9ba1bb5c54a0001ac/java)

### A note on reflection

Since Java 9 [new security features are added to prevent cross-module reflection access](https://stackoverflow.com/a/50259167). Typical katas that revolves around reflection usage will cause an unsuppressible warning to be issued:

```
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by $PERPETRATOR (file:/home/codewarrior/java/classes/) to $VICTIM
WARNING: Please consider reporting this to the maintainers of $PERPETRATOR
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
```

---

Lombok is no longer supported and these are planned to be retired when we deprecate Java 8.

1. [Lombok Builder.](https://www.codewars.com/kata/5a04863f06d5b6387c0000a5/java)
1. [Lombok Encapsulation](https://www.codewars.com/kata/5a03295680171ffd7b0000c7/java)