Ruby 3.0 was added. This page lists the kata requiring manual updates.

From Ruby 3.0, we'll be using RSpec under the hood instead of a custom test framework. Tests should be compatible as long as the structure matches `describe -> it -> assertion`. Assertion methods from the old test framework is still available to help with migration, but it should not be used for new tests.

`Test.describe` and `Test.it` are no longer supported. The following kata failed to update automatically (test failed after removing `Test.`, so the change was not persisted):

- [Magic The Gathering #1: Creatures](https://www.codewars.com/kata/567af2c8b46252f78400004d/ruby): sample tests is invalid
- [Fix the English syntax](https://www.codewars.com/kata/587625527aad39ed590000f4/ruby): sample test is invalid
- [Master your primes: sieve with memoization](https://www.codewars.com/kata/58603c898989d15e9e000475/ruby)
- [Challenge Fun #20: Edge Detection](https://www.codewars.com/kata/58bfa40c43fadb4edb0000b5/ruby)
- [Dominant primes](https://www.codewars.com/kata/59ce11ea9f0cbc8a390000ed/ruby)

---


> Note that only few kata have Ruby 3.0 enabled at the moment because automatic upgrade was reverted due to [some edge cases](https://github.com/codewars/runner/issues/7#issuecomment-812300488). It will be tried again after excluding kata with structurally incompatible tests. This page will be updated based on the result.