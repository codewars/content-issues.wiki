PHP 8.0 with PHPUnit 9.5.2 was added.
The kata on this page needs to be updated manually.
Any help is appreciated!

### Summary of Changes

- Files are no longer concatenated, but it should work very similarly as before because solution and preloaded files are autoloaded
  - Accessing Global variables in the user's file (`_solution.php`):
    
    Since moving away from file concatenation, the preloaded section, the solution and the tests are split in 3 files, respectively:
    `/workspace/default/_preloaded.php`, `/workspace/default/_solution.php` and `/workspace/default/tests/{PHPUnit Test Class Name}.php`.

    While most kata ask the user to write a function or a class, some ask the user to define a global variable (for example [Binary Multiple of 3](https://www.codewars.com/kata/54de279df565808f8b00126a/php) which asks for a regexp). Because the files are no longer concatenated, a `global` declaration is no longer sufficient to pull the user's global variables into the test suite's scope. One solution is to add `require '_solution.php';` at the top level of the test suite as well (`require_once` will not work). However, this will cause the user's file to be evaluated twice (once by the auto-loading and once by `require`): for example if the user's file contains the line `echo "foo";` at the top-level, `foo` will be printed twice to the console. Despite this caveat, `require` still allows to upgrade those kata that only ask for one or several variables. But this will *not* work when the kata requires *both* global variables *and* functions / classes from the user, as the second evaluation caused by the `require` statement will trigger a duplicate declaration error, e.g.:

    ```
    Fatal error: Cannot redeclare foo() (previously declared in /workspace/default/_solution.php:3) in /workspace/default/_solution.php on line 1
    ```
    Some kata seem impossible to upgrade due to this new runner behavior, see the list below. If you know a way to solve this problem, please get in touch !

- The name of the test class now required to end with `Test`
- Solution and Preloaded file _should_ have `<?php`
  - Runner prepends this if missing for backwards compatibility, but any new code should include it
- Test file should have `<?php use PHPUnit\Framework\TestCase;`
  - Runner prepends this if `<?php` is missing for backwards compatibility, but any new code should include it
- PHPUnit is updated to 9.5.2 so there are some breaking changes
  - Testing for exceptions:
    
    PHPUnit 6 removed support for testing for exceptions with PHPDoc annotations:
   ```php
    /**
      * @expectedException InvalidArgumentException
      * @expectedExceptionMessage The argument was invalid!
    */
    public function testForException()
    {
        functionThatShouldThrow();
    }
    ```
    new code should use `expectException()`:
    ```php
    public function testForException()
    {
        $this->expectException(InvalidArgumentException::class);
        $this->expectExceptionMessage("The argument was invalid!");
        functionThatShouldThrow();
    }
    ```

### List of Kata

1. ['Magic' recursion call depth number](https://www.codewars.com/kata/5c1b23aa34fb628f2e000043/php)
1. [Brainfuck Translator](https://www.codewars.com/kata/58924f2ca8c628f21a0001a1/php)
1. [Buddy Pairs](https://www.codewars.com/kata/59ccf051dcc4050f7800008f/php)
1. [Burrows-Wheeler-Transformation](https://www.codewars.com/kata/54ce4c6804fcc440a1000ecb/php)
1. [Buying a car](https://www.codewars.com/kata/554a44516729e4d80b000012/php)
1. [Car Park Escape](https://www.codewars.com/kata/591eab1d192fe0435e000014/php)
1. [Catalog](https://www.codewars.com/kata/59d9d8cb27ee005972000045/php)
1. [Challenge Fun #14: Target Game](https://www.codewars.com/kata/58acf858154165363c00004e/php)
1. [Check and Mate?](https://www.codewars.com/kata/52fcc820f7214727bc0004b7/php)
1. [Ciphers #1 - The  01 Cipher](https://www.codewars.com/kata/593f50f343030bd35e0000c6/php)
1. [Color Choice](https://www.codewars.com/kata/55be10de92aad5ef28000023/php)
1. [Connect 4](https://www.codewars.com/kata/586c0909c1923fdb89002031/php)
1. [Creating a custom PHP stream wrapper](https://www.codewars.com/kata/5e45099685b5c10030a18252/php)
1. [Divide numbers as strings](https://www.codewars.com/kata/598dba93700c2c0f470000dc/php)
1. [Domain name validator](https://www.codewars.com/kata/5893933e1a88084be10001a3/php)
1. [Don't rely on luck.](https://www.codewars.com/kata/5268af3872b786f006000228/php) - Potentially impossible to upgrade since the solution and tests are no longer concatenated: calling `srand()` in the solution has no effect on the tests
1. [Esolang Interpreters #1 - Introduction to Esolangs and My First Interpreter (MiniStringFuck)](https://www.codewars.com/kata/586dd26a69b6fd46dd0000c0/php)
1. [Esolang: InfiniTick](https://www.codewars.com/kata/58817056e7a31c2ceb000052/php)
1. [Evaluate mathematical expression](https://www.codewars.com/kata/52a78825cdfc2cfc87000005/php)
1. [Experimenting with a sequence of complex numbers](https://www.codewars.com/kata/5b06c990908b7eea73000069/php)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/php)
1. [Family Gift Exchange / Names Out of a Hat](https://www.codewars.com/kata/58004c892dc24cdcd3000166/php)
1. [Fibo akin](https://www.codewars.com/kata/5772382d509c65de7e000982/php)
1. [Financing Plan on Planet XY140Z-n](https://www.codewars.com/kata/559ce00b70041bc7b600013d/php)
1. [Fluent Calculator](https://www.codewars.com/kata/57cc3302d954d951530000a5/php)
1. [Functions of Integers on Cartesian Plane](https://www.codewars.com/kata/559e3224324a2b6e66000046/php)
1. [Generate keywords](https://www.codewars.com/kata/58b4a09df08e31ed6f0000f6/php)
1. [Get angle between hour and minute hands](https://www.codewars.com/kata/582f70bcfd25e93719000371/php)
1. [Going to the cinema](https://www.codewars.com/kata/562f91ff6a8b77dfe900006e/php)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c/php)
1. [Good words](https://www.codewars.com/kata/59bb88b84603877db400003b/php)
1. [Hofstadter Q](https://www.codewars.com/kata/5897cdc26551af891c000124/php)
1. [How many dots are covered](https://www.codewars.com/kata/590c6a479f4b9f28e6000084/php)
1. [How Much?](https://www.codewars.com/kata/55b4d87a3766d9873a0000d4/php)
1. [Human readable duration format](https://www.codewars.com/kata/52742f58faf5485cae000b9a/php)
1. [Hungry Hippos](https://www.codewars.com/kata/590300eb378a9282ba000095/php)
1. [Implement the (Unnormalized) Cardinal Sine](https://www.codewars.com/kata/5963a29980509479cd000075/php)
1. [Is  my friend cheating?](https://www.codewars.com/kata/5547cc7dcad755e480000004/php)
1. [Is there an arrow missing ?  (Relations - Part1: Reflexivity)](https://www.codewars.com/kata/583f4a7e522561aa5f000200/php)
1. [John and Ann sign up for Codewars](https://www.codewars.com/kata/57591ef494aba64d14000526/php)
1. [Largest Palindromic Product](https://www.codewars.com/kata/5aca2aceb4f6352a4100004f/php)
1. [League Player Rank](https://www.codewars.com/kata/5b59513abdd074895c00004d/php)
1. [Linked Lists - Get Nth Node](https://www.codewars.com/kata/55befc42bfe4d13ab1000007/php)
1. [Linked Lists - Insert Nth Node](https://www.codewars.com/kata/55cacc3039607536c6000081/php)
1. [List of all Rationals](https://www.codewars.com/kata/5e4e8f5a72d9550032953717/php)
1. [Make sets](https://www.codewars.com/kata/5ccbd8ed3957a2002458e797/php)
1. [Mirrored Exponential Chunks](https://www.codewars.com/kata/5852d0d463adbd39670000a1/php)
1. [Mystery Class](https://www.codewars.com/kata/5d7169ce7bf8d000180c7fe9/php)
1. [Object-Oriented PHP #1 - Classes, Public Properties and Methods](https://www.codewars.com/kata/579735144be912fd220001d8/php) - Potentially impossible to upgrade as it requires the user to write both a class and 3 global variables, see [above](https://github.com/codewars/content-issues/wiki/List-of-PHP-Kata-to-Update#summary-of-changes)
1. [One Line Task: Largest Rectangle](https://www.codewars.com/kata/590011f0d720bdc6ae000078/php)
1. [Pattern Generator](https://www.codewars.com/kata/598ab728062fc49a22000410/php)
1. [Pattern Generator (mirrored)](https://www.codewars.com/kata/5c6fa3921acd4800085df34d/php)
1. [Perimeter of squares in a rectangle](https://www.codewars.com/kata/559a28007caad2ac4e000083/php)
1. [PHP Immutable](https://www.codewars.com/kata/5aa22977fd8c06df8c0000af/php)
1. [PHP in Action #5 - PHPMailer Intro](https://www.codewars.com/kata/584f6d272ddeec19bf00018a/php)
1. [Pigs in a Pen](https://www.codewars.com/kata/58fdcc51b4f81a0b1e00003e/php)
1. [Points in the circle](https://www.codewars.com/kata/5b55c49d4a317adff500015f/php)
1. [Pokemon Damage Calculator](https://www.codewars.com/kata/536e9a7973130a06eb000e9f/php)
1. [Positions Average](https://www.codewars.com/kata/59f4a0acbee84576800000af/php)
1. [Product of two squares](https://www.codewars.com/kata/558298453b0435384e000101/php)
1. [Pull your words together, man!](https://www.codewars.com/kata/59ad7d2e07157af687000070/php)
1. [Rectangle into Squares](https://www.codewars.com/kata/55466989aeecab5aac00003e/php)
1. [Reflection in PHP #1 - Introduction](https://www.codewars.com/kata/58c8e1c2a7f31af03600008f/php)
1. [Reflection in PHP #3 - Using Reflection on Classes](https://www.codewars.com/kata/58ca951592ce34cff500000e/php)
1. [Reflection in PHP #4 - Puzzle Challenge [Assessment]](https://www.codewars.com/kata/58ce4e9b360ced9470000106/php)
1. [RoboScript #4 - RS3 Patterns to the Rescue](https://www.codewars.com/kata/594b898169c1d644f900002e/php)
1. [Roman Numerals Decoder](https://www.codewars.com/kata/51b6249c4612257ac0000005/php)
1. [Screen Locking Patterns](https://www.codewars.com/kata/585894545a8a07255e0002f1/php)
1. [Selective memory](https://www.codewars.com/kata/58bee820e9f98b215200007c/php)
1. [Shortest Distance to a Character](https://www.codewars.com/kata/5c8bf3ec5048ca2c8e954bf3/php)
1. [Simple assembler interpreter](https://www.codewars.com/kata/58e24788e24ddee28e000053/php)
1. [Simple consecutive pairs](https://www.codewars.com/kata/5a3e1319b6486ac96f000049/php)
1. [Simplifying multilinear polynomials](https://www.codewars.com/kata/55f89832ac9a66518f000118/php)
1. [Smallest possible sum ](https://www.codewars.com/kata/52f677797c461daaf7000740/php)
1. [Snakes and Ladders](https://www.codewars.com/kata/587136ba2eefcb92a9000027/php)
1. [Square Pi's](https://www.codewars.com/kata/5cd12646cf44af0020c727dd/php)
1. [String Scramble](https://www.codewars.com/kata/5822d89270ca28c85c0000f3/php)
1. [Sum Mixed Array](https://www.codewars.com/kata/57eaeb9578748ff92a000009/php)
1. [Text align justify](https://www.codewars.com/kata/537e18b6147aa838f600001b/php)
1. [Texting with an old-school mobile phone](https://www.codewars.com/kata/5ca24526b534ce0018a137b5/php)
1. [The Skiponacci Sequence](https://www.codewars.com/kata/580777ee2e14accd9f000165/php)
1. [The Walker](https://www.codewars.com/kata/5b40b666dfb4291ad9000049/php)
1. [Wave Sorting](https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1/php)
1. [We are Family](https://www.codewars.com/kata/5b602842146a2862d9000085/php)
1. [Weight for weight](https://www.codewars.com/kata/55c6126177c9441a570000cc/php)


After changing assertEquals with assertSame to avoid [this problem](https://github.com/codewars/content-issues/issues/99) some katas failed the automatic change and require manual editing:
1. [A Rule of Divisibility by 7](https://www.codewars.com/kata/55e6f5e58f7817808e00002e/php)
1. [Area of an arrow](https://www.codewars.com/kata/589478160c0f8a40870000bc/php)
1. [Binary Genetic Algorithms](https://www.codewars.com/kata/526f35b9c103314662000007/php)
1. [Brainfuck Translator](https://www.codewars.com/kata/58924f2ca8c628f21a0001a1/php)
1. [Buying a car](https://www.codewars.com/kata/554a44516729e4d80b000012/php)
1. [Calculate mean and concatenate string](https://www.codewars.com/kata/56f7493f5d7c12d1690000b6/php)
1. [Closest and Smallest](https://www.codewars.com/kata/5868b2de442e3fb2bb000119/php)
1. [Convert a String to a Number!](https://www.codewars.com/kata/544675c6f971f7399a000e79/php)
1. [Creating a custom PHP stream wrapper](https://www.codewars.com/kata/5e45099685b5c10030a18252/php)
1. [Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/php)
1. [Driving School Series #2](https://www.codewars.com/kata/589b1c15081bcbfe6700017a/php)
1. [Easy Cyclist's Training](https://www.codewars.com/kata/5879f95892074d769f000272/php)
1. [Easy Line](https://www.codewars.com/kata/56e7d40129035aed6c000632/php)
1. [Euclidean distance in n dimensions](https://www.codewars.com/kata/595877be60d17855980013d3/php)
1. [Fibonacci, Tribonacci and friends](https://www.codewars.com/kata/556e0fccc392c527f20000c5/php)
1. [Financing Plan on Planet XY140Z-n](https://www.codewars.com/kata/559ce00b70041bc7b600013d/php)
1. [Find the Middle of the Product](https://www.codewars.com/kata/5ac54bcbb925d9b437000001/php)
1. [Find the area of the rectangle!](https://www.codewars.com/kata/580a0347430590220e000091/php)
1. [FizzBuzz++](https://www.codewars.com/kata/596925532f709fccf3000077/php)
1. [Fun with lists: filter](https://www.codewars.com/kata/582041237df353e01d000084/php)
1. [Fun with lists: map](https://www.codewars.com/kata/58259d9062cfb45e1a00006b/php)
1. [Functions of Integers on Cartesian Plane](https://www.codewars.com/kata/559e3224324a2b6e66000046/php)
1. [Heron's formula](https://www.codewars.com/kata/57aa218e72292d98d500240f/php)
1. [How good are you really?](https://www.codewars.com/kata/5601409514fc93442500010b/php)
1. [How many dots are covered](https://www.codewars.com/kata/590c6a479f4b9f28e6000084/php)
1. [League Player Rank](https://www.codewars.com/kata/5b59513abdd074895c00004d/php)
1. [Looking for a benefactor](https://www.codewars.com/kata/569b5cec755dd3534d00000f/php)
1. [Molecule to atoms](https://www.codewars.com/kata/52f831fa9d332c6591000511/php)
1. [Mutual Recursion](https://www.codewars.com/kata/53a1eac7e0afd3ad3300008b/php)
1. [One Line Task: Largest Rectangle](https://www.codewars.com/kata/590011f0d720bdc6ae000078/php)
1. [Ordered Count of Characters](https://www.codewars.com/kata/57a6633153ba33189e000074/php)
1. [Parse a linked list from a string](https://www.codewars.com/kata/582c5382f000e535100001a7/php)
1. [Pascal's Triangle](https://www.codewars.com/kata/5226eb40316b56c8d500030f/php)
1. [Pattern Generator (mirrored)](https://www.codewars.com/kata/5c6fa3921acd4800085df34d/php)
1. [Program a Calculator #2 - 3D Vectors](https://www.codewars.com/kata/58ee4962dc4f81d6f400001c/php)
1. [Quarter of the year](https://www.codewars.com/kata/5ce9c1000bab0b001134f5af/php)
1. [Regex Tic Tac Toe Win Checker](https://www.codewars.com/kata/582e0450fe38013dbc0002d3/php)
1. [Regexp Basics - is it IPv4 address?](https://www.codewars.com/kata/567fe8b50c201947bc000056/php)
1. [Return the closest number multiple of 10](https://www.codewars.com/kata/58249d08b81f70a2fc0001a4/php)
1. [Return the first M multiples of N](https://www.codewars.com/kata/593c9175933500f33400003e/php)
1. [Reverse polish notation calculator](https://www.codewars.com/kata/52f78966747862fc9a0009ae/php)
1. [Screen Locking Patterns](https://www.codewars.com/kata/585894545a8a07255e0002f1/php)
1. [Send in the Clones](https://www.codewars.com/kata/58ddffda929dfc2cae0000a5/php)
1. [Simple Fun #181: Rounding](https://www.codewars.com/kata/58bccdf56f25ff6b6d00002f/php)
1. [Simple Fun #74: Growing Plant](https://www.codewars.com/kata/58941fec8afa3618c9000184/php)
1. [Simple Fun #87: Shuffled Array](https://www.codewars.com/kata/589573e3f0902e8919000109/php)
1. [Square Pi's](https://www.codewars.com/kata/5cd12646cf44af0020c727dd/php)
1. [Sum and Length](https://www.codewars.com/kata/571965ccdf7fdb10a00000ea/php)
1. [Sum of Array Averages](https://www.codewars.com/kata/56d5166ec87df55dbe000063/php)
1. [Sum of Intervals](https://www.codewars.com/kata/52b7ed099cdc285c300001cd/php)
1. [Sum of positive](https://www.codewars.com/kata/5715eaedb436cf5606000381/php)
1. [The Walker](https://www.codewars.com/kata/5b40b666dfb4291ad9000049/php)
1. [Tiny Three-Pass Compiler](https://www.codewars.com/kata/5265b0885fda8eac5900093b/php)
1. [Tortoise racing](https://www.codewars.com/kata/55e2adece53b4cdcb900006c/php)
1. [Wave Sorting](https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1/php)
1. [We are Family](https://www.codewars.com/kata/5b602842146a2862d9000085/php)
1. [simple calculator](https://www.codewars.com/kata/5810085c533d69f4980001cf/php)
