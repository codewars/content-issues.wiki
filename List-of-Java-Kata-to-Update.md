The following kata failed to update to Java 17 automatically.

> If the kata uses `/home/codewarrior/solution.txt`, replace with `/workspace/solution.txt`, and fix any incompatibility.

1. ~~[Coffee machine](https://www.codewars.com/kata/5980de1a17d1fee3db000059/java)~~ _fixed_
1. ~~[Find nth Digit In a Infinite Addition Result](https://www.codewars.com/kata/59f6e1af3640ce12510000ad/java)~~ _fixed_
1. ~~[FIXME: Static electrickery](https://www.codewars.com/kata/596c55fc7bd5476bf60000d5/java)~~ _fixed_
1. [Generator Functions](https://www.codewars.com/kata/59e7c7e5fc3c49d93f0000d3/java)
1. [Java Hacking: Hijack a JVM](https://www.codewars.com/kata/5c6d5da8b3c7662bfbe33231/java)
1. ~~[My friend time](https://www.codewars.com/kata/605f7759c8a98c0023833718/java)~~ _fixed, Fiji stopped observing DST_
1. ~~[Numberless Number Representation](https://www.codewars.com/kata/59df8cdc49aaab7061000297/java)~~ _fixed_
1. ~~[One-Semicolon Array Reversal](https://www.codewars.com/kata/59f0f9e127402fb0c4000110/java)~~ _fixed_
1. ~~[One-Semicolon Cartesian Product](https://www.codewars.com/kata/59f7679d3640cef20e0000a0/java)~~ _fixed_
1. ~~[One-Semicolon Fibonacci Stream](https://www.codewars.com/kata/59e625bf3d09a7471d00020e/java)~~ _fixed_
1. ~~[One-Semicolon Matrix Multiplication](https://www.codewars.com/kata/59e779513d09a7b1090000b1/java)~~ _fixed_
1. ~~[One-Semicolon Vector Dot Product](https://www.codewars.com/kata/59e63e53a95427051400007b/java)~~ _fixed_
1. [Psychic](https://www.codewars.com/kata/54bd79a7956834e767001357/java)
1. ~~[Regular Expression for Binary Numbers Divisible by n](https://www.codewars.com/kata/5993c1d917bc97d05d000068/java)~~ _fixed_
1. [Square sums](https://www.codewars.com/kata/5a667236145c462103000091/java)
1. [The Prediction](https://www.codewars.com/kata/52672d961283975bd70002b0/java)
1. [Thread Bomb](https://www.codewars.com/kata/5d4ae6bfe4e39d00240bc0ac/java)
1. ~~[Triangle area](https://www.codewars.com/kata/59bd84b8a0640e7c49002398/java)~~ _fixed_
1. [Using Java libraries #1: Food to JSON and back](https://www.codewars.com/kata/5f44257d01e9c60010a3b58a/java)

### Unfixable

#### CVEs
1. [Are Module Boundaries also Security Boundaries?](https://www.codewars.com/kata/5d27fede89bffab4a48dedab/java) intended solution [exploits a CVE](https://www.zerodayinitiative.com/advisories/ZDI-13-002/) which is fixed in JDK 17
1. [Exploit indirection to escalate permissions.](https://www.codewars.com/kata/5d29643e0abb7b00018ca140/java) intended solution [exploits a CVE (Issue 57 and 58)](https://security-explorations.com/materials/SE-2012-01-ORACLE-11.pdf) which is fixed in JDK 17

#### [JEP 403](https://openjdk.org/jeps/403) blocks reflective access to JDK internals since JDK 16/17
1. [Bagels](https://www.codewars.com/kata/54bd6b4c956834c9870001a1/java)
1. [Class Loader Bomb](https://www.codewars.com/kata/5d48eed05d7d3c001e8bc2e3/java)
1. ~~[Where's the field?](https://www.codewars.com/kata/55dfb7be3a3603f32100005a/java)~~ _retired_

The following **was using** `/home/codewarrior/solution.txt` which no longer exists in Java 17 environment, but **passed** the tests. Double check these because the test case might be invalid. Try changing the solution path back to `/home/codewariror/solution.txt` and see if the test fails.

1. ~~[calculate a ^ b % m](https://www.codewars.com/kata/595a49e1291e4f61b70000ad/java)~~ _retired_
1. [Calculator for expressions with fractions](https://www.codewars.com/kata/5a2b093f8f27f23a100000ae/java)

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