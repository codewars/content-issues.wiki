Ruby 3.0 was added. This page lists the kata requiring manual updates.

## Overview

From Ruby 3.0, we'll be using RSpec under the hood instead of a custom test framework. Tests should be compatible as long as the structure matches `describe -> it -> assertion`. Assertion methods from the old test framework is still available to help with migration, but it should not be used for new tests.

`/home/codewarrior/solution.txt` no longer exists, use `/workspace/solution.txt`, which is the standard location for all languages and versions (also exists in older language versions).

`Test.describe` and `Test.it` are no longer supported.


## To Update

To avoid enabling Ruby 3.0 for a kata with [some edge cases](https://github.com/codewars/runner/issues/7#issuecomment-812300488), the structure of the test was checked before running it with Ruby 3.0. This section lists both kata with unsupported test structure or failing with Ruby 3.0.

Examples:

`describe -> assertion` is invalid:
```ruby
describe "Group" do
  Test.assert_equals(add(1, 1), 2)
end
```

`it` without `describe` is invalid:
```ruby
it "test case" do
  Test.assert_equals(add(1, 1), 2)
end
```

Top level assertion is invalid:
```ruby
Test.assert_equals(add(1, 1), 2)
```

Useless test group/case like the following should be removed:
```ruby
describe "Not a test group" do
  puts "some fancy output"
end
```
Unfortunately, there are many from myjinxin. Also, remove/minimize any logs in test cases.

Assertions can be updated to use RSpec matchers at the same time, but fixing the test structure to make it Ruby 3.0 compatible should be prioritized.

Use the new "Fork" feature to update:

![](https://user-images.githubusercontent.com/639336/145141942-4808f278-e911-4e50-9960-4a864219a3e5.png)

You should see "Fork" when viewing a kata with the language you've completed in selected. Click that to open a translation editor with the current version filled in. The proposed changes can be merged or rejected after publishing, just like translations.

## List of Kata

> NOTE: If you find a repeating pattern that can be fixed using a Ruby script, let me know.

These are grouped by the translator unless the translator only did one.

### GiacomoSorbi

1. [2 Arrays 1 Sort](https://www.codewars.com/kata/546b22225874d24fbd00005b/ruby)
1. [80's Kids #1: How Many Licks Does it Take?](https://www.codewars.com/kata/566091b73e119a073100003a/ruby)
1. [80's Kids #3: Punky Brewster's Socks](https://www.codewars.com/kata/5662292ee7e2da24e900012f/ruby)
1. [80's Kids #4: Legends of the Hidden Temple](https://www.codewars.com/kata/56648a2e2c464b8c030000bf/ruby)
1. [80's Kids #7: She's a Small Wonder](https://www.codewars.com/kata/56743fd3a12043ffbb000049/ruby)
1. [A Needle in the Haystack](https://www.codewars.com/kata/56676e8fabd2d1ff3000000c/ruby)
1. [AD2070: Help Lorimar troubleshoot his robots-  ultrasonic distance analysis](https://www.codewars.com/kata/57102bbfd860a3369300089c/ruby)
1. [Acronym Buster](https://www.codewars.com/kata/58397ee871df657929000209/ruby)
1. [Adding Binary Numbers](https://www.codewars.com/kata/55c11989e13716e35f000013/ruby)
1. [Airport Arrivals/Departures - #1](https://www.codewars.com/kata/57feb00f08d102352400026e/ruby)
1. [Algorithmic predicament- Bug Fixing #9](https://www.codewars.com/kata/55d3b1f2c1b2f0d3470000a9/ruby)
1. [Alphabet war - airstrike - letters massacre](https://www.codewars.com/kata/5938f5b606c3033f4700015a/ruby)
1. [Alphabet war](https://www.codewars.com/kata/59377c53e66267c8f6000027/ruby)
1. [Alphabetized](https://www.codewars.com/kata/5970df092ef474680a0000c9/ruby)
1. [Always perfect](https://www.codewars.com/kata/55f3facb78a9fd5b26000036/ruby)
1. [Are they square 2?](https://www.codewars.com/kata/5697a0d35f754d1592000018/ruby)
1. [Array Info](https://www.codewars.com/kata/57f12b4d5f2f22651c00256d/ruby)
1. [Arrays and hex color codes](https://www.codewars.com/kata/597a660f59873cc353000061/ruby)
1. [BBQ Pitmaster](https://www.codewars.com/kata/546e319b8e3b6b56500001f6/ruby)
1. [Balanced Number (Special Numbers Series #1 ) ](https://www.codewars.com/kata/5a4e3782880385ba68000018/ruby)
1. [Band name generator](https://www.codewars.com/kata/59727ff285281a44e3000011/ruby)
1. [Barking mad](https://www.codewars.com/kata/54dba07f03e88a4cec000caf/ruby)
1. [Base Conversion](https://www.codewars.com/kata/526a569ca578d7e6e300034e/ruby)
1. [Basic DeNico](https://www.codewars.com/kata/596f610441372ee0de00006e/ruby)
1. [Basic Sequence Practice](https://www.codewars.com/kata/5436f26c4e3d6c40e5000282/ruby)
1. [Batman Quotes](https://www.codewars.com/kata/551614eb77dd9ee37100003e/ruby)
1. [Breadcrumb Generator](https://www.codewars.com/kata/563fbac924106b8bf7000046/ruby)
1. [Caesar Cipher Helper](https://www.codewars.com/kata/526d42b6526963598d0004db/ruby)
1. [Calculating Expected Utility](https://www.codewars.com/kata/5543e329a69dcb81b9000111/ruby)
1. [Cambridge Word Scramble](https://www.codewars.com/kata/564e48ebaaad20181e000024/ruby)
1. [Chuck Norris III - Cage Match](https://www.codewars.com/kata/57061b6fcb7293901a000ac7/ruby)
1. [Class conundrum - Bug Fixing #7](https://www.codewars.com/kata/55cd4ce59382498cbd000080/ruby)
1. [Computing the complex logarithm function](https://www.codewars.com/kata/590ba2baf06c49595f0000a0/ruby)
1. [Convert between radians and degrees](https://www.codewars.com/kata/544e2c60908f2da03600022a/ruby)
1. [Correct the date-string](https://www.codewars.com/kata/5787628de55533d8ce000b84/ruby)
1. [Custom Christmas Tree](https://www.codewars.com/kata/5a405ba4e1ce0e1d7800012e/ruby)
1. [Cycle Detection: greedy algorithm](https://www.codewars.com/kata/5416f1834c24604c46000696/ruby)
1. [D&D Character generator #3: carrying capacity](https://www.codewars.com/kata/596b467d61c22e9afe00000b/ruby)
1. [Decibel Scale](https://www.codewars.com/kata/5612a42e746aa62de100001a/ruby)
1. [Decimal to any Rational or Irrational Base Converter](https://www.codewars.com/kata/5509609d1dbf20a324000714/ruby)
1. [Delete occurrences of an element if it occurs more than n times](https://www.codewars.com/kata/554ca54ffa7d91b236000023/ruby)
1. [Difference between biggest 2 numbers](https://www.codewars.com/kata/55e3f27d5dee52d8dd0000a9/ruby)
1. [Déjà vu Duplicates](https://www.codewars.com/kata/547f601b4a437a2048000981/ruby)
1. [EAN Validation](https://www.codewars.com/kata/55563df50dda59adf900004d/ruby)
1. [Elementary Arithmetic - Carries Count](https://www.codewars.com/kata/529fdef7488f509b81000061/ruby)
1. [Elo rating - one game, one pair](https://www.codewars.com/kata/55633765da97b266e3000067/ruby)
1. [Explosive Sum](https://www.codewars.com/kata/52ec24228a515e620b0005ef/ruby)
1. [Extra Perfect Numbers (Special Numbers Series  #7)](https://www.codewars.com/kata/5a662a02e626c54e87000123/ruby)
1. [Factorial tail](https://www.codewars.com/kata/55c4eb777e07c13528000021/ruby)
1. [Feed Kahumolings!](https://www.codewars.com/kata/557b75579b03996942000061/ruby)
1. [Fibonacci, Tribonacci and friends](https://www.codewars.com/kata/556e0fccc392c527f20000c5/ruby)
1. [Find heavy ball - level: conqueror](https://www.codewars.com/kata/54404a06cf36258b08000364/ruby)
1. [Find heavy ball - level: master](https://www.codewars.com/kata/544034f426bc6adda200000e/ruby)
1. [Find heavy ball - level: novice](https://www.codewars.com/kata/544047f0cf362503e000036e/ruby)
1. [Finish Guess the Number Game](https://www.codewars.com/kata/568018a64f35f0c613000054/ruby)
1. [Geometric Mean  I](https://www.codewars.com/kata/56ebcea1b9d927f9bf000544/ruby)
1. [Geometric Mean II](https://www.codewars.com/kata/56ec6016a9dfe3346e001242/ruby)
1. [Get the Excel column title!](https://www.codewars.com/kata/56d082c24f60457198000e77/ruby)
1. [Grasshopper - Bug Squashing](https://www.codewars.com/kata/56214b6864fe8813f1000019/ruby)
1. [Group Repeating Fractions](https://www.codewars.com/kata/5613475e4778aab4d600004f/ruby)
1. [HTML Complementary Color](https://www.codewars.com/kata/56be4affc5dc03b84b001d2d/ruby)
1. [Hamming Numbers](https://www.codewars.com/kata/526d84b98f428f14a60008da/ruby)
1. [Hamster me](https://www.codewars.com/kata/595ddfe2fc339d8a7d000089/ruby)
1. [Histogram - H1](https://www.codewars.com/kata/57d532d2164a67cded0001c7/ruby)
1. [Job Matching #1](https://www.codewars.com/kata/56c22c5ae8b139416c00175d/ruby)
1. [Josephus Permutation](https://www.codewars.com/kata/5550d638a99ddb113e0000a2/ruby)
1. [Josephus Survivor](https://www.codewars.com/kata/555624b601231dc7a400017a/ruby)
1. [Jumble words](https://www.codewars.com/kata/589b30ddcf7d024850000089/ruby)
1. [Jumping  Number (Special Numbers Series  #4)](https://www.codewars.com/kata/5a54e796b3bfa8932c0000ed/ruby)
1. [LOTTO 6 aus 49 - 6 of 49](https://www.codewars.com/kata/57a98e8172292d977b000079/ruby)
1. [Last digit of a large number](https://www.codewars.com/kata/5511b2f550906349a70004e1/ruby)
1. [Make a spiral](https://www.codewars.com/kata/534e01fbbb17187c7e0000c6/ruby)
1. [Map function  issue](https://www.codewars.com/kata/560fbc2d636966b21e00009e/ruby)
1. [Max number of people and year in a specific place](https://www.codewars.com/kata/5c01c1525486bf12bd0001cd/ruby)
1. [Maximum Gap (Array Series #4)](https://www.codewars.com/kata/5a7893ef0025e9eb50000013/ruby)
1. [Maximum Multiple](https://www.codewars.com/kata/5aba780a6a176b029800041c/ruby)
1. [Maximum Triplet Sum (Array Series #7) ](https://www.codewars.com/kata/5aa1bcda373c2eb596000112/ruby)
1. [Morse Encoding](https://www.codewars.com/kata/536602df5d0266e7b0000d31/ruby)
1. [Most improved - Puzzles #4](https://www.codewars.com/kata/55da2a419f8361df45000025/ruby)
1. [Multiply Two Numbers Without Integers](https://www.codewars.com/kata/55429103e302cfd97500004e/ruby)
1. [Name on billboard](https://www.codewars.com/kata/570e8ec4127ad143660001fd/ruby)
1. [Ninja vs Samurai: Attack + Block](https://www.codewars.com/kata/517b2bcf8557c200b8000015/ruby)
1. [No Modulo Mk II](https://www.codewars.com/kata/54fd8340b58689c43e001061/ruby)
1. [Number , number ... wait LETTER !](https://www.codewars.com/kata/5782dd86202c0e43410001f6/ruby)
1. [Number encrypting: decypher](https://www.codewars.com/kata/57b2fc418491f9f092000029/ruby)
1. [One Variable Second Degree Equation Solver ](https://www.codewars.com/kata/560ae2027dc9033b5e0000c2/ruby)
1. [Parse the log](https://www.codewars.com/kata/558ecd6398ae4ed3350000c2/ruby)
1. [Permutations Of An Array And Associated Values](https://www.codewars.com/kata/562c5ea7b5fe27d303000054/ruby)
1. [Prefill an Array](https://www.codewars.com/kata/54129112fb7c188740000162/ruby)
1. [Prime number decompositions](https://www.codewars.com/kata/53c93982689f84e321000d62/ruby)
1. [Ratio of Bouncy Numbers](https://www.codewars.com/kata/562b099becfe844f3800000a/ruby)
1. [RegExp Fun #1 - When I miss few days of gym](https://www.codewars.com/kata/5720a81309e1f9b232001c5b/ruby)
1. [Regex Password Validation](https://www.codewars.com/kata/52e1476c8147a7547a000811/ruby)
1. [Remember](https://www.codewars.com/kata/55a243393fb3e87021000198/ruby)
1. [Remove HTML tags using regexp](https://www.codewars.com/kata/58488e89cc8feac6cb000941/ruby)
1. [Return 1, 2, 3 randomly](https://www.codewars.com/kata/593e84f16e836ca9a9000054/ruby)
1. [Reverse every other word in the string](https://www.codewars.com/kata/58d76854024c72c3e20000de/ruby)
1. [Reversed sequence ](https://www.codewars.com/kata/5a00e05cc374cb34d100000d/ruby)
1. [Rigged Dice](https://www.codewars.com/kata/573acc8cffc3d13f61000533/ruby)
1. [Rotation Cipher Cracker](https://www.codewars.com/kata/54729e48e1d2a369e00000d3/ruby)
1. [RuplesJS #3: String EachChar](https://www.codewars.com/kata/56808724e7784d220c00003f/ruby)
1. [SCHEDULE YOUR DA(RRA)Y](https://www.codewars.com/kata/581de9a5b7bad5d369000150/ruby)
1. [Saint Petersburg Paradox Model](https://www.codewars.com/kata/5b830cce4a6acaddf90000b8/ruby)
1. [Same Array?](https://www.codewars.com/kata/558c04ecda7fb8f48b000075/ruby)
1. [Satisfying numbers](https://www.codewars.com/kata/55e7d9d63bdc3caa2500007d/ruby)
1. [Scheduling (Round-Robin)](https://www.codewars.com/kata/550cb646b9e7b565d600048a/ruby)
1. [Scheduling (Shortest Job First or SJF)](https://www.codewars.com/kata/550cc572b9e7b563be00054f/ruby)
1. [Scrabble best word](https://www.codewars.com/kata/563f960e3c73813942000015/ruby)
1. [Scramblies](https://www.codewars.com/kata/55c04b4cc56a697bb0000048/ruby)
1. [Secret Message](https://www.codewars.com/kata/54808e45ab03a2c8330009fb/ruby)
1. [Sectional Array Sort](https://www.codewars.com/kata/58ef87dc4db9b24c6c000092/ruby)
1. [See You Next Happy Year ](https://www.codewars.com/kata/5ae7e3f068e6445bc8000046/ruby)
1. [Selective Array Reversing](https://www.codewars.com/kata/58f6000bc0ec6451960000fd/ruby)
1. [Selective fear of numbers](https://www.codewars.com/kata/55b1fd84a24ad00b32000075/ruby)
1. [Self-Descriptive Numbers](https://www.codewars.com/kata/56a628758f8d06b59800000f/ruby)
1. [Send in the Clones](https://www.codewars.com/kata/58ddffda929dfc2cae0000a5/ruby)
1. [Sequence classifier](https://www.codewars.com/kata/5921c0bc6b8f072e840000c0/ruby)
1. [Sequence to 1](https://www.codewars.com/kata/5a05fe8a06d5b6208e00010b/ruby)
1. [Sharpen up](https://www.codewars.com/kata/563ba37e1f518cf5d2000032/ruby)
1. [Shop Inventory Manager](https://www.codewars.com/kata/55d1d06def244b18c100007c/ruby)
1. [Showing X to Y of Z Products.](https://www.codewars.com/kata/545cff101288c1d2da0006fb/ruby)
1. [SillyCASE](https://www.codewars.com/kata/552ab0a4db0236ff1a00017a/ruby)
1. [Simple AKS Primality Test](https://www.codewars.com/kata/5416d02d932c1df3a3000492/ruby)
1. [Simple Encryption #1 - Alternating Split](https://www.codewars.com/kata/57814d79a56c88e3e0000786/ruby)
1. [Simple Events](https://www.codewars.com/kata/52d3b68215be7c2d5300022f/ruby)
1. [Simple Fun #145: Table Game](https://www.codewars.com/kata/58aa7f18821a769a7d000190/ruby)
1. [Simple Fun #146: Chandos Number](https://www.codewars.com/kata/58aa8368ae929ea2e00000d9/ruby)
1. [Simple Fun #149: Next Day Of Week](https://www.codewars.com/kata/58aa9662c55ffbdceb000101/ruby)
1. [Simple Fun #159: Middle Permutation](https://www.codewars.com/kata/58ad317d1541651a740000c5/ruby)
1. [Simple Fun #165: Withdraw ](https://www.codewars.com/kata/58afce23b0e8046a960000eb/ruby)
1. [Simple Fun #170: Sum Groups](https://www.codewars.com/kata/58b3c2bd917a5caec0000017/ruby)
1. [Simple Fun #172: Count Number](https://www.codewars.com/kata/58b635903e78b34958000056/ruby)
1. [Simple Fun #177: Rank Of Element](https://www.codewars.com/kata/58b8cc7e8e7121740700002d/ruby)
1. [Simple Fun #180: Repeat Adjacent](https://www.codewars.com/kata/58b8dccecf49e57a5a00000e/ruby)
1. [Simple Fun #200: Luxurious House](https://www.codewars.com/kata/58c8af49fd407dea5f000042/ruby)
1. [Simple Fun #223: Parameter Of Number](https://www.codewars.com/kata/5902f1839b8e720287000028/ruby)
1. [Simple Fun #246: Array Center](https://www.codewars.com/kata/590bdaa251ab8267b800005b/ruby)
1. [Simple Fun #268: Triangular Sum](https://www.codewars.com/kata/591404294ef3051cbe000035/ruby)
1. [Simple Fun #270: Evil Code Medal](https://www.codewars.com/kata/5915686ed2563aa6650000ab/ruby)
1. [Simple Fun #279: Finding K](https://www.codewars.com/kata/5919427e5ffc30804900005f/ruby)
1. [Simple Fun #290: Sum Of Threes](https://www.codewars.com/kata/591d3375e51f4a0940000052/ruby)
1. [Simple Fun #301: Rope Skipping Game](https://www.codewars.com/kata/5925138effaed0de490000cf/ruby)
1. [Simple Fun #318: Sort String](https://www.codewars.com/kata/5936256f2e2a27edc9000047/ruby)
1. [Simple Fun #31:  Is Substitution Cipher?](https://www.codewars.com/kata/58870742c815166a960000af/ruby)
1. [Simple Fun #323: Bears And Apples](https://www.codewars.com/kata/594cc999d3cc8c883a00003b/ruby)
1. [Simple Fun #324: Is John Lying?](https://www.codewars.com/kata/594cd799c08247a55a000004/ruby)
1. [Simple Fun #326: The Shortest Time](https://www.codewars.com/kata/5950a4bfc6bf4f433f000031/ruby)
1. [Simple Fun #327: The Final Attack Value](https://www.codewars.com/kata/5951b409aea9beff3f0000c6/ruby)
1. [Simple Fun #334: Two Beggars And Gold](https://www.codewars.com/kata/59547688d8e005759e000092/ruby)
1. [Simple Fun #342: Buy Newspaper](https://www.codewars.com/kata/596c26187bd547f3a6000050/ruby)
1. [Simple Fun #45: New Numeral System](https://www.codewars.com/kata/5888445107a0d57711000032/ruby)
1. [Simple Fun #61: Crossing Sum](https://www.codewars.com/kata/5889ab4928c08c08da00009b/ruby)
1. [Simple Fun #7: Will You?](https://www.codewars.com/kata/58844a13aa037ff143000072/ruby)
1. [Simple Maths Test](https://www.codewars.com/kata/5507309481b8bd3b7e001638/ruby)
1. [Simple fraction to mixed number converter](https://www.codewars.com/kata/556b85b433fb5e899200003f/ruby)
1. [Simplifying multilinear polynomials](https://www.codewars.com/kata/55f89832ac9a66518f000118/ruby)
1. [Sine,cosine and others](https://www.codewars.com/kata/57d52a7f76da830e43000188/ruby)
1. [Single Word Pig Latin](https://www.codewars.com/kata/558878ab7591c911a4000007/ruby)
1. [Sir , showMe  yourID ](https://www.codewars.com/kata/574c51aa3e4ea6de22001363/ruby)
1. [Smallest unused ID](https://www.codewars.com/kata/55eea63119278d571d00006a/ruby)
1. [Smooth numbers](https://www.codewars.com/kata/5b2f6ad842b27ea689000082/ruby)
1. [Snakes and Camels](https://www.codewars.com/kata/5598cb0b3e1af1fbfc00002f/ruby)
1. [So Easy: Charge time calculation](https://www.codewars.com/kata/57ea0ee4491a151fc5000acf/ruby)
1. [Solomon's Quest for the Temporal Crystal](https://www.codewars.com/kata/59d7c910f703c460a2000034/ruby)
1. [Some Circles](https://www.codewars.com/kata/56143efa9d32b3aa65000016/ruby)
1. [Sort an array by value and index](https://www.codewars.com/kata/58e0cb3634a3027180000040/ruby)
1. [Sort by binary ones](https://www.codewars.com/kata/59eb28fb0a2bffafbb0000d6/ruby)
1. [Sort the climbing grades](https://www.codewars.com/kata/58a08e622e7fb654a300000e/ruby)
1. [Sort the odd](https://www.codewars.com/kata/578aa45ee9fd15ff4600090d/ruby)
1. [Sorted Union](https://www.codewars.com/kata/5729c30961cecadc4f001878/ruby)
1. [Sorting Time](https://www.codewars.com/kata/57024825005264fe9200057d/ruby)
1. [Spanish Conjugator](https://www.codewars.com/kata/5a81b78d4a6b344638000183/ruby)
1. [Special  Number (Special Numbers Series  #5)](https://www.codewars.com/kata/5a55f04be6be383a50000187/ruby)
1. [Split The Bill](https://www.codewars.com/kata/5641275f07335295f10000d0/ruby)
1. [Sports league table - help your local team!](https://www.codewars.com/kata/566fd169d39cf89e1e000044/ruby)
1. [Statistics in Kata 1: OR case - Unfair dice](https://www.codewars.com/kata/575eac1f484486d4600000b2/ruby)
1. [Strange principal](https://www.codewars.com/kata/55fc061cc4f485a39900001f/ruby)
1. [String Suffixes](https://www.codewars.com/kata/559d34cb2e65e765b90000f0/ruby)
1. [String Templates - Bug Fixing #5](https://www.codewars.com/kata/55c90cad4b0fe31a7200001f/ruby)
1. [String average](https://www.codewars.com/kata/5966847f4025872c7d00015b/ruby)
1. [String basics](https://www.codewars.com/kata/56326c13e63f90538d00004e/ruby)
1. [String searching with wildcard](https://www.codewars.com/kata/546c7f89bed2e12fb300056f/ruby)
1. [String subpattern recognition III](https://www.codewars.com/kata/5a4a2973d8e14586c700000a/ruby)
1. [String subpattern recognition I](https://www.codewars.com/kata/5a49f074b3bfa89b4c00002b/ruby)
1. [String to integer conversion](https://www.codewars.com/kata/54fdadc8762e2e51e400032c/ruby)
1. [String to list of integers.](https://www.codewars.com/kata/5727868888095bdf5c001d3d/ruby)
1. [Sub-array elements sum](https://www.codewars.com/kata/5b5e0ef007a26632c400002a/ruby)
1. [Sudoku Solution Validator](https://www.codewars.com/kata/529bf0e9bdf7657179000008/ruby)
1. [Sum Times Tables](https://www.codewars.com/kata/551e51155ed5ab41450006e1/ruby)
1. [Sum of Multiples](https://www.codewars.com/kata/57241e0f440cd279b5000829/ruby)
1. [Sum of a Sequence [Hard-Core Version]](https://www.codewars.com/kata/587a88a208236efe8500008b/ruby)
1. [Sum of a nested list](https://www.codewars.com/kata/5a15a4db06d5b6d33c000018/ruby)
1. [Sum of differences between products and LCMs](https://www.codewars.com/kata/56e56756404bb1c950000992/ruby)
1. [Sum of integers in string](https://www.codewars.com/kata/598f76a44f613e0e0b000026/ruby)
1. [Sum of many ints](https://www.codewars.com/kata/54c2fc0552791928c9000517/ruby)
1. [Sum of nested numbers](https://www.codewars.com/kata/5845e6a7ae92e294f4000315/ruby)
1. [Sum of numerous arguments](https://www.codewars.com/kata/55c5b03f8c28da9a51000045/ruby)
1. [Summarize ranges](https://www.codewars.com/kata/55fb6537544ae06ccc0000dc/ruby)
1. [Suzuki needs help lining up his students!](https://www.codewars.com/kata/5701800886306a876a001031/ruby)
1. [Swapping values (Revamped!)](https://www.codewars.com/kata/5956a69343e2a8e67b00000a/ruby)
1. [Sweet Dreams are Made of Cheese](https://www.codewars.com/kata/5ab7ee556a176b1043000047/ruby)
1. [Switch/Case - Bug Fixing #6](https://www.codewars.com/kata/55c933c115a8c426ac000082/ruby)
1. [T.T.T.27: Four piles of apples](https://www.codewars.com/kata/57aae4facf1fa57b3300005d/ruby)
1. [Take a picture !](https://www.codewars.com/kata/56c9f47b0844d85f81000fc2/ruby)
1. [Temperature analysis I](https://www.codewars.com/kata/588e0f11b7b4a5b373000041/ruby)
1. [Testing the Porges hypothesis](https://www.codewars.com/kata/5adf3cd70774db8e8c000007/ruby)
1. [Text align justify](https://www.codewars.com/kata/537e18b6147aa838f600001b/ruby)
1. [The Coins of Ter | Round to the Next N](https://www.codewars.com/kata/55d38b959f9c33f3fb00007d/ruby)
1. [The Ladies of ENIAC](https://www.codewars.com/kata/56d31aaefd3a52902a000d66/ruby)
1. [The Lazy Startup Office](https://www.codewars.com/kata/578fdcfc75ffd1112c0001a1/ruby)
1. [The Most Amicable of Numbers](https://www.codewars.com/kata/56b5ebaa26fd54188b000018/ruby)
1. [The Office V - Find a Chair ](https://www.codewars.com/kata/57f6051c3ff02f3b7300008b/ruby)
1. [The Sceptical Kid Generator](https://www.codewars.com/kata/570957fc20a35bd2df0004f9/ruby)
1. [The Supermarket Queue](https://www.codewars.com/kata/57b06f90e298a7b53d000a86/ruby)
1. [The Union Jack](https://www.codewars.com/kata/5620281f0eeee479cd000020/ruby)
1. [The most asked question on CodeWars](https://www.codewars.com/kata/5935ecef7705f9614500002d/ruby)
1. [The old switcheroo 2](https://www.codewars.com/kata/55d6a0e4ededb894be000005/ruby)
1. [The old switcheroo](https://www.codewars.com/kata/55d410c492e6ed767000004f/ruby)
1. [There are two kinds of people](https://www.codewars.com/kata/59686005664610557c0000d6/ruby)
1. [Thinkful - List and Loop Drills: Inverse Slicer](https://www.codewars.com/kata/586ec0b8d098206cce001141/ruby)
1. [Thinkful - Logic Drills: Red and bumpy](https://www.codewars.com/kata/5864cdc483f7e6df980001c8/ruby)
1. [Thinkful - Number Drills: Pixelart planning](https://www.codewars.com/kata/58630e2ae88af44d2b0000ea/ruby)
1. [Thinkful - Number Drills: Rømer temperature](https://www.codewars.com/kata/5862eeeae20244d5eb000005/ruby)
1. [Thinking & Testing : How many "word"?](https://www.codewars.com/kata/56eff1e64794404a720002d2/ruby)
1. [Thue-Morse Sequence](https://www.codewars.com/kata/591aa1752afcb02fa300002a/ruby)
1. [Tic-Tac-Toe-like table Generator](https://www.codewars.com/kata/5b817c2a0ce070ace8002be0/ruby)
1. [Tidy Number (Special Numbers Series  #9)](https://www.codewars.com/kata/5a87449ab1710171300000fd/ruby)
1. [Time For Validation](https://www.codewars.com/kata/560316ebd59297a89a000094/ruby)
1. [Tip Calculator](https://www.codewars.com/kata/56598d8076ee7a0759000087/ruby)
1. [Tom's Allergies](https://www.codewars.com/kata/58be35e9e36224a33f000023/ruby)
1. [Tongues](https://www.codewars.com/kata/52763db7cffbc6fe8c0007f8/ruby)
1. [Total increasing or decreasing numbers up to a power of 10](https://www.codewars.com/kata/55b195a69a6cc409ba000053/ruby)
1. [Training JS #22: Unlock new skills--Arrow function,spread operator and deconstruction](https://www.codewars.com/kata/572ab0cfa3af384df7000ff8/ruby)
1. [Tram Capacity](https://www.codewars.com/kata/5b190aa7803388ec97000054/ruby)
1. [Transform To Prime](https://www.codewars.com/kata/5a946d9fba1bb5135100007c/ruby)
1. [Transpose of a Matrix](https://www.codewars.com/kata/559656796d8fb52e17000003/ruby)
1. [Transpose two strings in an array](https://www.codewars.com/kata/581f4ac139dc423f04000b99/ruby)
1. [Triple Shiftian Numbers](https://www.codewars.com/kata/56b7526481290c2ff1000c75/ruby)
1. [Triple trouble](https://www.codewars.com/kata/55d5434f269c0c3f1b000058/ruby)
1. [Trumpness detector](https://www.codewars.com/kata/57829376a1b8d576640000d6/ruby)
1. [Tube strike options calculator](https://www.codewars.com/kata/568ade64cfd7a55d9300003e/ruby)
1. [Turkish National Identity Number](https://www.codewars.com/kata/556021360863a1708900007b/ruby)
1. [Two Joggers](https://www.codewars.com/kata/5274d9d3ebc3030802000165/ruby)
1. [Two cube sums](https://www.codewars.com/kata/55fd4919ce2a1d7c0d0000f3/ruby)
1. [Two's complement](https://www.codewars.com/kata/5874d1c9d5abe8e534000235/ruby)
1. [Typoglycemia Generator](https://www.codewars.com/kata/55953e906851cf2441000032/ruby)
1. [UN-usual Sort](https://www.codewars.com/kata/5443b8857fc4473cb90008e4/ruby)
1. [Unexpected parsing](https://www.codewars.com/kata/54fdaa4a50f167b5c000005f/ruby)
1. [Unique In Order](https://www.codewars.com/kata/54e6533c92449cc251001667/ruby)
1. [Upstream/Downstream](https://www.codewars.com/kata/58162692c2a518f03a000189/ruby)
1. [Urban Dictionary](https://www.codewars.com/kata/5631ac5139795b281d00007d/ruby)
1. [V     A     P     O     R     C     O     D     E](https://www.codewars.com/kata/5966eeb31b229e44eb00007a/ruby)
1. [Valid HK Phone Number](https://www.codewars.com/kata/56f54d45af5b1fec4b000cce/ruby)
1. [Valid Parentheses](https://www.codewars.com/kata/52774a314c2333f0a7000688/ruby)
1. [Validate Sudoku with size `NxN`](https://www.codewars.com/kata/540afbe2dc9f615d5e000425/ruby)
1. [Volume of a cup](https://www.codewars.com/kata/56a13035eb55c8436a000041/ruby)
1. [Vowel Shifting](https://www.codewars.com/kata/577e277c9fb2a5511c00001d/ruby)
1. [What is my name score? #1](https://www.codewars.com/kata/576a29ab726f4bba4b000bb1/ruby)
1. [What's in a name?](https://www.codewars.com/kata/59daf400beec9780a9000045/ruby)
1. [Wheel of Fortune](https://www.codewars.com/kata/55191f78cd82ff246f000784/ruby)
1. [Where is Vasya?](https://www.codewars.com/kata/554754ac9d8ac3be120000b2/ruby)
1. [Where is my parent!?(cry)](https://www.codewars.com/kata/58539230879867a8cd00011c/ruby)
1. [Where's Wally](https://www.codewars.com/kata/55f91a98db47502cfc00001b/ruby)
1. [Width-Height Ratio](https://www.codewars.com/kata/55486cb94c9d3251560000ff/ruby)
1. [Word Patterns](https://www.codewars.com/kata/562846dd1f77ab7c00000033/ruby)
1. [WordSquare](https://www.codewars.com/kata/578e07d590f2bb8d3300001d/ruby)
1. [Wordify an integer](https://www.codewars.com/kata/553a2461098c64ae53000041/ruby)
1. [World Bits War](https://www.codewars.com/kata/58865bfb41e04464240000b0/ruby)
1. [X marks the spot!](https://www.codewars.com/kata/55cc20eb943f1d8b11000045/ruby)
1. [Yes No Yes No](https://www.codewars.com/kata/573c84bf0addf9568d001299/ruby)
1. [You are a Cube!](https://www.codewars.com/kata/57da5365a82a1998440000a9/ruby)
1. [Zebulan's Nightmare](https://www.codewars.com/kata/570fd7ad34e6130455001835/ruby)
1. [draw me a chessboard](https://www.codewars.com/kata/56242b89689c35449b000059/ruby)
1. [filterEvenLengthWords](https://www.codewars.com/kata/59564f3bcc15b5591a00004a/ruby)
1. [longest_palindrome](https://www.codewars.com/kata/54bb6f887e5a80180900046b/ruby)
1. [makeAcronym](https://www.codewars.com/kata/557efeb04effce569d000022/ruby)
1. [makeBackronym](https://www.codewars.com/kata/55805ab490c73741b7000064/ruby)
1. [noobCode 04: HOT SINGLES...compare two arrays, return the unpaired items !](https://www.codewars.com/kata/57475353facb0e7431000651/ruby)
1. [repeatIt](https://www.codewars.com/kata/557af9418895e44de7000053/ruby)
1. [reverseIt](https://www.codewars.com/kata/557a2c136b19113912000010/ruby)
1. [sum2total](https://www.codewars.com/kata/559fed8454b12433ff0000a2/ruby)
1. [validDate Regex](https://www.codewars.com/kata/548db0bd1df5bbf29b0000b7/ruby)
1. [validate code with simple regex](https://www.codewars.com/kata/56a25ba95df27b7743000016/ruby)
1. [zero-balanced Array](https://www.codewars.com/kata/59c6fa6972851e8959000067/ruby)


### anter69

1. [Build a square](https://www.codewars.com/kata/59a96d71dbe3b06c0200009c/ruby)
1. [Calculate Derivative #1 - Single Integer Equation](https://www.codewars.com/kata/5a0350c380171ffd7b00012a/ruby)
1. [Cat and Mouse - 2D Version](https://www.codewars.com/kata/57f8842367c96a89dc00018e/ruby)
1. [Coloured Triangles](https://www.codewars.com/kata/5a25ac6ac5e284cfbe000111/ruby)
1. [Consecutive Count](https://www.codewars.com/kata/59c3e819d751df54e9000098/ruby)
1. [Consecutive items](https://www.codewars.com/kata/5f6d533e1475f30001e47514/ruby)
1. [Converting Measures](https://www.codewars.com/kata/5acfab8d23c81836c90000eb/ruby)
1. [Coprime Validator](https://www.codewars.com/kata/585c50e75d0930e6a7000336/ruby)
1. [Corner circle](https://www.codewars.com/kata/5898761a9c700939ee000011/ruby)
1. [Count characters in your string](https://www.codewars.com/kata/52efefcbcdf57161d4000091/ruby)
1. [Count the divisible numbers](https://www.codewars.com/kata/55a5c82cd8e9baa49000004c/ruby)
1. [Create Four Letter Birding Codes from Bird Names](https://www.codewars.com/kata/5a580064e6be38fd34000147/ruby)
1. [Data Reverse](https://www.codewars.com/kata/569d488d61b812a0f7000015/ruby)
1. [Data compression using run-length encoding](https://www.codewars.com/kata/578bf2d8daa01a4ee8000046/ruby)
1. [Death by Coffee](https://www.codewars.com/kata/57db78d3b43dfab59c001abe/ruby)
1. [Decipher Student Messages](https://www.codewars.com/kata/5a1a144f8ba914bbe800003f/ruby)
1. [Design a Simple Automaton (Finite State Machine)](https://www.codewars.com/kata/5268acac0d3f019add000203/ruby)
1. [Determine if the poker hand is flush](https://www.codewars.com/kata/5acbc3b3481ebb23a400007d/ruby)
1. [Devil's Sequence](https://www.codewars.com/kata/582110dc2fd420bf7f00117b/ruby)
1. [Difference of 2](https://www.codewars.com/kata/5340298112fa30e786000688/ruby)
1. [Digits Average](https://www.codewars.com/kata/5a32526ae1ce0ec0f10000b2/ruby)
1. [Filter valid romans](https://www.codewars.com/kata/58334362c5637ad0bb0001c2/ruby)
1. [Find Your Villain Name](https://www.codewars.com/kata/536c00e21da4dc0a0700128b/ruby)
1. [Find all pairs](https://www.codewars.com/kata/5c55ad8c9d76d41a62b4ede3/ruby)
1. [Find min and max](https://www.codewars.com/kata/57a1ae8c7cb1f31e4e000130/ruby)
1. [Find out whether the shape is a cube](https://www.codewars.com/kata/58d248c7012397a81800005c/ruby)
1. [Find the Integral](https://www.codewars.com/kata/59811fd8a070625d4c000013/ruby)
1. [Find the Missing Number](https://www.codewars.com/kata/57f5e7bd60d0a0cfd900032d/ruby)
1. [Find the Nth Catalan number](https://www.codewars.com/kata/579637b41ace7f92ae000282/ruby)
1. [Find the missing term in an Arithmetic Progression](https://www.codewars.com/kata/52de553ebb55d1fca3000371/ruby)
1. [FizzBuzz Backwards](https://www.codewars.com/kata/59ad13d5589d2a1d84000020/ruby)
1. [Football - Yellow and Red Cards](https://www.codewars.com/kata/5cde4e3f52910d00130dc92c/ruby)
1. [GCD Matrix](https://www.codewars.com/kata/58a30be22d5b6ca8d9000012/ruby)
1. [Generala - Dice Game](https://www.codewars.com/kata/5f70c55c40b1c90032847588/ruby)
1. [Geometric Progression Sequence](https://www.codewars.com/kata/55caef80d691f65cb6000040/ruby)
1. [Give me a Diamond](https://www.codewars.com/kata/5503013e34137eeeaa001648/ruby)
1. [Graceful Tipping](https://www.codewars.com/kata/5eb27d81077a7400171c6820/ruby)
1. [Gravity Flip (3D version)](https://www.codewars.com/kata/5f849ab530b05d00145b9495/ruby)
1. [Guess the Sequence](https://www.codewars.com/kata/5b45e4b3f41dd36bf9000090/ruby)
1. [Happy numbers](https://www.codewars.com/kata/5464cbfb1e0c08e9b3000b3e/ruby)
1. [Hexadecimal Keys](https://www.codewars.com/kata/5962ddfc2f9addd52200001d/ruby)
1. [High score table](https://www.codewars.com/kata/5962bbea6878a381ed000036/ruby)
1. [Highest Rank Number in an Array](https://www.codewars.com/kata/5420fc9bb5b2c7fd57000004/ruby)
1. [How Many Differences of Squares?](https://www.codewars.com/kata/5afa08f23e971553170001e0/ruby)
1. [How Many Unique Consonants?](https://www.codewars.com/kata/5a19226646d843de9000007d/ruby)
1. [Interview Question (easy)](https://www.codewars.com/kata/5b358a1e228d316283001892/ruby)
1. [Is There an Odd Bit?](https://www.codewars.com/kata/5d6f49d85e45290016bf4718/ruby)
1. [Iterative Rotation Cipher](https://www.codewars.com/kata/5a3357ae8058425bde002674/ruby)
1. [LZ78 compression](https://www.codewars.com/kata/5db42a943c3c65001dcedb1a/ruby)
1. [Langton's ant](https://www.codewars.com/kata/58e6996019af2cff71000081/ruby)
1. [Largest Number Arrangement](https://www.codewars.com/kata/59d902f627ee004281000160/ruby)
1. [Largest Value of a Power Less Than a Number](https://www.codewars.com/kata/5e860c16c7826f002dc60ebb/ruby)
1. [Last Digit to Appear in Sequence of Powers](https://www.codewars.com/kata/5ccfcfad7306d900269da53f/ruby)
1. [Leonardo numbers](https://www.codewars.com/kata/5b2117eea454c89d4400005f/ruby)
1. [Life Path Number](https://www.codewars.com/kata/5a1a76c8a7ad6aa26a0007a0/ruby)
1. [Loneliest character](https://www.codewars.com/kata/5f885fa9f130ea00207c7dc8/ruby)
1. [Longest alphabetical substring](https://www.codewars.com/kata/5a7f58c00025e917f30000f1/ruby)
1. [Loose Change](https://www.codewars.com/kata/5571f712ddf00b54420000ee/ruby)
1. [Lucas-Lehmer Test for Mersenne Primes](https://www.codewars.com/kata/5416fac7932c1dcc4f0006b4/ruby)
1. [Merge in 2048](https://www.codewars.com/kata/55e1990978c60e5052000011/ruby)
1. [Message Validator](https://www.codewars.com/kata/5fc7d2d2682ff3000e1a3fbc/ruby)
1. [Message from Aliens](https://www.codewars.com/kata/598980a41e55117d93000015/ruby)
1. [Mirror, mirror, on the wall...](https://www.codewars.com/kata/5f55ecd770692e001484af7d/ruby)
1. [Mongodb ObjectID](https://www.codewars.com/kata/52fefe6cb0091856db00030e/ruby)
1. [Mr Martingale](https://www.codewars.com/kata/5eb34624fec7d10016de426e/ruby)
1. [Multiplicative Persistence... What's special about 277777788888899?](https://www.codewars.com/kata/5c942f40bc4575001a3ea7ec/ruby)
1. [Multiply by a number, so it becomes a perfect power](https://www.codewars.com/kata/5ee98cf315741d00104499e5/ruby)
1. [Mysterious Pattern](https://www.codewars.com/kata/580ec64394291d946b0002a1/ruby)
1. [New Cashier Does Not Know About Space or Shift ](https://www.codewars.com/kata/5d23d89906f92a00267bb83d/ruby)
1. [Next Prime](https://www.codewars.com/kata/58e230e5e24dde0996000070/ruby)
1. [Nth power rules them all!](https://www.codewars.com/kata/58aed2cafab8faca1d000e20/ruby)
1. [Number Zoo Patrol](https://www.codewars.com/kata/5276c18121e20900c0000235/ruby)
1. [Password maker](https://www.codewars.com/kata/5637b03c6be7e01d99000046/ruby)
1. [Perimeter of a Rectangle](https://www.codewars.com/kata/58424c2e5692f50715000080/ruby)
1. [Pitches and Notes](https://www.codewars.com/kata/5a0599908ba914a6cf000138/ruby)
1. [Pizza Payments](https://www.codewars.com/kata/5b043e3886d0752685000009/ruby)
1. [Polish alphabet](https://www.codewars.com/kata/57ab2d6072292dbf7c000039/ruby)
1. [Polybius square cipher - encode](https://www.codewars.com/kata/542a823c909c97da4500055e/ruby)
1. [Process Waterfowl Survey Data Results](https://www.codewars.com/kata/5b0737c724c0686bf8000172/ruby)
1. [Range of Integers in an Unsorted String](https://www.codewars.com/kata/5b6b67a5ecd0979e5b00000e/ruby)
1. [Ranking Poker Hands](https://www.codewars.com/kata/5739174624fc28e188000465/ruby)
1. [Re-organize the weapons!](https://www.codewars.com/kata/5470ae03304c1250b4000e57/ruby)
1. [Regex for a decimal number divisible by 4](https://www.codewars.com/kata/5bf6bd7a3efceeda4700011f/ruby)
1. [Relatively Prime Numbers](https://www.codewars.com/kata/56b0f5f84de0afafce00004e/ruby)
1. [Remove consecutive duplicate words](https://www.codewars.com/kata/5b39e91ee7a2c103300018b3/ruby)
1. [Responsible Drinking](https://www.codewars.com/kata/5aee86c5783bb432cd000018/ruby)
1. [Return the day ](https://www.codewars.com/kata/59dd3ccdded72fc78b000b25/ruby)
1. [Reverse FizzBuzz](https://www.codewars.com/kata/5a622f5f85bef7a9e90009e2/ruby)
1. [Reversing a Process](https://www.codewars.com/kata/5dad6e5264e25a001918a1fc/ruby)
1. [RoboScript #2 - Implement the RS1 Specification](https://www.codewars.com/kata/5870fa11aa0428da750000da/ruby)
1. [Roman numerals, Zeroes and Fractions](https://www.codewars.com/kata/55832eda1430b01275000059/ruby)
1. [Santa's Naughty List](https://www.codewars.com/kata/5a0b4dc2ffe75f72f70000ef/ruby)
1. [Say Me Please Operations](https://www.codewars.com/kata/5b5e0c0d83d64866bc00001d/ruby)
1. [See You Next Happy Number](https://www.codewars.com/kata/5b234007d74b5b90f20000a8/ruby)
1. [Shared Bit Counter](https://www.codewars.com/kata/58a5aeb893b79949eb0000f1/ruby)
1. [Sharkovsky's Theorem](https://www.codewars.com/kata/5f579a3b34d5ad002819eb9e/ruby)
1. [Simple  Barcode Scanner](https://www.codewars.com/kata/55f4ad47ada1dd22f1000088/ruby)
1. [Simple Finite State Machine Compiler](https://www.codewars.com/kata/59923f1301726f5430000059/ruby)
1. [Simple Fun #395: Fibonacci digit sequence](https://www.codewars.com/kata/5bc555bb62a4cec849000047/ruby)
1. [Sliding Puzzle Verification](https://www.codewars.com/kata/5e28b3ff0acfbb001f348ccc/ruby)
1. [Smoking Timmy](https://www.codewars.com/kata/5a0aae48ba2a14cfa600016d/ruby)
1. [Sophie Germain primes](https://www.codewars.com/kata/5e4bc40177606e0014df951f/ruby)
1. [Sort odd and even numbers in different order](https://www.codewars.com/kata/5a1cb5406975987dd9000028/ruby)
1. [Split and then add both sides of an array together.](https://www.codewars.com/kata/5946a0a64a2c5b596500019a/ruby)
1. [Square Pi's](https://www.codewars.com/kata/5cd12646cf44af0020c727dd/ruby)
1. [Square sums (simple)](https://www.codewars.com/kata/5a6b24d4e626c59d5b000066/ruby)
1. [String -> N iterations -> String](https://www.codewars.com/kata/5ae43ed6252e666a6b0000a4/ruby)
1. [String Letter Counting](https://www.codewars.com/kata/59e19a747905df23cb000024/ruby)
1. [Strong Number (Special Numbers Series #2)  ](https://www.codewars.com/kata/5a4d303f880385399b000001/ruby)
1. [Strong password?](https://www.codewars.com/kata/57e35f1bc763b8ccce000038/ruby)
1. [Sum - Square Even, Root Odd](https://www.codewars.com/kata/5a4b16435f08299c7000274f/ruby)
1. [Sum Factorial](https://www.codewars.com/kata/56b0f6243196b9d42d000034/ruby)
1. [Sum even numbers](https://www.codewars.com/kata/586beb5ba44cfc44ed0006c3/ruby)
1. [Sum of all numbers with the same digits (performance edition)](https://www.codewars.com/kata/5eb9a92898f59000184c8e34/ruby)
1. [T9 Predictor](https://www.codewars.com/kata/5b085335abe956c1ef000266/ruby)
1. [Take the Derivative](https://www.codewars.com/kata/5963c18ecb97be020b0000a2/ruby)
1. [Test's results](https://www.codewars.com/kata/599db0a227ca9f294b0000c8/ruby)
1. [The Pony Express](https://www.codewars.com/kata/5b18e9e06aefb52e1d0001e9/ruby)
1. [The Road-Kill Detective](https://www.codewars.com/kata/58e18c5434a3022d270000f2/ruby)
1. [The Speed of Letters](https://www.codewars.com/kata/5fc7caa854783c002196f2cb/ruby)
1. [The Spider and the Fly (Jumping Spider)](https://www.codewars.com/kata/5a30e7e9c5e28454790000c1/ruby)
1. [The Vowel Code](https://www.codewars.com/kata/53697be005f803751e0015aa/ruby)
1. [The nth smallest integer](https://www.codewars.com/kata/57a03b8872292dd851000069/ruby)
1. [Thinkful - List Drills: Longest word](https://www.codewars.com/kata/58670300f04e7449290000e5/ruby)
1. [Thinking & Testing : Math of Primary School](https://www.codewars.com/kata/56d9b46113f38864b8000c5a/ruby)
1. [Thinking & Testing : Retention and discard](https://www.codewars.com/kata/56ee0448588cbb60740013b9/ruby)
1. [Thinking & Testing : Sport Star](https://www.codewars.com/kata/56dd927e4c9055f8470013a5/ruby)
1. [Total Primes](https://www.codewars.com/kata/5a516c2efd56cbd7a8000058/ruby)
1. [Traffic Count During Peak Hours](https://www.codewars.com/kata/586ed2dbaa0428f791000885/ruby)
1. [Turkish Numbers, 0-99](https://www.codewars.com/kata/5ebd53ea50d0680031190b96/ruby)
1. [Ulam Sequences](https://www.codewars.com/kata/5995ff073acba5fa3a00011d/ruby)
1. [Unary Messages](https://www.codewars.com/kata/5e5ccbda30e9d0001ec77bb6/ruby)
1. [Update inventory  in your smartphone store](https://www.codewars.com/kata/57a31ce7cf1fa5a1e1000227/ruby)
1. [Upside-Down Pyramid Addition...REVERSED!](https://www.codewars.com/kata/5cc1e284ece231001ccf7014/ruby)
1. [What Color is Your Name?](https://www.codewars.com/kata/5705c699cb729350870003b7/ruby)

### g964

1. [1/n- Cycle](https://www.codewars.com/kata/5a057ec846d843c81a0000ad/ruby)
1. [A Rule of Divisibility by 13](https://www.codewars.com/kata/564057bc348c7200bd0000ff/ruby)
1. [A Rule of Divisibility by 7](https://www.codewars.com/kata/55e6f5e58f7817808e00002e/ruby)
1. [A disguised sequence (I)](https://www.codewars.com/kata/563f0c54a22b9345bf000053/ruby)
1. [All Inclusive?](https://www.codewars.com/kata/5700c9acc1555755be00027e/ruby)
1. [Are they the "same"?](https://www.codewars.com/kata/550498447451fbbd7600041c/ruby)
1. [Around Fibonacci: chunks and counts](https://www.codewars.com/kata/59bf943cafcda28e31000130/ruby)
1. [Backwards Read Primes](https://www.codewars.com/kata/5539fecef69c483c5a000015/ruby)
1. [Ball Upwards](https://www.codewars.com/kata/566be96bb3174e155300001b/ruby)
1. [Banker's Plan](https://www.codewars.com/kata/56445c4755d0e45b8c00010a/ruby)
1. [Best travel](https://www.codewars.com/kata/55e7280b40e1c4a06d0000aa/ruby)
1. [Bouncing Balls](https://www.codewars.com/kata/5544c7a5cb454edb3c000047/ruby)
1. [Braking well](https://www.codewars.com/kata/565c0fa6e3a7d39dee000125/ruby)
1. [Build a pile of Cubes](https://www.codewars.com/kata/5592e3bd57b64d00f3000047/ruby)
1. [Buying a car](https://www.codewars.com/kata/554a44516729e4d80b000012/ruby)
1. [Calculate the Harmonic Conjugated Point of a Triplet  of Aligned Points](https://www.codewars.com/kata/5600e00e42bcb7b9dc00014e/ruby)
1. [Catalog](https://www.codewars.com/kata/59d9d8cb27ee005972000045/ruby)
1. [Closest and Smallest](https://www.codewars.com/kata/5868b2de442e3fb2bb000119/ruby)
1. [Coding with Squared Strings](https://www.codewars.com/kata/56fcc393c5957c666900024d/ruby)
1. [Color Choice](https://www.codewars.com/kata/55be10de92aad5ef28000023/ruby)
1. [Composing squared strings](https://www.codewars.com/kata/56f253dd75e340ff670002ac/ruby)
1. [Consecutive k-Primes](https://www.codewars.com/kata/573182c405d14db0da00064e/ruby)
1. [Consecutive strings](https://www.codewars.com/kata/56a5d994ac971f1ac500003e/ruby)
1. [Count the Digit](https://www.codewars.com/kata/566fc12495810954b1000030/ruby)
1. [Decimal to Factorial and Back](https://www.codewars.com/kata/54e320dcebe1e583250008fd/ruby)
1. [Deodorant Evaporator](https://www.codewars.com/kata/5506b230a11c0aeab3000c1f/ruby)
1. [Diophantine Equation](https://www.codewars.com/kata/554f76dca89983cc400000bb/ruby)
1. [Directions Reduction](https://www.codewars.com/kata/550f22f4d758534c1100025a/ruby)
1. [Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/ruby)
1. [Disguised sequences (II)](https://www.codewars.com/kata/56fe17fcc25bf3e19a000292/ruby)
1. [Divisible Ints](https://www.codewars.com/kata/566859a83557837d9700001a/ruby)
1. [Double Cola](https://www.codewars.com/kata/551dd1f424b7a4cdae0001f0/ruby)
1. [Drying Potatoes](https://www.codewars.com/kata/58ce8725c835848ad6000007/ruby)
1. [Ease the StockBroker](https://www.codewars.com/kata/54de3257f565801d96001200/ruby)
1. [Easy Cyclist's Training](https://www.codewars.com/kata/5879f95892074d769f000272/ruby)
1. [Easy Diagonal](https://www.codewars.com/kata/559b8e46fa060b2c6a0000bf/ruby)
1. [Easy Line](https://www.codewars.com/kata/56e7d40129035aed6c000632/ruby)
1. [Easy wallpaper](https://www.codewars.com/kata/567501aec64b81e252000003/ruby)
1. [Emirps](https://www.codewars.com/kata/55de8eabd9bef5205e0000ba/ruby)
1. [Errors : histogram](https://www.codewars.com/kata/59f44c7bd4b36946fd000052/ruby)
1. [Especially Joyful Numbers](https://www.codewars.com/kata/570523c146edc287a50014b1/ruby)
1. [Euler's method for a first-order ODE](https://www.codewars.com/kata/56347fcfd086de8f11000014/ruby)
1. [Experimenting with a sequence of complex numbers](https://www.codewars.com/kata/5b06c990908b7eea73000069/ruby)
1. [Exponentials as fractions](https://www.codewars.com/kata/54f5f22a00ecc4184c000034/ruby)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/ruby)
1. [Fibo akin](https://www.codewars.com/kata/5772382d509c65de7e000982/ruby)
1. [Financing Plan on Planet XY140Z-n](https://www.codewars.com/kata/559ce00b70041bc7b600013d/ruby)
1. [Find the First Number in Having a Certain Number of Divisors I](https://www.codewars.com/kata/5612ab201830eb000f0000c0/ruby)
1. [Find the smallest](https://www.codewars.com/kata/573992c724fc289553000e95/ruby)
1. [Finding the Closest Maximum Values of a Function to an Upper Limit](https://www.codewars.com/kata/56085481f82c1672d000001f/ruby)
1. [First Variation on Caesar Cipher](https://www.codewars.com/kata/5508249a98b3234f420000fb/ruby)
1. [Floating-point Approximation (I)](https://www.codewars.com/kata/58184387d14fc32f2b0012b2/ruby)
1. [Floating-point Approximation (II)](https://www.codewars.com/kata/581ee0db1bbdd04e010002fd/ruby)
1. [Floating-point Approximation (III)](https://www.codewars.com/kata/5b0c0ec907756ffcff00006e/ruby)
1. [Functions of Integers on Cartesian Plane](https://www.codewars.com/kata/559e3224324a2b6e66000046/ruby)
1. [Gap in Primes](https://www.codewars.com/kata/561e9c843a2ef5a40c0000a4/ruby)
1. [Getting along with Bernoulli's numbers](https://www.codewars.com/kata/5a02cf76c9fc0ee71d0000d5/ruby)
1. [Getting along with Integer Partitions](https://www.codewars.com/kata/55cf3b567fc0e02b0b00000b/ruby)
1. [Going to the cinema](https://www.codewars.com/kata/562f91ff6a8b77dfe900006e/ruby)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c/ruby)
1. [Growth of a Population](https://www.codewars.com/kata/563b662a59afc2b5120000c6/ruby)
1. [Help the bookseller !](https://www.codewars.com/kata/54dc6f5a224c26032800005c/ruby)
1. [Help your granny!](https://www.codewars.com/kata/5536a85b6ed4ee5a78000035/ruby)
1. [Hero's root](https://www.codewars.com/kata/55efecb8680f47654c000095/ruby)
1. [Hidden "Cubic" numbers](https://www.codewars.com/kata/55031bba8cba40ada90011c4/ruby)
1. [Highest number with two prime factors](https://www.codewars.com/kata/55f347cfb44b879e1e00000d/ruby)
1. [How Green Is My Valley?](https://www.codewars.com/kata/56e3cd1d93c3d940e50006a4/ruby)
1. [How Many Numbers? II](https://www.codewars.com/kata/55f5efd21ad2b48895000040/ruby)
1. [How Many Numbers?](https://www.codewars.com/kata/55d8aa568dec9fb9e200004a/ruby)
1. [How Much?](https://www.codewars.com/kata/55b4d87a3766d9873a0000d4/ruby)
1. [I love big nums and I cannot lie](https://www.codewars.com/kata/56121f3312baa28c8500005b/ruby)
1. [Integer triangles](https://www.codewars.com/kata/55db7b239a11ac71d600009d/ruby)
1. [Integers: Recreation One](https://www.codewars.com/kata/55aa075506463dac6600010d/ruby)
1. [Integers: Recreation Two](https://www.codewars.com/kata/55e86e212fce2aae75000060/ruby)
1. [Irreducible Sum of Rationals](https://www.codewars.com/kata/5517fcb0236c8826940003c9/ruby)
1. [Is  my friend cheating?](https://www.codewars.com/kata/5547cc7dcad755e480000004/ruby)
1. [John and Ann sign up for Codewars](https://www.codewars.com/kata/57591ef494aba64d14000526/ruby)
1. [Looking for a benefactor](https://www.codewars.com/kata/569b5cec755dd3534d00000f/ruby)
1. [Lowest product of 4 consecutive numbers](https://www.codewars.com/kata/554e52e7232cdd05650000a0/ruby)
1. [Matching And Substituting](https://www.codewars.com/kata/59de1e2fe50813a046000124/ruby)
1. [Maximum Length Difference](https://www.codewars.com/kata/5663f5305102699bad000056/ruby)
1. [Meeting](https://www.codewars.com/kata/59df2f8f08c6cec835000012/ruby)
1. [Moduli number system](https://www.codewars.com/kata/54db15b003e88a6a480000b9/ruby)
1. [Modulus 11 - Check Digit](https://www.codewars.com/kata/568d1ee43ee6afb3ad00001d/ruby)
1. [Moves in squared strings (I)](https://www.codewars.com/kata/56dbe0e313c2f63be4000b25/ruby)
1. [Moves in squared strings (II)](https://www.codewars.com/kata/56dbe7f113c2f63570000b86/ruby)
1. [Moves in squared strings (III)](https://www.codewars.com/kata/56dbeec613c2f63be4000be6/ruby)
1. [Moves in squared strings (IV)](https://www.codewars.com/kata/56dbf59b0a10feb08c000227/ruby)
1. [Mumbling](https://www.codewars.com/kata/5667e8f4e3f572a8f2000039/ruby)
1. [Numbers and its Reversal Having Same Prime Factors.](https://www.codewars.com/kata/55ea170313b76622b3000014/ruby)
1. [Numbers that are a power  of their  sum of  digits](https://www.codewars.com/kata/55f4e56315a375c1ed000159/ruby)
1. [PI approximation ](https://www.codewars.com/kata/550527b108b86f700000073f/ruby)
1. [Parabolic Arc Length](https://www.codewars.com/kata/562e274ceca15ca6e70000d3/ruby)
1. [Parts of a list](https://www.codewars.com/kata/56f3a1e899b386da78000732/ruby)
1. [Pentabonacci](https://www.codewars.com/kata/55c9172ee4bb15af9000005d/ruby)
1. [Perimeter of squares in a rectangle](https://www.codewars.com/kata/559a28007caad2ac4e000083/ruby)
1. [Phone Directory](https://www.codewars.com/kata/56baeae7022c16dd7400086e/ruby)
1. [Playing on a chessboard](https://www.codewars.com/kata/55ab4f980f2d576c070000f4/ruby)
1. [Playing with digits](https://www.codewars.com/kata/5552101f47fc5178b1000050/ruby)
1. [Playing with passphrases](https://www.codewars.com/kata/559536379512a64472000053/ruby)
1. [Positions Average](https://www.codewars.com/kata/59f4a0acbee84576800000af/ruby)
1. [Primes in numbers](https://www.codewars.com/kata/54d512e62a5e54c96200019e/ruby)
1. [Printer Errors](https://www.codewars.com/kata/56541980fa08ab47a0000040/ruby)
1. [Prize Draw](https://www.codewars.com/kata/5616868c81a0f281e500005c/ruby)
1. [Product of consecutive Fib numbers](https://www.codewars.com/kata/5541f58a944b85ce6d00006a/ruby)
1. [Rainfall](https://www.codewars.com/kata/56a32dd6e4f4748cc3000006/ruby)
1. [Raise Me to The Third Power, Search My Divisors... .....Could You Believe that?](https://www.codewars.com/kata/56060ba7b02b967eb1000013/ruby)
1. [Ranking NBA teams](https://www.codewars.com/kata/5a420163b6cfd7cde5000077/ruby)
1. [Reach Me and Sum my Digits](https://www.codewars.com/kata/55ffb44050558fdb200000a4/ruby)
1. [Rectangle into Squares](https://www.codewars.com/kata/55466989aeecab5aac00003e/ruby)
1. [Reducing by steps](https://www.codewars.com/kata/56efab15740d301ab40002ee/ruby)
1. [Reverse or rotate?](https://www.codewars.com/kata/56b5afb4ed1f6d5fb0000991/ruby)
1. [Reversing Fun](https://www.codewars.com/kata/566efcfbf521a3cfd2000056/ruby)
1. [Rotate for a Max](https://www.codewars.com/kata/56a4872cbb65f3a610000026/ruby)
1. [Salesman's Travel](https://www.codewars.com/kata/56af1a20509ce5b9b000001e/ruby)
1. [Scaling Squared Strings](https://www.codewars.com/kata/56ed20a2c4e5d69155000301/ruby)
1. [Second Variation on Caesar Cipher](https://www.codewars.com/kata/55084d3898b323f0aa000546/ruby)
1. [Simpson's Rule - Approximate Integration](https://www.codewars.com/kata/565abd876ed46506d600000d/ruby)
1. [Speed Control](https://www.codewars.com/kata/56484848ba95170a8000004d/ruby)
1. [Squeaky Window](https://www.codewars.com/kata/55f8b5b09ec923860200000f/ruby)
1. [Statistics for an Athletic Association](https://www.codewars.com/kata/55b3425df71c1201a800009c/ruby)
1. [Steps in Primes](https://www.codewars.com/kata/5613d06cee1e7da6d5000055/ruby)
1. [Steps in k-primes](https://www.codewars.com/kata/5a48948e145c46820b00002f/ruby)
1. [Strings Mix](https://www.codewars.com/kata/5629db57620258aa9d000014/ruby)
1. [Sum by Factors](https://www.codewars.com/kata/54d496788776e49e6b00052f/ruby)
1. [Tank Truck](https://www.codewars.com/kata/55f3da49e83ca1ddae0000ad/ruby)
1. [Target Date](https://www.codewars.com/kata/569218bc919ccba77000000b/ruby)
1. [The Walker](https://www.codewars.com/kata/5b40b666dfb4291ad9000049/ruby)
1. [Tortoise racing](https://www.codewars.com/kata/55e2adece53b4cdcb900006c/ruby)
1. [Twice linear](https://www.codewars.com/kata/5672682212c8ecf83e000050/ruby)
1. [Two to One](https://www.codewars.com/kata/5656b6906de340bd1b0000ac/ruby)
1. [Vasya and Plates](https://www.codewars.com/kata/55807d36933247feff00002f/ruby)
1. [Vasya and Stairs](https://www.codewars.com/kata/55251c0d2142d7b4ab000aef/ruby)
1. [Vasya and System of Equations](https://www.codewars.com/kata/556eed2836b302917b0000a3/ruby)
1. [Weight for weight](https://www.codewars.com/kata/55c6126177c9441a570000cc/ruby)
1. [Weird prime generator](https://www.codewars.com/kata/562b384167350ac93b00010c/ruby)
1. [What's a Perfect Power  anyway?](https://www.codewars.com/kata/54d4c8b08776e4ad92000835/ruby)
1. [When Sigma1 Function Has Equals Values For an Integer and Its Reversed One](https://www.codewars.com/kata/5619dbc22e69620e5a000010/ruby)
1. [Which are  in?](https://www.codewars.com/kata/550554fd08b86f84fe000a58/ruby)
1. [Which x for that sum?](https://www.codewars.com/kata/5b1cd19fcd206af728000056/ruby)
1. [Wilson primes](https://www.codewars.com/kata/55dc4520094bbaf50e0000cb/ruby)
1. [k-Primes](https://www.codewars.com/kata/5726f813c8dcebf5ed000a6b/ruby)
1. [nPascal](https://www.codewars.com/kata/567b3f226275b18f98000069/ruby)
1. [up AND down](https://www.codewars.com/kata/56cac350145912e68b0006f0/ruby)

### myjinxin2015


1. [Chess Fun #4: Bishop Diagonal](https://www.codewars.com/kata/5897e394fcc4b9c310000051/ruby)
1. [Chess Fun #5: Whose Turn?](https://www.codewars.com/kata/5897e572948beb7858000089/ruby)
1. [Chess Fun #6: Chess Bishop Dream](https://www.codewars.com/kata/5897ea323387497f460001a0/ruby)
1. [Chess Fun #7: Chess Triangle](https://www.codewars.com/kata/5897eebff3d21495a70000df/ruby)
1. [Pattern 01: Merry Christmas (sometimes little bit out of time;-))](https://www.codewars.com/kata/56c30eaef85696bf35000ccf/ruby)
1. [Simple Fun #106: Is Thue Morse?](https://www.codewars.com/kata/589a9792ea93aae1bf00001c/ruby)
1. [Simple Fun #107: Company Bot Strategy](https://www.codewars.com/kata/589a9aadc4e27877cb000027/ruby)
1. [Simple Fun #109: Segment Cover](https://www.codewars.com/kata/589ac16a0cccbff11d000115/ruby)
1. [Simple Fun #110: Array Operations](https://www.codewars.com/kata/589aca25fef1a81a10000057/ruby)
1. [Simple Fun #111: Reverse Brackets](https://www.codewars.com/kata/589ace5eeef39faf49000061/ruby)
1. [Simple Fun #120: Range Collapse Representation](https://www.codewars.com/kata/589d6bc33b368ea992000035/ruby)
1. [Simple Fun #122: String Constructing](https://www.codewars.com/kata/58a3a735cebc0630830000c0/ruby)
1. [Simple Fun #124: Lamps](https://www.codewars.com/kata/58a3c1f12f949e21b300005c/ruby)
1. [Simple Fun #125: Array Equalization](https://www.codewars.com/kata/58a3c836623e8c72eb000188/ruby)
1. [Simple Fun #126: Decrypt Number](https://www.codewars.com/kata/58a3cb34623e8c119d0000d5/ruby)
1. [Simple Fun #128: Doubly Not Less](https://www.codewars.com/kata/58a3ea0a8bdda5093800000e/ruby)
1. [Simple Fun #130: Robot Walk](https://www.codewars.com/kata/58a64b48586e9828df000109/ruby)
1. [Simple Fun #131: Learn Charitable Game](https://www.codewars.com/kata/58a651ff27f95429f80000d0/ruby)
1. [Simple Fun #132: Number Of Carries](https://www.codewars.com/kata/58a6568827f9546931000027/ruby)
1. [Simple Fun #133: Six Column Encryption](https://www.codewars.com/kata/58a65945fd7051d5e1000041/ruby)
1. [Simple Fun #134: Fix Progression](https://www.codewars.com/kata/58a65c82586e98266200005b/ruby)
1. [Simple Fun #135: Missing Alphabets](https://www.codewars.com/kata/58a664bb586e986c940001d5/ruby)
1. [Simple Fun #136: Missing Values](https://www.codewars.com/kata/58a66c208b88b2de660000c3/ruby)
1. [Simple Fun #137: S2N](https://www.codewars.com/kata/58a6742c14b042a042000038/ruby)
1. [Simple Fun #138: Similarity](https://www.codewars.com/kata/58a6841442fd72aeb4000080/ruby)
1. [Simple Fun #13: Magical Well](https://www.codewars.com/kata/588463cae61257e44600006d/ruby)
1. [Simple Fun #140: Circle Slash](https://www.codewars.com/kata/58a6ac309b5762b7aa000030/ruby)
1. [Simple Fun #141: Hamming Distance](https://www.codewars.com/kata/58a6af7e8c08b1e9c40001c1/ruby)
1. [Simple Fun #142: Mobius function](https://www.codewars.com/kata/58aa5d32c9eb04d90b000107/ruby)
1. [Simple Fun #143: Is Survivor Number?](https://www.codewars.com/kata/58aa6141c9eb047fec000133/ruby)
1. [Simple Fun #144: Distinct Digit Year](https://www.codewars.com/kata/58aa68605aab54a26c0001a6/ruby)
1. [Simple Fun #147: Find The Missing Tree](https://www.codewars.com/kata/58aa8698ae929e1c830001c7/ruby)
1. [Simple Fun #148: Exchange Sort](https://www.codewars.com/kata/58aa8b0538cf2eced5000115/ruby)
1. [Simple Fun #14: Line Up](https://www.codewars.com/kata/5884658d02accbd0a7000039/ruby)
1. [Simple Fun #150: Robot Transfer](https://www.codewars.com/kata/58aaa3ca821a767300000017/ruby)
1. [Simple Fun #151: Rocks](https://www.codewars.com/kata/58acf6c20b3b251d6d00002d/ruby)
1. [Simple Fun #154: Zero And One](https://www.codewars.com/kata/58ad09d6154165a1c80000d1/ruby)
1. [Simple Fun #156: Rotate Paper By 180 Degrees](https://www.codewars.com/kata/58ad230ce0201e17080001c5/ruby)
1. [Simple Fun #157: Counting Triangles](https://www.codewars.com/kata/58ad29bc4b852b14a4000050/ruby)
1. [Simple Fun #158: Not So Random](https://www.codewars.com/kata/58ad2e9c0e3c08126000003f/ruby)
1. [Simple Fun #161: Replace Dashes As One](https://www.codewars.com/kata/58af9f7320a9ecedb30000f1/ruby)
1. [Simple Fun #162: Pair Wise](https://www.codewars.com/kata/58afa8185eb02ea2a7000094/ruby)
1. [Simple Fun #167: Spreadsheet](https://www.codewars.com/kata/58b38f24c723bf6b660000d8/ruby)
1. [Simple Fun #169: Press Button](https://www.codewars.com/kata/58b3bb9347117f4aa7000096/ruby)
1. [Simple Fun #16: Apple Boxes](https://www.codewars.com/kata/58846b46f4456a8919000025/ruby)
1. [Simple Fun #171: Get Candy Position](https://www.codewars.com/kata/58b626ee2da07adf3e00009c/ruby)
1. [Simple Fun #175: Same Encryption](https://www.codewars.com/kata/58b6c403a38abaaf6c00006b/ruby)
1. [Simple Fun #179: Fraction](https://www.codewars.com/kata/58b8db810f40ea7788000126/ruby)
1. [Simple Fun #17: Rounders](https://www.codewars.com/kata/58846d50f54f021d90000012/ruby)
1. [Simple Fun #181: Rounding](https://www.codewars.com/kata/58bccdf56f25ff6b6d00002f/ruby)
1. [Simple Fun #182: Happy "g"](https://www.codewars.com/kata/58bcd27b7288983803000002/ruby)
1. [Simple Fun #183: Direction In Grid](https://www.codewars.com/kata/58bcd7f2f6d3b11fce000025/ruby)
1. [Simple Fun #184: LCM from m to n](https://www.codewars.com/kata/58bcdc65f6d3b11fce000045/ruby)
1. [Simple Fun #186: Duplicate Phone Numbers](https://www.codewars.com/kata/58bf67eb68d8469e3c000041/ruby)
1. [Simple Fun #187: Does Fred Need A Houseboat?](https://www.codewars.com/kata/58bf72b02d1c7c18d9000127/ruby)
1. [Simple Fun #188: Slogans](https://www.codewars.com/kata/58bf79fdc8bd4432d6000029/ruby)
1. [Simple Fun #189: Plant Doubling](https://www.codewars.com/kata/58bf97cde4a5edfd4f00008d/ruby)
1. [Simple Fun #18: Candles](https://www.codewars.com/kata/5884731139a9b4b7a8000002/ruby)
1. [Simple Fun #191: Sum Of Regular Numbers](https://www.codewars.com/kata/58c20c8d61aefc518f0000fd/ruby)
1. [Simple Fun #192: Three Details](https://www.codewars.com/kata/58c212c6f130b7c4660000a5/ruby)
1. [Simple Fun #193: Moment Of Time In Space](https://www.codewars.com/kata/58c2158ec7df54a39d00015c/ruby)
1. [Simple Fun #194: Binary String](https://www.codewars.com/kata/58c218efd8d3cad11c0000ef/ruby)
1. [Simple Fun #199: Pass The Bill](https://www.codewars.com/kata/58c8a6daa7f31a623200016a/ruby)
1. [Simple Fun #19: Count Black Cells](https://www.codewars.com/kata/588475d575431d0a0e000023/ruby)
1. [Simple Fun #201: Cards And Pero](https://www.codewars.com/kata/58fd4bbe017b2ed4e700001b/ruby)
1. [Simple Fun #202: Min And Max](https://www.codewars.com/kata/58fd52b59a9f65c398000096/ruby)
1. [Simple Fun #203: Strange Coach](https://www.codewars.com/kata/58fd91af13b0012e8e000010/ruby)
1. [Simple Fun #204: Smallest Integer](https://www.codewars.com/kata/58fd96a59a9f65c2e900008d/ruby)
1. [Simple Fun #205: Split Exp](https://www.codewars.com/kata/58fd9f6213b00172ce0000c9/ruby)
1. [Simple Fun #20: First Reverse Try](https://www.codewars.com/kata/5886c6b2f3b6ae33dd0000be/ruby)
1. [Simple Fun #21: Number Of Clans](https://www.codewars.com/kata/5886cab0a95e17e61600009d/ruby)
1. [Simple Fun #22: Is Smooth?](https://www.codewars.com/kata/5886d35d4703f125a6000008/ruby)
1. [Simple Fun #23: Square Digits Sequence](https://www.codewars.com/kata/5886d65e427c27afeb0000c1/ruby)
1. [Simple Fun #24: Pages Numbering with Ink](https://www.codewars.com/kata/5886da134703f125a6000033/ruby)
1. [Simple Fun #25: Comfortable Numbers](https://www.codewars.com/kata/5886dbc685d5788715000071/ruby)
1. [Simple Fun #26: Weak Numbers](https://www.codewars.com/kata/5886dea04703f1712d000051/ruby)
1. [Simple Fun #28: Html End Tag By Start Tag](https://www.codewars.com/kata/5886f3713a111b620f0000dc/ruby)
1. [Simple Fun #35:  Different Squares](https://www.codewars.com/kata/588805ca44c7e8c3a100013c/ruby)
1. [Simple Fun #36:  Most Frequent Digit Sum](https://www.codewars.com/kata/588809279ab1e0e17700002e/ruby)
1. [Simple Fun #38:  House Of Cats](https://www.codewars.com/kata/588810c99fb63e49e1000606/ruby)
1. [Simple Fun #39:  Switch Lights](https://www.codewars.com/kata/5888145122fe8620950000f0/ruby)
1. [Simple Fun #40:  Timed Reading](https://www.codewars.com/kata/588817db5fb13af14a000020/ruby)
1. [Simple Fun #41:  Elections Winners](https://www.codewars.com/kata/58881b859ab1e053240000cc/ruby)
1. [Simple Fun #43: Ada Number](https://www.codewars.com/kata/58882bdb5edef0343400002a/ruby)
1. [Simple Fun #46: Cipher26](https://www.codewars.com/kata/588847702ffea657ba00001b/ruby)
1. [Simple Fun #47: Stolen Lunch](https://www.codewars.com/kata/58884a65f06a3d3bef000049/ruby)
1. [Simple Fun #49: Decipher](https://www.codewars.com/kata/5888514674b58e929a000036/ruby)
1. [Simple Fun #4: Phone Call](https://www.codewars.com/kata/588425ee4e8efb583d000088/ruby)
1. [Simple Fun #50: Array Conversion](https://www.codewars.com/kata/588854201361435f5e0000bd/ruby)
1. [Simple Fun #51: Array Previous Less](https://www.codewars.com/kata/588856a82ffea640c80000cc/ruby)
1. [Simple Fun #53: Combs](https://www.codewars.com/kata/58898b50b832f8046a0000ec/ruby)
1. [Simple Fun #54: Strings Crossover](https://www.codewars.com/kata/5889902f53ad4a227100003f/ruby)
1. [Simple Fun #55: Cyclic String](https://www.codewars.com/kata/58899594b832f80348000122/ruby)
1. [Simple Fun #56: Beautiful Text](https://www.codewars.com/kata/58899b0c97630e0b70000089/ruby)
1. [Simple Fun #58: Volleyball Positions](https://www.codewars.com/kata/5889f08eb71a7dcee600006c/ruby)
1. [Simple Fun #62: Draw Rectangle](https://www.codewars.com/kata/5889ae4f7af7f99a9a000019/ruby)
1. [Simple Fun #63: Shape Area](https://www.codewars.com/kata/5893e0c41a88085c330000a0/ruby)
1. [Simple Fun #65: Matrix Elements Sum](https://www.codewars.com/kata/5893eb36779ce5faab0000da/ruby)
1. [Simple Fun #66: Obtain Max Number](https://www.codewars.com/kata/5893f03c779ce5faab0000f6/ruby)
1. [Simple Fun #67: Array Change](https://www.codewars.com/kata/5893f43b779ce54da4000124/ruby)
1. [Simple Fun #68: Palindrome Rearranging](https://www.codewars.com/kata/5893fa478a8a23ef82000031/ruby)
1. [Simple Fun #6: Is Infinite Process?](https://www.codewars.com/kata/588431bb76933b84520000d3/ruby)
1. [Simple Fun #72: Absolute Values Sum Minimization](https://www.codewars.com/kata/589414918afa367b4800015c/ruby)
1. [Simple Fun #75: Digit Degree](https://www.codewars.com/kata/589422431a88082ea600002a/ruby)
1. [Simple Fun #78: Build Palindrome](https://www.codewars.com/kata/58942f9175f2c78f4b000108/ruby)
1. [T.T.T.#4: Key of door](https://www.codewars.com/kata/57530135aeb792ba42000620/ruby)

### jhoffner

1. [ASCII85 Encoding & Decoding](https://www.codewars.com/kata/5277dc3ff4bfbd9a36000c1c/ruby)
1. [Ackermann Function ](https://www.codewars.com/kata/53ad69892a27079b34000bd9/ruby)
1. [Alphabetize a list by the nth character ](https://www.codewars.com/kata/54eea36b7f914221eb000e2f/ruby)
1. [Array Helpers](https://www.codewars.com/kata/525d50d2037b7acd6e000534/ruby)
1. [Autocomplete! Yay!](https://www.codewars.com/kata/5389864ec72ce03383000484/ruby)
1. [Basic Training: Add item to an Array](https://www.codewars.com/kata/511f0fe64ae8683297000001/ruby)
1. [Break camelCase](https://www.codewars.com/kata/5208f99aee097e6552000148/ruby)
1. [Building Strings From a Hash](https://www.codewars.com/kata/51c7d8268a35b6b8b40002f2/ruby)
1. [Character Concatenation](https://www.codewars.com/kata/55147ff29cd40b43c600058b/ruby)
1. [Character frequency](https://www.codewars.com/kata/53e895e28f9e66a56900011a/ruby)
1. [Circularly Sorted Array](https://www.codewars.com/kata/544975fc18f47481ba00107b/ruby)
1. [Codewars style ranking system](https://www.codewars.com/kata/51fda2d95d6efda45e00004e/ruby)
1. [Collatz](https://www.codewars.com/kata/5286b2e162056fd0cb000c20/ruby)
1. [Convert string to camel case](https://www.codewars.com/kata/517abf86da9663f1d2000003/ruby)
1. [Decode the Morse code ](https://www.codewars.com/kata/54b724efac3d5402db00065e/ruby)
1. [Decode the Morse code, advanced](https://www.codewars.com/kata/54b72c16cd7f5154e9000457/ruby)
1. [Dice Rolling](https://www.codewars.com/kata/54809175ab03a2cecb000ae4/ruby)
1. [Did you mean ...?](https://www.codewars.com/kata/5259510fc76e59579e0009d4/ruby)
1. [Does array x contain all values within array  y?](https://www.codewars.com/kata/5143cc9694a24abcd2000001/ruby)
1. [Dragon's Curve](https://www.codewars.com/kata/53ad7224454985e4e8000eaa/ruby)
1. [Dubstep](https://www.codewars.com/kata/551dc350bf4e526099000ae5/ruby)
1. [Elapsed Seconds](https://www.codewars.com/kata/517b25a48557c200b800000c/ruby)
1. [Extract the IDs from the data set](https://www.codewars.com/kata/5158bfce931c51b69b000001/ruby)
1. [Factorial Factory](https://www.codewars.com/kata/528e95af53dcdb40b5000171/ruby)
1. [Find twins](https://www.codewars.com/kata/5834315e06f227a6ac000099/ruby)
1. [Float Precision](https://www.codewars.com/kata/5143d157ceb46d6a61000001/ruby)
1. [Get key/value pairs as arrays](https://www.codewars.com/kata/515dfd2f1db09667a0000003/ruby)
1. [Grab CSV Columns](https://www.codewars.com/kata/5276c0f3f4bfbd5aae0001ad/ruby)
1. [Human readable duration format](https://www.codewars.com/kata/52742f58faf5485cae000b9a/ruby)
1. [Integer with the longest Collatz sequence](https://www.codewars.com/kata/57acc8c3e298a7ae4e0007e3/ruby)
1. [Is that a real phone number?  (British version)](https://www.codewars.com/kata/581a52d305fe7756720002eb/ruby)
1. [Length of the line segment](https://www.codewars.com/kata/55f1786c296de4952f000014/ruby)
1. [Linear Regression of Y on X](https://www.codewars.com/kata/5515395b9cd40b2c3e00116c/ruby)
1. [Linked Lists - Get Nth Node](https://www.codewars.com/kata/55befc42bfe4d13ab1000007/ruby)
1. [Logical Disjunctions](https://www.codewars.com/kata/55b019265ff4eeef8c000039/ruby)
1. [Mr. Freeze](https://www.codewars.com/kata/514a3996d22ce03198000003/ruby)
1. [Multiples of 3 and 5 redux](https://www.codewars.com/kata/54bb6ee72c4715684d0008f9/ruby)
1. [Multiply characters](https://www.codewars.com/kata/52e9aa89b5acdd26d3000127/ruby)
1. [Nesting Structure Comparison](https://www.codewars.com/kata/520446778469526ec0000001/ruby)
1. [New season, new league](https://www.codewars.com/kata/58de08d376f875dbb40000f1/ruby)
1. [Ninja vs Samurai: Strike](https://www.codewars.com/kata/517b0f33cd023d848d000001/ruby)
1. [Number toString](https://www.codewars.com/kata/53934feec44762736c00044b/ruby)
1. [PaginationHelper](https://www.codewars.com/kata/515bb423de843ea99400000a/ruby)
1. [PatternCraft - State](https://www.codewars.com/kata/5682e72eb7354b2f39000021/ruby)
1. [Person Class Bug](https://www.codewars.com/kata/513f887e484edf3eb3000001/ruby)
1. [Pick peaks](https://www.codewars.com/kata/5279f6fe5ab7f447890006a7/ruby)
1. [Plural](https://www.codewars.com/kata/52ceafd1f235ce81aa00073a/ruby)
1. [Populate hash with array keys and default value](https://www.codewars.com/kata/51c38e14ea1c97ffaf000003/ruby)
1. [RGB To Hex Conversion](https://www.codewars.com/kata/513e08acc600c94f01000001/ruby)
1. [Range Extraction](https://www.codewars.com/kata/51ba717bb08c1cd60f00002f/ruby)
1. [Refactored Greeting](https://www.codewars.com/kata/5121303128ef4b495f000001/ruby)
1. [Retrieve array value by index with default](https://www.codewars.com/kata/515ceaebcc1dde8870000001/ruby)
1. [Return substring instance count](https://www.codewars.com/kata/5168b125faced29f66000005/ruby)
1. [Roman Numerals Decoder](https://www.codewars.com/kata/51b6249c4612257ac0000005/ruby)
1. [Roman Numerals Encoder](https://www.codewars.com/kata/51b62bf6a9c58071c600001b/ruby)
1. [Roman Numerals Helper](https://www.codewars.com/kata/51b66044bce5799a7f000003/ruby)
1. [Ruby Array invoke instance method](https://www.codewars.com/kata/511fdb8755fe570889000005/ruby)
1. [Ruby Enumerator Methods - Part 1](https://www.codewars.com/kata/5143b3d15c6bf6448d00005d/ruby)
1. [Same Birthday Probability](https://www.codewars.com/kata/5419cf8939c5ef0d50000ef2/ruby)
1. [Scoring Tests](https://www.codewars.com/kata/55d2aee99f30dbbf8b000001/ruby)
1. [Sequences and Series](https://www.codewars.com/kata/5254bd1357d59fbbe90001ec/ruby)
1. [Simple Interactive Interpreter](https://www.codewars.com/kata/52ffcfa4aff455b3c2000750/ruby)
1. [Simple elevator](https://www.codewars.com/kata/52ed326b8df6540e06000029/ruby)
1. [Simpler Interactive Interpreter](https://www.codewars.com/kata/53005a7b26d12be55c000243/ruby)
1. [Sorted hashes](https://www.codewars.com/kata/51f9543d293a10a7a700004f/ruby)
1. [Split Strings](https://www.codewars.com/kata/515de9ae9dcfc28eb6000001/ruby)
1. [Squares sequence](https://www.codewars.com/kata/5546180ca783b6d2d5000062/ruby)
1. [String ends with?](https://www.codewars.com/kata/51f2d1cafc9c0f745c00037d/ruby)
1. [String incrementer](https://www.codewars.com/kata/54a91a4883a7de5d7800009c/ruby)
1. [Strip Comments](https://www.codewars.com/kata/51c8e37cee245da6b40000bd/ruby)
1. [Temperature converter](https://www.codewars.com/kata/54ce9497975ca65e1a0008c6/ruby)
1. [The Enigma Machine - Part 1: The Plugboard](https://www.codewars.com/kata/5523b97ac8f5025c45000900/ruby)
1. [The Shell Game](https://www.codewars.com/kata/546a3fea8a3502302a000cd2/ruby)
1. [The builder of things](https://www.codewars.com/kata/5571d9fc11526780a000011a/ruby)
1. [Thinkful - String Drills: Poem formatter](https://www.codewars.com/kata/585af8f645376cda59000200/ruby)
1. [This is odd](https://www.codewars.com/kata/554003323fd6af1c4200004e/ruby)
1. [Transposing a song](https://www.codewars.com/kata/55b6a3a3c776ce185c000021/ruby)
1. [Typer.js](https://www.codewars.com/kata/541a077539c5ef3fd8001133/ruby)
1. [Union of Intervals](https://www.codewars.com/kata/5495bfa82eced2146100002f/ruby)

### raulbc777

> Can be updated by `s/it .+\n\s+(.+)\s+end/\1/`
>
> Removes `it` when there's a single line in between. Some tests have more than one line inside a nested `it`.

1. [#10 Matrices: Creating Hankel Matrices ](https://www.codewars.com/kata/5a48c7e1e626c56fb7000092/ruby)
1. [#4 Matrices: Process for a Square Matrix](https://www.codewars.com/kata/58fef91f184b6dcc07000179/ruby)
1. [#8 Matrices: Up and Down Sorting For Each Column](https://www.codewars.com/kata/590b8d5cee471472f40000aa/ruby)
1. [Abundant Numbers](https://www.codewars.com/kata/57f3996fa05a235d49000574/ruby)
1. [Allergy to Palindromes.](https://www.codewars.com/kata/5b33452ab6989d2407000100/ruby)
1. [Almost Isosceles Integer Triangles  With Their Angles  With Asymptotic Tendency](https://www.codewars.com/kata/5be4d000825f24623a0001e8/ruby)
1. [Approximate  Fractions](https://www.codewars.com/kata/56797325703d8b34a4000014/ruby)
1. [Are you Geometric or Arithmetic? No, I´m both of them.](https://www.codewars.com/kata/58a5a575b6c660adca0000a7/ruby)
1. [Avoid trillion years of calculations !!](https://www.codewars.com/kata/5b1027fe5b07a105f4000092/ruby)
1. [Begin your day with a challenge, but an easy one.](https://www.codewars.com/kata/5873b2010565844b9100026d/ruby)
1. [Building Chains Using  the Arithmetic Derivative of a Number](https://www.codewars.com/kata/572ced1822719279fa0005ea/ruby)
1. [Building a Sequence Cocatenating Digits with a Given Order.](https://www.codewars.com/kata/5717924a1c2734e78f000430/ruby)
1. [Check a Curious Divisibility. (Brute force version)](https://www.codewars.com/kata/5681e4ff81ba1b0cdb000031/ruby)
1. [Composed Integers Having Prime Factors Only Once](https://www.codewars.com/kata/562b2ef267350ad163000106/ruby)
1. [Equivalent Dice](https://www.codewars.com/kata/5b26047b9e40b9f4ec00002b/ruby)
1. [Estimating Amounts of Subsets](https://www.codewars.com/kata/584703d76f6cf6ffc6000275/ruby)
1. [Find All the Possible Numbers Multiple of 3 with the Digits of a Positive Integer.](https://www.codewars.com/kata/5828b9455421a4a4e8000007/ruby)
1. [Find a Bunch of Common Elements of Two Lists in a Certain Range](https://www.codewars.com/kata/58161c5ac7e37d17fc00002f/ruby)
1. [Find the Most Probable Sum Value or Values, in Rolling N-dice of n Sides](https://www.codewars.com/kata/56fb9da2fca8b9d7de00083f/ruby)
1. [Find the Partition with Maximum Product Value](https://www.codewars.com/kata/5716a4c2794d305f4900156b/ruby)
1. [Following Sierpinski's Footprints](https://www.codewars.com/kata/5be0af91621daf08e1000185/ruby)
1. [Generate  Numbers From Digits #2](https://www.codewars.com/kata/584e936ae82520a397000027/ruby)
1. [Generating Numbers  From Digits #1](https://www.codewars.com/kata/584d05422609c8890f0000be/ruby)
1. [Help  Mrs Jefferson](https://www.codewars.com/kata/59321f29a010d5aa80000066/ruby)
1. [Identical Elements](https://www.codewars.com/kata/583ebb9328a0c034490001ba/ruby)
1. [Identifying Top Users  and their Corresponding Purchases On a Website](https://www.codewars.com/kata/5838b5eb1adeb6b7220000f5/ruby)
1. [Lorraine Wants to Win the TV Contest](https://www.codewars.com/kata/562dbaf65d4ab6685c0000ed/ruby)
1. [Map and  Filter to Get a Special Sequence of Integers](https://www.codewars.com/kata/58224b5334c53a4294000b5a/ruby)
1. [Multiples By Permutations II](https://www.codewars.com/kata/5ba178be875de960a6000187/ruby)
1. [N-Dimensional Vector Magnitude](https://www.codewars.com/kata/5806c2f897dba05dd900004c/ruby)
1. [Non Decomposable Primes as Sums of Perfect Squares](https://www.codewars.com/kata/561c34b31dbb1b11640000de/ruby)
1. [Odd-Even String Sort](https://www.padovcodewars.com/kata/580755730b5a77650500010c/ruby)
1. [Pandigital Powers](https://www.codewars.com/kata/572a0fd8984419070e000491/ruby)
1. [Possible Triangles Formed with Available Iron Rods](https://www.codewars.com/kata/57fed94368d4775c320000c2/ruby)
1. [Prime Sextuplets](https://www.codewars.com/kata/57bf7fae3b3164dcac000352/ruby)
1. [Primes in the Last Digits of Huge Numbers](https://www.codewars.com/kata/55e61967663140aafb0001d6/ruby)
1. [Primes with Even Digits](https://www.codewars.com/kata/582dcda401f9ccb4f0000025/ruby)
1. [Rearrangement of Numbers to Have The Minimum  Divisible by a Given Factor](https://www.codewars.com/kata/569e8353166da6908500003d/ruby)
1. [Reduce My Fraction](https://www.codewars.com/kata/576400f2f716ca816d001614/ruby)
1. [Remove a Specific Element of an Array](https://www.codewars.com/kata/581bb3c1c221fb8e790001ef/ruby)
1. [Required Data I](https://www.codewars.com/kata/55f95dbb350b7b1239000030/ruby)
1. [Score From Permutations Of Combinations of an Integer](https://www.codewars.com/kata/5676ffaa8da527f234000025/ruby)
1. [Sequence of Power Digits Sum](https://www.codewars.com/kata/572f32ed3bd44719f8000a54/ruby)
1. [Simultaneous Equations - Three Variables](https://www.codewars.com/kata/59280c056d6c5a74ca000149/ruby)
1. [Sorting Arrays by the Amount of Perfect Squares that Each Element May Generate](https://www.codewars.com/kata/582fdcc039f654905400001e/ruby)
1. [Sorting on planet Twisted-3-7](https://www.codewars.com/kata/58068479c27998b11900056e/ruby)
1. [Special Scores For Words](https://www.codewars.com/kata/563c9f8073ccb1464d0000ae/ruby)
1. [Square and Cube of a Number Become Prime When Reversed](https://www.codewars.com/kata/5644a69f7849c9c097000073/ruby)
1. [The Primes as a Result of the Longest Consecutive Sum  I ](https://www.codewars.com/kata/56e93159f6c72164b700062b/ruby)
1. [The Sum and The Rest of Certain Pairs of Numbers have to be Perfect Squares (more Challenging)](https://www.codewars.com/kata/57aaaada72292d3b8f0001b4/ruby)
1. [Total Sums of Coefficients of a Binomial Raised to the Nth-Power](https://www.codewars.com/kata/584a6d9d7d22f8fa09000094/ruby)
1. [Tracking Hits for Different Sum Values  for Different Kinds of Dice](https://www.codewars.com/kata/56f852635d7c12fb610013d7/ruby)
1. [Triangle of Multiples (Easy One)](https://www.codewars.com/kata/58ecc0a8342ee5e920000115/ruby)
1. [Vowel one](https://www.codewars.com/kata/580751a40b5a777a200000a1/ruby)
1. [Word Challenges at School](https://www.codewars.com/kata/580be55ca671827cfd000043/ruby)
1. [Working With Coloured Numbers II](https://www.codewars.com/kata/57fb33039610ce3b490000f9/ruby)
1. [Working With Coloured Numbers](https://www.codewars.com/kata/57f891255cae44b2e10000c5/ruby)
1. [Working with Dictionaries](https://www.codewars.com/kata/5639302a802494696d000077/ruby)

### adrian.eyre

1. [Adding words - Part II](https://www.codewars.com/kata/592eccf7d6a5403edf000aa1/ruby)
1. [Adding words - Part I](https://www.codewars.com/kata/592eaf848c91f248ca000012/ruby)
1. [Alien Accent](https://www.codewars.com/kata/5874657211d7d6176a00012f/ruby)
1. [Am I safe to drive?](https://www.codewars.com/kata/58ce88427e6c3f41c2000087/ruby)
1. [Andy's coffee addiction ](https://www.codewars.com/kata/58dd55d23f371190f30000a0/ruby)
1. [Battle of the characters (Easy)](https://www.codewars.com/kata/595519279be6c575b5000016/ruby)
1. [Battle ships: Sunk damaged or not touched?](https://www.codewars.com/kata/58d06bfbc43d20767e000074/ruby)
1. [Beginner friendly: Lowercase letters](https://www.codewars.com/kata/58aacf3e048560c705000799/ruby)
1. [Beginner friendly: remove the letter o](https://www.codewars.com/kata/58d3dd53b0fe8c9ac10000b3/ruby)
1. [Bowling Pins](https://www.codewars.com/kata/585cf93f6ad5e0d9bf000010/ruby)
1. [Car Park Escape](https://www.codewars.com/kata/591eab1d192fe0435e000014/ruby)
1. [Case Reversal of Consecutive Duplicates](https://www.codewars.com/kata/577c2d68311a24132a0002a5/ruby)
1. [Connect 4](https://www.codewars.com/kata/586c0909c1923fdb89002031/ruby)
1. [Count number of zeros from 1 to N](https://www.codewars.com/kata/557cffec8c3e8e55cc00010f/ruby)
1. [Digital cypher vol 2](https://www.codewars.com/kata/592edfda5be407b9640000b2/ruby)
1. [Digital cypher](https://www.codewars.com/kata/592e830e043b99888600002d/ruby)
1. [Driving Licence](https://www.codewars.com/kata/586a1af1c66d18ad81000134/ruby)
1. [Driving School Series #1 ](https://www.codewars.com/kata/58999425006ee3f97c00011f/ruby)
1. [Find Added ](https://www.codewars.com/kata/58de77a2c19f096a5a00013f/ruby)
1. [Find the unique number](https://www.codewars.com/kata/55f81f9aa51f9b72a200002f/ruby)
1. [Free pizza](https://www.codewars.com/kata/595910299197d929a10005ae/ruby)
1. [Fruit Machine](https://www.codewars.com/kata/590adadea658017d90000039/ruby)
1. [GA-DE-RY-PO-LU-KI cypher vol 3 - Missing key](https://www.codewars.com/kata/592bdf59912f2209710000e9/ruby)
1. [Get Zodiac Sign](https://www.codewars.com/kata/5a376259b6cfd77ca000006b/ruby)
1. [Guess Who?](https://www.codewars.com/kata/58b2c5de4cf8b90723000051/ruby)
1. [Guess the Word: Count Matching Letters](https://www.codewars.com/kata/5912ded3f9f87fd271000120/ruby)
1. [Hungry Hippos](https://www.codewars.com/kata/590300eb378a9282ba000095/ruby)
1. [Inspiring Strings](https://www.codewars.com/kata/5939ab6eed348a945f0007b2/ruby)
1. [Jenny the youngest detective](https://www.codewars.com/kata/58b972cae826b960a300003e/ruby)
1. [Lottery machine](https://www.codewars.com/kata/5832db03d5bafb7d96000107/ruby)
1. [Mastermind](https://www.codewars.com/kata/58a848258a6909dd35000003/ruby)
1. [Maze Runner](https://www.codewars.com/kata/58663693b359c4a6560001d6/ruby)
1. [Mexican Wave](https://www.codewars.com/kata/58f5c63f1e26ecda7e000029/ruby)
1. [Mobile Display Keystrokes](https://www.codewars.com/kata/59564a286e595346de000079/ruby)
1. [Nickname Generator](https://www.codewars.com/kata/593b1909e68ff627c9000186/ruby)
1. [No ifs no buts](https://www.codewars.com/kata/592915cc1fad49252f000006/ruby)
1. [Numerical Palindrome #1.5](https://www.codewars.com/kata/58e09234ca6895c7b300008c/ruby)
1. [Numerical Palindrome #1](https://www.codewars.com/kata/58ba6fece3614ba7c200017f/ruby)
1. [Numerical Palindrome #2 ](https://www.codewars.com/kata/58de819eb76cf778fe00005c/ruby)
1. [Numerical Palindrome #3 ](https://www.codewars.com/kata/58df62fe95923f7a7f0000cc/ruby)
1. [Numerical Palindrome #4](https://www.codewars.com/kata/58df8b4d010a9456140000c7/ruby)
1. [Pigs in a Pen](https://www.codewars.com/kata/58fdcc51b4f81a0b1e00003e/ruby)
1. [Plenty of Fish in the Pond](https://www.codewars.com/kata/5904be220881cb68be00007d/ruby)
1. [Scooby Doo Puzzle](https://www.codewars.com/kata/58693bbfd7da144164000d05/ruby)
1. [Series of integers from 0 to n](https://www.codewars.com/kata/5841f4fb673ea2a2ae000111/ruby)
1. [Series of integers from m to n](https://www.codewars.com/kata/5841f680c5c9b092950001ae/ruby)
1. [Smart Traffic Lights](https://www.codewars.com/kata/58587905ed1b4dad6e0000c6/ruby)
1. [Snakes and Ladders](https://www.codewars.com/kata/587136ba2eefcb92a9000027/ruby)
1. [Street Fighter 2 - Character Selection - Part 2](https://www.codewars.com/kata/58583922c1d5b415b00000ff/ruby)
1. [Sum of all the multiples of 3 or 5](https://www.codewars.com/kata/57f36495c0bb25ecf50000e7/ruby)
1. [Ten-Pin Bowling](https://www.codewars.com/kata/5531abe4855bcc8d1f00004c/ruby)
1. [The Hidden Word](https://www.codewars.com/kata/5906a218dfeb0dbb52000005/ruby)
1. [Turn any word into a beef taco](https://www.codewars.com/kata/59414b46d040b7b8f7000021/ruby)
1. [Vending Machine](https://www.codewars.com/kata/586e6d4cb98de09e3800014f/ruby)

### nbeck

1. [2 DNAs sequences, coding for same protein? ](https://www.codewars.com/kata/57cbb9e240e3024aae000b26/ruby)
1. [BASIC: Making Six Toast.](https://www.codewars.com/kata/5834fec22fb0ba7d080000e8/ruby)
1. [Beats by Dr. Dre](https://www.codewars.com/kata/5861753eeec141a13200011d/ruby)
1. [Bumps in the Road](https://www.codewars.com/kata/57ed30dde7728215300005fa/ruby)
1. [Cat and Mouse - Easy Version](https://www.codewars.com/kata/57ee24e17b45eff6d6000164/ruby)
1. [Crazy programmer 01: find  SuperMan](https://www.codewars.com/kata/56d3c1eb3323a88d0a000305/ruby)
1. [Diamonds and Toads](https://www.codewars.com/kata/57fa537f8b0760c7da000407/ruby)
1. [Divide and Conquer](https://www.codewars.com/kata/57eaec5608fed543d6000021/ruby)
1. [Exclamation marks series #11: Replace all vowel to exclamation mark in the sentence](https://www.codewars.com/kata/57fb09ef2b5314a8a90001ed/ruby)
1. [First non-repeating character](https://www.codewars.com/kata/52bc74d4ac05d0945d00054e/ruby)
1. [Gryffindor vs Slytherin Quidditch Game](https://www.codewars.com/kata/5840946ea3d4c78e90000068/ruby)
1. [Holiday VII - Local Talk](https://www.codewars.com/kata/57e92812750fcc051800004d/ruby)
1. [How long will it take the train to reach its final destination?](https://www.codewars.com/kata/58342f14fa17ad4285000307/ruby)
1. [How many times should I go?](https://www.codewars.com/kata/57efcb78e77282f4790003d8/ruby)
1. [How much coffee do you need?](https://www.codewars.com/kata/57de78848a8b8df8f10005b1/ruby)
1. [I guess this is a 7kyu kata #6: Fruit Ninja I](https://www.codewars.com/kata/57d60363a65454701d000e11/ruby)
1. [Kebabize](https://www.codewars.com/kata/57f8ff867a28db569e000c4a/ruby)
1. [Linux history and  `!` command. Series#1  The `!!` command](https://www.codewars.com/kata/58143221f9588e340e00009f/ruby)
1. [Linux history and  `!` command. Series#2  The `!n` command](https://www.codewars.com/kata/5814bf3f3db1ffc0180000d3/ruby)
1. [Linux history and  `!` command. Series#3  The `!-n` command](https://www.codewars.com/kata/5815fd7441e062463d0000f8/ruby)
1. [Linux history and  `!` command. Series#4  The `!string` command](https://www.codewars.com/kata/5818236ae7f457017b00022b/ruby)
1. [Linux history and  `!` command. Series#5  The `!?string` command](https://www.codewars.com/kata/581b29b549b2c0daeb001454/ruby)
1. [Palindromes Here and There](https://www.codewars.com/kata/5838a66eaed8c259df000003/ruby)
1. [Quadruple M](https://www.codewars.com/kata/57e56c416cb50810f300002d/ruby)
1. [Rotate Array (JS)](https://www.codewars.com/kata/54f8b0c7a58bce9db6000dc4/ruby)
1. [Round to nearest 0 or 5](https://www.codewars.com/kata/582f52208278c6be55000067/ruby)
1. [Spacify](https://www.codewars.com/kata/57f8ee485cae443c4d000127/ruby)
1. [Spoonerize Me](https://www.codewars.com/kata/56b8903933dbe5831e000c76/ruby)
1. [String Reversing, Changing case, etc.](https://www.codewars.com/kata/58305403aeb69a460b00019a/ruby)
1. [The Office I - Outed](https://www.codewars.com/kata/57ecf6efc7fe13eb070000e1/ruby)
1. [The Office II - Boredom Score](https://www.codewars.com/kata/57ed4cef7b45ef8774000014/ruby)
1. [Thinkful - String Drills: Hello,  World](https://www.codewars.com/kata/5859d3325a8a0747180000c6/ruby)
1. [Thinkful - String Drills: Quotable](https://www.codewars.com/kata/5859c82bd41fc6207900007a/ruby)
1. [Thinkful - String Drills: Repeater level 2](https://www.codewars.com/kata/585a1f0945376c112a00019a/ruby)
1. [Translate DNA  in 6 frames](https://www.codewars.com/kata/5708ef48fe2d018413000776/ruby)
1. [Unflatten a list (Easy)](https://www.codewars.com/kata/57e2dd0bec7d247e5600013a/ruby)
1. [Unix command line `ls -l`  extract the file type. ](https://www.codewars.com/kata/5822b65bb81f702016000026/ruby)
1. [chmod calculator in octal.](https://www.codewars.com/kata/57f4ccf0ab9a91c3d5000054/ruby)

### NaMe613

1. [Binary sXORe](https://www.codewars.com/kata/56d3e702fc231fdf72001779/ruby)
1. [Binary scORe](https://www.codewars.com/kata/56cafdabc8cfcc3ad4000a2b/ruby)
1. [Building blocks](https://www.codewars.com/kata/55b75fcf67e558d3750000a3/ruby)
1. [Caeser Encryption](https://www.codewars.com/kata/56dc695b2a4504b95000004e/ruby)
1. [Consecutive Digit Constraints](https://www.codewars.com/kata/5700f27ec15557962000058c/ruby)
1. [Counting in the  Amazon](https://www.codewars.com/kata/55b95c76e08bd5eef100001e/ruby)
1. [Cut me in Pieces but in The Way I Like](https://www.codewars.com/kata/55fbb7063097cf0b6b000032/ruby)
1. [Decompose a number](https://www.codewars.com/kata/55ec80d40d5de30631000025/ruby)
1. [Find Numbers with Same Amount of Divisors](https://www.codewars.com/kata/55f1614853ddee8bd4000014/ruby)
1. [Find the smallest  power higher than a given a value](https://www.codewars.com/kata/56ba65c6a15703ac7e002075/ruby)
1. [Fractions of a currency' smallest value](https://www.codewars.com/kata/55c4a2a2586d8706be0000d0/ruby)
1. [Genetic Algorithm Series - #1 Generate](https://www.codewars.com/kata/567d609f1c16d7369c000008/ruby)
1. [Get the Sum of Multiples of Triangular  Numbers ](https://www.codewars.com/kata/566afbfc8595f2e751000040/ruby)
1. [Last man standing](https://www.codewars.com/kata/567c26df18e9b1083a000049/ruby)
1. [Linked Lists - Length & Count](https://www.codewars.com/kata/55beec7dd347078289000021/ruby)
1. [Linked Lists - Push & BuildOneTwoThree](https://www.codewars.com/kata/55be95786abade3c71000079/ruby)
1. [Lucas numbers](https://www.codewars.com/kata/55a7de09273f6652b200002e/ruby)
1. [Not all but sometimes all](https://www.codewars.com/kata/564ab935de55a747d7000040/ruby)
1. [Number climber](https://www.codewars.com/kata/559760bae64c31556c00006b/ruby)
1. [Paths in the Grid](https://www.codewars.com/kata/56a127b14d9687bba200004d/ruby)
1. [Recursive Floor Sequence](https://www.codewars.com/kata/56b85fc4f18876abf0000877/ruby)
1. [Routes in a square grid](https://www.codewars.com/kata/559aa1295f5c38fd7b0000ac/ruby)
1. [Selecting  Quotients From an Array](https://www.codewars.com/kata/569f6ad962ff1dd52f00000d/ruby)
1. [Sequence generator](https://www.codewars.com/kata/55eee789637477c94200008e/ruby)
1. [Something similar to RokuLiuYeoseot- Nacci](https://www.codewars.com/kata/5683838837b2d1db32000021/ruby)
1. [Special Multiples](https://www.codewars.com/kata/55e785dfcb59864f200000d9/ruby)
1. [Split In Parts](https://www.codewars.com/kata/5650ab06d11d675371000003/ruby)
1. [Sum and Rest the  Number with its Reversed and See What Happens](https://www.codewars.com/kata/5603a9585480c94bd5000073/ruby)
1. [Thinking & Testing : True or False](https://www.codewars.com/kata/56d931ecc443d475d5000003/ruby)
1. [Thinking & Testing: A and B?](https://www.codewars.com/kata/56d904db9963e9cf5000037d/ruby)
1. [UVB-76 Message Validator](https://www.codewars.com/kata/56445cc2e5747d513c000033/ruby)
1. [Unscrambled eggs](https://www.codewars.com/kata/55ea5650fe9247a2ea0000a7/ruby)
1. [Using the Codewars API - Kata Rank](https://www.codewars.com/kata/57165aa9347e65fa28001923/ruby)
1. [When greatest is less than smallest](https://www.codewars.com/kata/55f2a1c2cb3c95af75000045/ruby)
1. [Zip it!](https://www.codewars.com/kata/56aaf25213edd3a88a000002/ruby)
1. [first character that repeats](https://www.codewars.com/kata/54f9f4d7c41722304e000bbb/ruby)

### bellmyer

1. [Find the Nexus of the Codewars Universe](https://www.codewars.com/kata/5453dce502949307cf000bff/ruby)
1. [Football Fever!](https://www.codewars.com/kata/5455306802fc70dbc10007c2/ruby)
1. [Loop Through Conway's Game of Life](https://www.codewars.com/kata/544e866f2d7b76b28000071e/ruby)
1. [Make Ruby Hashes Act Like JavaScript Objects](https://www.codewars.com/kata/5461aa1676f4d5e2d8000de4/ruby)
1. [Solve the Mysteries of Christianity](https://www.codewars.com/kata/5453b006e6c9202dc8000847/ruby)
1. [Touchdown?](https://www.codewars.com/kata/5455697f02fc70135d0008ff/ruby)

### Blind4Basics

1. [Alphametics Solver](https://www.codewars.com/kata/5b5fe164b88263ad3d00250b/ruby)
1. [Battleship field validator II](https://www.codewars.com/kata/571ec81d7e8954ce1400014f/ruby)
1. [Battleship field validator](https://www.codewars.com/kata/52bb6539a4cf1b12d90005b7/ruby)
1. [Bird Mountain](https://www.codewars.com/kata/5c09ccc9b48e912946000157/ruby)
1. [Blaine is a pain](https://www.codewars.com/kata/59b47ff18bcb77a4d1000076/ruby)
1. [Break the pieces (Evilized Edition)](https://www.codewars.com/kata/591f3a2a6368b6658800020e/ruby)
1. [Cut the cake](https://www.codewars.com/kata/586214e1ef065414220000a8/ruby)
1. [Expression Transpiler](https://www.codewars.com/kata/597ccf7613d879c4cb00000f/ruby)
1. [Gerrymander Solver](https://www.codewars.com/kata/5a70285ab17101627a000024/ruby)
1. [Hard Sudoku Solver](https://www.codewars.com/kata/55171d87236c880cea0004c6/ruby)
1. [Hard Sudoku Solver](https://www.codewars.com/kata/5588bd9f28dbb06f43000085/ruby)
1. [Mahjong - #1 Pure Hand](https://www.codewars.com/kata/56ad7a4978b5162445000056/ruby)
1. [Path Finder #3: the Alpinist](https://www.codewars.com/kata/576986639772456f6f00030c/ruby)
1. [Puzzle Fighter](https://www.codewars.com/kata/5a3cbf29ee1aae06160000c9/ruby)
1. [Simplifying](https://www.codewars.com/kata/57f2b753e3b78621da0020e8/ruby)
1. [Symbolic differentiation of prefix expressions](https://www.codewars.com/kata/584daf7215ac503d5a0001ae/ruby)
1. [Transforming Maze Solver](https://www.codewars.com/kata/5b86a6d7a4dcc13cd900000b/ruby)

### taw

1. [Geometry Basics: Circle Area in 2D](https://www.codewars.com/kata/58e3f824a33b52c1dc0001c0/ruby)
1. [Geometry Basics: Circle Circumference in 2D](https://www.codewars.com/kata/58e43389acfd3e81d5000a88/ruby)
1. [Geometry Basics: Cross Product in  3D](https://www.codewars.com/kata/58e440d8acfd3edfb2000aee/ruby)
1. [Geometry Basics: Distance between circles in 2D](https://www.codewars.com/kata/58e3031ce265671f6a000542/ruby)
1. [Geometry Basics: Distance between points in 2D](https://www.codewars.com/kata/58dced7b702b805b200000be/ruby)
1. [Geometry Basics: Distance between points in 3D](https://www.codewars.com/kata/58dceee2c9613aacb40000b9/ruby)
1. [Geometry Basics: Dot Product in  3D](https://www.codewars.com/kata/58e3ea29a33b52c1dc0000c0/ruby)
1. [Geometry Basics: Triangle Area  in 2D](https://www.codewars.com/kata/58e4377c46e371aee7001262/ruby)
1. [Geometry Basics: Triangle Perimeter  in 2D](https://www.codewars.com/kata/58e3e62f20617b6d7700120a/ruby)
1. [Regexp Basics - is it IPv4 address?](https://www.codewars.com/kata/567fe8b50c201947bc000056/ruby)
1. [Regexp Basics - is it a digit?](https://www.codewars.com/kata/567bf4f7ee34510f69000032/ruby)
1. [Regexp Basics - is it a eight bit signed number?](https://www.codewars.com/kata/567ed73340895395c100002e/ruby)
1. [Regexp Basics - is it a eight bit unsigned number?](https://www.codewars.com/kata/567e8f7b4096f2b4b1000005/ruby)
1. [Regexp Basics - is it a hexadecimal number?](https://www.codewars.com/kata/567c9f56d83baeed8300000f/ruby)
1. [Regexp Basics - is it a letter?](https://www.codewars.com/kata/567de72e8b3621b3c300000b/ruby)
1. [Regexp Basics - is it a six bit unsigned number?](https://www.codewars.com/kata/567e8dbb9b6f4da558000030/ruby)
1. [Regexp Basics - is it a vowel?](https://www.codewars.com/kata/567bed99ee3451292c000025/ruby)
1. [Regexp Basics - is it all whitespace?](https://www.codewars.com/kata/567de8823fa5eee02100002a/ruby)
1. [Regexp basics - parsing integers](https://www.codewars.com/kata/5682e1082cc7862db5000039/ruby)
1. [Regexp basics - parsing mana cost](https://www.codewars.com/kata/5686004a2c7fade6b500002d/ruby)
1. [Regexp basics - parsing prices](https://www.codewars.com/kata/56833b76371e86f8b6000015/ruby)
1. [Regexp basics - parsing time](https://www.codewars.com/kata/568338ea371e86728c000002/ruby)

### KenKamau

1. [Array  combinations](https://www.codewars.com/kata/59e66e48fc3c499ec5000103/ruby)
1. [Break the Caesar!](https://www.codewars.com/kata/598e045b8c13926d8c0000e8/ruby)
1. [Coprimes up to N](https://www.codewars.com/kata/59e0dbb72a7acc3610000017/ruby)
1. [Dominant array elements](https://www.codewars.com/kata/5a04133e32b8b998dc000089/ruby)
1. [Factorial length](https://www.codewars.com/kata/59f34ec5a01431ab7600005a/ruby)
1. [Fixed length palindromes](https://www.codewars.com/kata/59f0ee47a5e12962cb0000bf/ruby)
1. [Integer reduction](https://www.codewars.com/kata/59fd6d2332b8b9955200005f/ruby)
1. [Life without primes](https://www.codewars.com/kata/59f8750ac374cba8f0000033/ruby)
1. [Longest Consecutive Sequence of Squares](https://www.codewars.com/kata/5aa69e68ba1bb5ecdf000557/ruby)
1. [Madhav array](https://www.codewars.com/kata/59b0492f7d3c9d7d4a0000bd/ruby)
1. [Missing Alphabet](https://www.codewars.com/kata/5ad1e412cc2be1dbfb000016/ruby)
1. [Prime reduction](https://www.codewars.com/kata/59aa6567485a4d03ff0000ca/ruby)
1. [Product-Sum Numbers](https://www.codewars.com/kata/5b16bbd2c8c47ec58300016e/ruby)
1. [Simple  division](https://www.codewars.com/kata/59ec2d112332430ce9000005/ruby)
1. [Stone bridge primes](https://www.codewars.com/kata/5a1502db46d84395ab00008a/ruby)
1. [String  array duplicates](https://www.codewars.com/kata/59f08f89a5e129c543000069/ruby)
1. [String reduction](https://www.codewars.com/kata/59fab1f0c9fc0e7cd4000072/ruby)
1. [Sum of array singles](https://www.codewars.com/kata/59f11118a5e129e591000134/ruby)
1. [Sum of integer combinations](https://www.codewars.com/kata/59f3178e3640cef6d90000d5/ruby)
1. [Sum of prime-indexed elements](https://www.codewars.com/kata/59f38b033640ce9fc700015b/ruby)
1. [Word values](https://www.codewars.com/kata/598d91785d4ce3ec4f000018/ruby)

### user8436785

1. [2D Vector Mapping](https://www.codewars.com/kata/5da995d583326300293ce4cb/ruby)
1. [Array Leaders (Array Series #3)](https://www.codewars.com/kata/5a651865fd56cb55760000e0/ruby)
1. [Basics 08: Find next higher number with same Bits (1's)](https://www.codewars.com/kata/56bdd0aec5dc03d7780010a5/ruby)
1. [Consecutive Ducks](https://www.codewars.com/kata/5dae2599a8f7d90025d2f15f/ruby)
1. [Hexagon Beam Max Sum](https://www.codewars.com/kata/5ecc1d68c6029000017d8aaf/ruby)
1. [How many urinals are free?](https://www.codewars.com/kata/5e2733f0e7432a000fb5ecc4/ruby)
1. [Line Safari - Is that a line?](https://www.codewars.com/kata/59c5d0b0a25c8c99ca000237/ruby)
1. [List of all Rationals](https://www.codewars.com/kata/5e4e8f5a72d9550032953717/ruby)
1. [Loose Change!](https://www.codewars.com/kata/57e1857d333d8e0f76002169/ruby)
1. [Nice Array](https://www.codewars.com/kata/59b844528bcb7735560000a0/ruby)
1. [Polydivisible Numbers](https://www.codewars.com/kata/5e4217e476126b000170489b/ruby)
1. [Reflecting Light](https://www.codewars.com/kata/5eaf88f92b679f001423cc66/ruby)
1. [Schrödinger's Boolean](https://www.codewars.com/kata/5a5f9f80f5dc3f942b002309/ruby)
1. [Sort rectangles and circles by area II](https://www.codewars.com/kata/5a1ebc2480171f29cf0000e5/ruby)
1. [Stacked Balls - 3D (triangle base)](https://www.codewars.com/kata/5bbad1082ce5333f8b000006/ruby)
1. [Sum of powers of 2](https://www.codewars.com/kata/5d9f95424a336600278a9632/ruby)
1. [Tetris Series #1 — Scoring System](https://www.codewars.com/kata/5da9af1142d7910001815d32/ruby)
1. [The Poet And The Pendulum](https://www.codewars.com/kata/5bd776533a7e2720c40000e5/ruby)
1. [regex pattern to check if string has all characters](https://www.codewars.com/kata/5e4eb72bb95d28002dbbecde/ruby)
1. [⚠️Fusion  Chamber Shutdown⚠️](https://www.codewars.com/kata/5fde1ea66ba4060008ea5bd9/ruby)

### Firefly2002

1. [A Simplistic TCP Finite State Machine (FSM)](https://www.codewars.com/kata/54acc128329e634e9a000362/ruby)
1. [ATM Heist](https://www.codewars.com/kata/5d8108a41e94580023bd6419/ruby)
1. [Array Product (Sans n)](https://www.codewars.com/kata/5b3e609cd58499284100007a/ruby)
1. [Climbing the Leaderboard](https://www.codewars.com/kata/5b19f34c7664aacf020000ec/ruby)
1. [Connect Four](https://www.codewars.com/kata/56882731514ec3ec3d000009/ruby)
1. [Dumb News: The Truth About CW Leaderboard !](https://www.codewars.com/kata/57e45ce6a20449368f000092/ruby)
1. [Find the Word Pair!](https://www.codewars.com/kata/5aaae0f5fd8c069e8c00016e/ruby)
1. [Find the unique number](https://www.codewars.com/kata/585d7d5adb20cf33cb000235/ruby)
1. [How many are smaller than me II?](https://www.codewars.com/kata/56a1c63f3bc6827e13000006/ruby)
1. [Jumping  Kangaroos](https://www.codewars.com/kata/5ae7e1522c5061beb7000051/ruby)
1. [Memory Reallocation](https://www.codewars.com/kata/5ad927c932d79e34fb000091/ruby)
1. [Missing number in Unordered Arithmetic Progression](https://www.codewars.com/kata/568fca718404ad457c000033/ruby)
1. [Not prime numbers](https://www.codewars.com/kata/5a9a70cf5084d74ff90000f7/ruby)
1. [One Line Task: Squirrel And Tree](https://www.codewars.com/kata/59016379ee5456d8cc00000f/ruby)
1. [One line task: Square Every Digit](https://www.codewars.com/kata/5acd142a2ec8c48521000104/ruby)
1. [Permutational Primes ](https://www.codewars.com/kata/55eec0ee00ae4a8fa0000075/ruby)
1. [Prime Streaming (PG-13)](https://www.codewars.com/kata/5519a584a73e70fa570005f5/ruby)
1. [Sum of Two Integers ](https://www.codewars.com/kata/5a9c35e9ba1bb5c54a0001ac/ruby)
1. [Summation Of Primes](https://www.codewars.com/kata/59ab0ca4243eae9fec000088/ruby)
1. [Tic-Tac-Toe Checker](https://www.codewars.com/kata/525caa5c1bf619d28c000335/ruby)

### 10XL

1. [Argue the toss](https://www.codewars.com/kata/5758a91bbd1fdd2033000947/ruby)
1. [Convert an array of strings to array of numbers](https://www.codewars.com/kata/5783d8f3202c0e486c001d23/ruby)
1. [Crash Override](https://www.codewars.com/kata/578c1e2edaa01a9a02000b7f/ruby)
1. [Duck Duck Goose](https://www.codewars.com/kata/582e0e592029ea10530009ce/ruby)
1. [Evening up a workload](https://www.codewars.com/kata/56431c04ed1454a35d00003b/ruby)
1. [Find within array](https://www.codewars.com/kata/51f082ba7297b8f07f000001/ruby)
1. [For UFC Fans (Total Beginners): Conor McGregor vs George Saint Pierre](https://www.codewars.com/kata/582dafb611d576b745000b74/ruby)
1. [Generate An Array of Unique Strings](https://www.codewars.com/kata/581a8b805a0debc28e00001b/ruby)
1. [More Zeros than Ones](https://www.codewars.com/kata/5d41e16d8bad42002208fe1a/ruby)
1. [Numerical Palindrome #3.5](https://www.codewars.com/kata/58e2708f9bd67fee17000080/ruby)
1. [Rearrange Number to Get its Maximum](https://www.codewars.com/kata/563700da1ac8be8f1e0000dc/ruby)
1. [Recursive Replication](https://www.codewars.com/kata/57547f9182655569ab0008c4/ruby)
1. [Scraping: Codewars Top 500 Users](https://www.codewars.com/kata/581c06b95cfa838603000435/ruby)
1. [The rarest pepe](https://www.codewars.com/kata/595d4823c31ba629d90000d2/ruby)
1. [Translate to 1337](https://www.codewars.com/kata/5817e09e628854ed390004cb/ruby)

### Mackay

1. [Calculate the function f(x) for a simple linear sequence (Easy)](https://www.codewars.com/kata/5476f4ca03810c0fc0000098/ruby)
1. [Calculate the function f(x) for a simple linear sequence (Medium)](https://www.codewars.com/kata/54784a99b5339e1eaf000807/ruby)
1. [Count and Group Character Occurrences in a String](https://www.codewars.com/kata/543e8390386034b63b001f31/ruby)
1. [Create a String for values within a given Range from a Hash](https://www.codewars.com/kata/53e8ab878f9e6658410002af/ruby)
1. [Custom Array Filters](https://www.codewars.com/kata/53fc954904a45eda6b00097f/ruby)
1. [Dynamic Advertorial  Headlines](https://www.codewars.com/kata/53eb6c17d37aab0857000b03/ruby)
1. [Football League Table System](https://www.codewars.com/kata/548f0d3dcd683c394f0007d4/ruby)
1. [Get All Possible Anagrams from a Hash](https://www.codewars.com/kata/543e926d38603441590021dd/ruby)
1. [Guess the number!](https://www.codewars.com/kata/5452113c699b538c18000b01/ruby)
1. [Infinite Sequences](https://www.codewars.com/kata/5440f068cf362592e4000cd6/ruby)
1. [Roulette Bet Calculator](https://www.codewars.com/kata/5474ad03b2bc28ae0d00103f/ruby)
1. [Talisman Board Game Combat System Checker](https://www.codewars.com/kata/541837036d821665ee0006c2/ruby)
1. [Tile Map Path Finding](https://www.codewars.com/kata/54733daf950282b14f000cf1/ruby)

### user578387

1. [A function within a function](https://www.codewars.com/kata/53844152aa6fc137d8000589/ruby)
1. [Array#reduce](https://www.codewars.com/kata/5411e3e95f3a7f6a7a0000e3/ruby)
1. [Binding within the List Monad](https://www.codewars.com/kata/546e416c8e3b6bf82f0002f2/ruby)
1. [Counting power sets](https://www.codewars.com/kata/54381f0b6f032f933c000108/ruby)
1. [Function Composition](https://www.codewars.com/kata/5421c6a2dda52688f6000af8/ruby)
1. [Head, Tail, Init and Last](https://www.codewars.com/kata/54592a5052756d5c5d0009c3/ruby)
1. [Jaden Casing Strings](https://www.codewars.com/kata/5390bac347d09b7da40006f6/ruby)
1. [List Filtering](https://www.codewars.com/kata/53dbd5315a3c69eed20002dd/ruby)
1. [Sum of all arguments](https://www.codewars.com/kata/540c33513b6532cd58000259/ruby)
1. [The 'if' function](https://www.codewars.com/kata/54147087d5c2ebe4f1000805/ruby)
1. [The Hashtag Generator](https://www.codewars.com/kata/52449b062fb80683ec000024/ruby)
1. [Unpacking Arguments](https://www.codewars.com/kata/540de1f0716ab384b4000828/ruby)

### DiegoSalazar

1. [Basic HTTP Response Class](https://www.codewars.com/kata/5679ac2430001a7afe000055/ruby)
1. [Basic Router With Named Segments](https://www.codewars.com/kata/5551718970fdd9bbb0000040/ruby)
1. [Dee, The Generous Tipper](https://www.codewars.com/kata/568c3498e48a0231d200001f/ruby)
1. [Implement Hash#safe_dig](https://www.codewars.com/kata/571bf8dd7beb0a327a001315/ruby)
1. [Is it Golden?](https://www.codewars.com/kata/585ade78f59b3c83c1000059/ruby)
1. [Is it an isogram?](https://www.codewars.com/kata/586d79182e8d9cfaba0000f1/ruby)
1. [Map With Empty Fallback](https://www.codewars.com/kata/54be8c92f57794fc2f000aeb/ruby)
1. [Power Set](https://www.codewars.com/kata/571c0124d63e2c5eb8000608/ruby)
1. [Readable N choose K](https://www.codewars.com/kata/5936c859b165cf66c2000045/ruby)
1. [Reimplement Multiplication Part 1](https://www.codewars.com/kata/563cc8c1a3895d7d30000049/ruby)
1. [Replace Keys](https://www.codewars.com/kata/5e42e46cb725410029e3771e/ruby)
1. [Split  Into Arrays of Equal Size](https://www.codewars.com/kata/57d1e077264276b0a5000a28/ruby)

### hilary

1. [80's Kids #10: Captain Planet](https://www.codewars.com/kata/568eeb1ce6f9e820c800000b/ruby)
1. [80's Kids #6: Rock 'Em, Sock 'Em Robots](https://www.codewars.com/kata/566b490c8b164e03f8000002/ruby)
1. [80's Kids #8: The Secret World of Alex Mack](https://www.codewars.com/kata/56748c679c14c10b6e000022/ruby)
1. [80's Kids #9: Down in Fraggle Rock](https://www.codewars.com/kata/5679de444454213427000050/ruby)
1. [Create a House Cleaning Rota](https://www.codewars.com/kata/56c89644b2f1981874000046/ruby)
1. [Doggy Daycare](https://www.codewars.com/kata/56951add53eccacf44000030/ruby)
1. [Magic The Gathering #2: Mana](https://www.codewars.com/kata/567b22d9ba0e6b8c2400001e/ruby)
1. [Manhattan Distance](https://www.codewars.com/kata/52998bf8caa22d98b800003a/ruby)
1. [Radio DJ helper function](https://www.codewars.com/kata/561bbcb0fbbfb0f5010000ee/ruby)
1. [Tricky Doubles](https://www.codewars.com/kata/56971747aa359bdbf800004d/ruby)
1. [regex  validation of 24 hours time.](https://www.codewars.com/kata/56a4a3d4043c316002000042/ruby)

### leesc22

1. [Average Array](https://www.codewars.com/kata/596f6385e7cd727fff0000d6/ruby)
1. [Back to the Future?](https://www.codewars.com/kata/5964e8fcfc9cf7749000005e/ruby)
1. [Challenge Fun #4: Maximum Sum](https://www.codewars.com/kata/589584c0f780ed726b0000c8/ruby)
1. [Print a Rectangle Using Asterisks](https://www.codewars.com/kata/5937ae46377144bb2f000029/ruby)
1. [Product of Array Items](https://www.codewars.com/kata/5901f361927288d961000013/ruby)
1. [Simple Fun #320: Scratch lottery I](https://www.codewars.com/kata/594a1822a2db9e93bd0001d4/ruby)
1. [Simple Fun #332: Catch Thief](https://www.codewars.com/kata/5954584610080b7252000003/ruby)
1. [Simple Fun #341: Minimum Bonus](https://www.codewars.com/kata/595ef0c7458ad5facc000019/ruby)
1. [Simple Fun #344: Children And Apples](https://www.codewars.com/kata/596f1bdeda9b3b0297000018/ruby)
1. [maxPossibleScore](https://www.codewars.com/kata/59656c69253c365e58000046/ruby)

### xDranik

1. [Count IP Addresses](https://www.codewars.com/kata/526989a41034285187000de4/ruby)
1. [Find the Mine!](https://www.codewars.com/kata/528d9adf0e03778b9e00067e/ruby)
1. [Holiday Shopping Priority Queue](https://www.codewars.com/kata/52a64cf14009fd59c6000994/ruby)
1. [Matrix Addition](https://www.codewars.com/kata/526233aefd4764272800036f/ruby)
1. [Milk and Cookies for Santa](https://www.codewars.com/kata/52af7bf41f5a1291a6000025/ruby)
1. [Sort Santa's Reindeer](https://www.codewars.com/kata/52ab60b122e82a6375000bad/ruby)
1. [Square Matrix Multiplication](https://www.codewars.com/kata/5263a84ffcadb968b6000513/ruby)
1. [Throwing Darts](https://www.codewars.com/kata/525dfedb5b62f6954d000006/ruby)
1. [Valid Phone Number](https://www.codewars.com/kata/525f47c79f2f25a4db000025/ruby)

### narayanswa30663

1. [Arrays and Procs #1](https://www.codewars.com/kata/580dd5e1c1680cde9a00009d/ruby)
1. [Arrays and Procs #2](https://www.codewars.com/kata/580ee34f2f3779849900003a/ruby)
1. [Coding Meetup #3 - Higher-Order Functions Series - Is Ruby coming?](https://www.codewars.com/kata/5827acd5f524dd029d0005a4/ruby)
1. [File Path Operations](https://www.codewars.com/kata/5844e0890d3bedc5c5000e54/ruby)
1. [Oh dear God! Is it bugged?](https://www.codewars.com/kata/580e67ae22e42d797000015e/ruby)
1. [Quadratic Enumerator ](https://www.codewars.com/kata/5aee96e22c5061ee90000024/ruby)
1. [Split Without Loss](https://www.codewars.com/kata/581951b3704cccfdf30000d2/ruby)
1. [The furthest distance of index](https://www.codewars.com/kata/581963edc929ba19e7000148/ruby)
1. [Write Number in Expanded Form](https://www.codewars.com/kata/5842df8ccbd22792a4000245/ruby)

### CrazyMerlyn

1. [A Combinatorial Way to Get Products  and Sums of an Array](https://www.codewars.com/kata/561f18d45df118e7c400000b/ruby)
1. [Email Address Obfuscator](https://www.codewars.com/kata/562d8d4c434582007300004e/ruby)
1. [Find Count of Most Frequent Item in an Array](https://www.codewars.com/kata/56582133c932d8239900002e/ruby)
1. [How good are you really?](https://www.codewars.com/kata/5601409514fc93442500010b/ruby)
1. [Numbers Which Sum of Powers of Its Digits Is The Same Number](https://www.codewars.com/kata/560a4962c0cc5c2a16000068/ruby)
1. [Operations With Sets](https://www.codewars.com/kata/5609fd5b44e602b2ff00003a/ruby)
1. [Share prices](https://www.codewars.com/kata/5603a4dd3d96ef798f000068/ruby)
1. [Surrounding Primes for a value](https://www.codewars.com/kata/560b8d7106ede725dd0000e2/ruby)

### Insti

1. [80's Kids #5: You Can't Do That on Television](https://www.codewars.com/kata/5667525f0f157f7a0a000004/ruby)
1. [Binary to Text (ASCII) Conversion](https://www.codewars.com/kata/5583d268479559400d000064/ruby)
1. [Comma, comma and and](https://www.codewars.com/kata/565c88c862901d1ad9000074/ruby)
1. [Does an array contain all elements from another array. ](https://www.codewars.com/kata/55a6c585c105a2865b000077/ruby)
1. [Every nth array element. (Advanced)](https://www.codewars.com/kata/57531a8605067f3b8d001083/ruby)
1. [Fill in the gaps in my timesheet.](https://www.codewars.com/kata/564871e795df155582000013/ruby)
1. [Food combinations](https://www.codewars.com/kata/565f448e6e0190b0a40000cc/ruby)
1. [Reversi row rudiments](https://www.codewars.com/kata/55aa92a66f9adfb2da00009a/ruby)
1. [Testing 'Food combinations'](https://www.codewars.com/kata/566159695e48e8ae83000007/ruby)

### Voile

1. [BECOME IMMORTAL](https://www.codewars.com/kata/59568be9cc15b57637000054/ruby)
1. [Faberge easter eggs crush test \[linear\]](https://www.codewars.com/kata/5976c5a5cd933a7bbd000029/ruby)
1. [Geohashing](https://www.codewars.com/kata/58ca7afc92ce34dfa50001fa/ruby)
1. [Insane Coloured Triangles](https://www.codewars.com/kata/5a331ea7ee1aae8f24000175/ruby)
1. [Micro Optimization: Digit Sum](https://www.codewars.com/kata/59a2af923203e8220b00008f/ruby)
1. [Regular Expression - Check if divisible by 0b111 (7)](https://www.codewars.com/kata/56a73d2194505c29f600002d/ruby)
1. [Round and Round](https://www.codewars.com/kata/5996eb39cdc8eb39f80000a0/ruby)
1. [The Binary Binary Expansion](https://www.codewars.com/kata/59a818191c55c44f3900053f/ruby)
1. [Upside-Down Numbers - Challenge Edition](https://www.codewars.com/kata/59f98052120be4abfa000304/ruby)

### moonfly

1. [Deadlock Detection](https://www.codewars.com/kata/5424acc17b79a3f013000159/ruby)
1. [Find The Object](https://www.codewars.com/kata/54333720913a658a9e0006b9/ruby)
1. [Hash Keys Substitutes](https://www.codewars.com/kata/5432fb7fcba5d9feec00033b/ruby)
1. [Re-entrant Mutex (aka Counting Mutex)](https://www.codewars.com/kata/54249d91c8386d1c0d0006dd/ruby)
1. [Simple Linear Regression](https://www.codewars.com/kata/543346bb913a6589fb000744/ruby)
1. [Simple Memoization](https://www.codewars.com/kata/54330fec913a650b640004b1/ruby)
1. [Storing Codes](https://www.codewars.com/kata/54331f38cba5d99c17000568/ruby)
1. [Wait on All Threads](https://www.codewars.com/kata/5424901f48306f746b001fda/ruby)
1. [Wait on Any Thread](https://www.codewars.com/kata/5424930a48306fd796002033/ruby)

### nakulgupta18

1. [Find the 2nd largest integer in array](https://www.codewars.com/kata/55a58505cb237a076100004a/ruby)
1. [Find the 2nd smallest integer in array](https://www.codewars.com/kata/55a69e5222451d7c7000005f/ruby)
1. [Find the longest repeating substring](https://www.codewars.com/kata/559a9225832cf49b0a0000c8/ruby)
1. [Print count and  numbers](https://www.codewars.com/kata/559af787b4b8eac78b000022/ruby)
1. [Say hello!](https://www.codewars.com/kata/55955a48a4e9c1a77500005a/ruby)
1. [count vowels in a string](https://www.codewars.com/kata/55b105503da095817e0000b6/ruby)
1. [get ascii value of character](https://www.codewars.com/kata/55acfc59c3c23d230f00006d/ruby)
1. [get character from ASCII Value](https://www.codewars.com/kata/55ad04714f0b468e8200001c/ruby)
1. [sort array by last character](https://www.codewars.com/kata/55aea0a123c33fa3400000e7/ruby)

### user8476848

1. [AD2070: Help Lorimar troubleshoot his robots-Search and Disable](https://www.codewars.com/kata/57dc0ffed8f92982af0000f6/ruby)
1. [DevOps New Kids On The Block VS Homie The  Clown](https://www.codewars.com/kata/58b497914c5d0af407000049/ruby)
1. [DevOps legacy roasting ->  disco inferno -> burn baby burn](https://www.codewars.com/kata/58ade79f3c97367977000274/ruby)
1. [Help Kiyo きよ solve her problems LCM Fun!](https://www.codewars.com/kata/5872bb7faa04282110000124/ruby)
1. [Help Suzuki complete his chores!](https://www.codewars.com/kata/584dc1b7766c2bb158000226/ruby)
1. [Help Suzuki pack his coal basket!](https://www.codewars.com/kata/57f09d0bcedb892791000255/ruby)
1. [The Rhinestone Cowboy  ~ Count the dollars in his boots!](https://www.codewars.com/kata/58a2a561f749ed763c00000b/ruby)
1. [We are the Robots d\[(0)(0)\]b](https://www.codewars.com/kata/587ae98e2ab0ef32ef00004c/ruby)

### Lordnibbler

1. [A String of Sorts](https://www.codewars.com/kata/536c6b8749aa8b3c2600029a/ruby)
1. [Array#second](https://www.codewars.com/kata/536c6f2349aa8b16520002e0/ruby)
1. [Change Machine](https://www.codewars.com/kata/537ece6953efd95e9e000516/ruby)
1. [EventEmitter](https://www.codewars.com/kata/535938615ab68857ae0014a6/ruby)
1. [Hashtaggery](https://www.codewars.com/kata/536c6d6549aa8b2e160002ae/ruby)
1. [Longest Palindrome for your dome?](https://www.codewars.com/kata/53db36541f1a7d6d5900025c/ruby)
1. [Metaprogramming Conjurer](https://www.codewars.com/kata/536c71b32f4036f0fd000315/ruby)
1. [Unlimited Sum](https://www.codewars.com/kata/536c738e49aa8b663b000301/ruby)

### bestwebua

1. [Alphabet wars - nuclear strike](https://www.codewars.com/kata/59437bd7d8c9438fb5000004/ruby)
1. [Braces status](https://www.codewars.com/kata/58983deb128a54b530000be6/ruby)
1. [CamelCase Method](https://www.codewars.com/kata/587731fda577b3d1b0001196/ruby)
1. [Get the Mean](https://www.codewars.com/kata/58d93a93091c1143e80000e9/ruby)
1. [Harry and the Mathematician's Chicken](https://www.codewars.com/kata/59d12056dcc405ac130000d3/ruby)
1. [IPv4 Validator](https://www.codewars.com/kata/57193694938fcdfe3a001dd7/ruby)
1. [Numerical Palindrome #5 ](https://www.codewars.com/kata/58e26b5d92d04c7a4f00020a/ruby)
1. [What The Biggest Search Keys?](https://www.codewars.com/kata/58ac1abdff4e78738f000805/ruby)

### ineiti

1. [Add _ - accessors to Hash](https://www.codewars.com/kata/51f193ccbfb321860d00040d/ruby)
1. [Get config values of hash](https://www.codewars.com/kata/52191f3c35f5ecba960003f3/ruby)
1. [Phone my kids](https://www.codewars.com/kata/5200165c39ae4c612200027b/ruby)
1. [Return substring instance count - 2](https://www.codewars.com/kata/52190daefe9c702a460003dd/ruby)
1. [Set - the card game](https://www.codewars.com/kata/522f421badceba9f8a0000a6/ruby)
1. [Sort Arrays (Ignoring Case)](https://www.codewars.com/kata/51f41fe7e8f176e70d0002b9/ruby)
1. [Sort arrays - 1](https://www.codewars.com/kata/51f41b98e8f176e70d0002a8/ruby)

### tachyonlabs

1. [Cat Kata, Part 1](https://www.codewars.com/kata/5869848f2d52095be20001d1/ruby)
1. [Help Green Lantern with his web site](https://www.codewars.com/kata/57e6bcbd684e570c6700021c/ruby)
1. [Hëävÿ Mëtäl Ümläüts](https://www.codewars.com/kata/57d4e99bec16701a67000033/ruby)
1. [Piano Kata, Part 1](https://www.codewars.com/kata/589273272fab865136000108/ruby)
1. [Piano Kata, Part 2](https://www.codewars.com/kata/589631d24a7323d18d00016f/ruby)
1. [Resistor Color Codes, Part 2](https://www.codewars.com/kata/5855777bb45c01bada0002ac/ruby)
1. [Return Two Highest Values in List](https://www.codewars.com/kata/57ab3c09bb994429df000a4a/ruby)
1. [Twice Their Age](https://www.codewars.com/kata/57ec4c00f670e9a47a0004f3/ruby)

### pawptart

1. [Balance the parentheses ](https://www.codewars.com/kata/5d8365b570a6f6001519ecc8/ruby)
1. [Be Concise I - The Ternary Operator](https://www.codewars.com/kata/56f3f6a82010832b02000f38/ruby)
1. [IntroToArt](https://www.codewars.com/kata/5d7d05d070a6f60015c436d1/ruby)
1. [Most sales](https://www.codewars.com/kata/5e16ffb7297fe00001114824/ruby)
1. [Permute a Palindrome](https://www.codewars.com/kata/58ae6ae22c3aaafc58000079/ruby)
1. [Which section did you scroll to?](https://www.codewars.com/kata/5cb05eee03c3ff002153d4ef/ruby)
1. [White or Black?](https://www.codewars.com/kata/563319974612f4fa3f0000e0/ruby)

### kevinthomas

1. [Dead Ants](https://www.codewars.com/kata/57d5e850bfcdc545870000b7/ruby)
1. [Exclamation marks series #13: Count the number of exclamation marks and question marks, return the product](https://www.codewars.com/kata/57fb142297e0860073000064/ruby)
1. [Get number from string](https://www.codewars.com/kata/57a37f3cbb99449513000cd8/ruby)
1. [Replace every nth](https://www.codewars.com/kata/57fcaed83206fb15fd00027a/ruby)
1. [Reverse Letters in Sentence ](https://www.codewars.com/kata/57ebdf944cde58f973000405/ruby)

### Coder_38

1. [Are the twins even?](https://www.codewars.com/kata/5a9da7d07ce110fea1000638/ruby)
1. [Hashes on Hashes](https://www.codewars.com/kata/5a91c5520abf5a6cf2001781/ruby)
1. [Name to Matrix](https://www.codewars.com/kata/5a91e0793e9156ccb0003f6e/ruby)
1. [Odd Not Prime](https://www.codewars.com/kata/5a9996fa8e503f2b4a002e7a/ruby)
1. [Oddball Index Delete](https://www.codewars.com/kata/5a9433fe8168ccd0980025a0/ruby)
1. [Odds-Index](https://www.codewars.com/kata/5a941f4e1a60f6e8a70025fe/ruby)

### omegahm

1. [Bin to Decimal](https://www.codewars.com/kata/57a5c31ce298a7e6b7000334/ruby)
1. [Get up! The alarm clock is ringing.](https://www.codewars.com/kata/5ad065876a137ae539000001/ruby)
1. [Goldbach’s Conjecture](https://www.codewars.com/kata/578dec07deaed9b17d0001b8/ruby)
1. [Is every value in the array an array?](https://www.codewars.com/kata/582c81d982a0a65424000201/ruby)
1. [Santa's Missing Gift List](https://www.codewars.com/kata/5665d30b3ea3d84a2c000025/ruby)
1. [Santa's Secret Sorting  Sequence ](https://www.codewars.com/kata/52b21970f49607a660000b8f/ruby)

### srMarquinho

1. [Help Mr. E](https://www.codewars.com/kata/56ce2f90aa4ac7a4770019fa/ruby)
1. [Pine's Deaf Grandma](https://www.codewars.com/kata/572b82bf4903c13b1b001079/ruby)
1. [Pine's Orange Tree](https://www.codewars.com/kata/5733555a1eb838006a001f0c/ruby)
1. [Rock, Paper, Scissor, Lizard, Spock Game](https://www.codewars.com/kata/569651a2d6a620b72e000059/ruby)
1. [Time Converter: hours, minutes, seconds and milliseconds](https://www.codewars.com/kata/56b8b0ae1d36bb86b2000eaa/ruby)
1. [Time Lap to Average MPH - ("Indianapolis 500")](https://www.codewars.com/kata/56b89b9b33dbe53e82000df8/ruby)

### Beast

1. [Guess the list pattern #1](https://www.codewars.com/kata/59b99897cb7fb455260000c8/ruby)
1. [Guess the list pattern #2](https://www.codewars.com/kata/59baef94afcda27a78000021/ruby)
1. [Guess the list pattern #3](https://www.codewars.com/kata/59bb4cc4460387d99a000096/ruby)
1. [Guess the list pattern #5](https://www.codewars.com/kata/59bca3db5fb133eff7000058/ruby)
1. [Guess the list pattern #6](https://www.codewars.com/kata/59bd19c7cb7fb4fc3c000001/ruby)
1. [Guess the string pattern #1 - Advanced](https://www.codewars.com/kata/59be7f975fb133828f000027/ruby)

### sunboshan

1. [A for Apple](https://www.codewars.com/kata/55de3f83e92c3e521a00002a/ruby)
1. [Enhenced Fixnum.times method](https://www.codewars.com/kata/55dbee1f246e0984c2000042/ruby)
1. [Filter unused digits](https://www.codewars.com/kata/55de6173a8fbe814ee000061/ruby)
1. [Filtering Cookie](https://www.codewars.com/kata/55dcb65125295542240000bf/ruby)
1. [Random string](https://www.codewars.com/kata/55d92bf7934aff33c20000a2/ruby)
1. [Sum up the random string](https://www.codewars.com/kata/55da6c52a94744b379000036/ruby)

### BattleRattle

1. [Boiled Eggs](https://www.codewars.com/kata/52b5247074ea613a09000164/ruby)
1. [Calculating with Functions](https://www.codewars.com/kata/525f3eda17c7cd9f9e000b39/ruby)
1. [Only One Gift Per Child](https://www.codewars.com/kata/52af0d380fcae83a560008af/ruby)
1. [SantaClausable Interface](https://www.codewars.com/kata/52b50a20fa0e77b304000103/ruby)
1. [Trick the Christmas Calendar!](https://www.codewars.com/kata/52ad07dd9a483f621400025c/ruby)

### davidhu2000

1. [Blackjack, should I hit?](https://www.codewars.com/kata/577d75835c92d3824d000001/ruby)
1. [Count the Characters](https://www.codewars.com/kata/577ad961ae2807182f000c29/ruby)
1. [Fantasy Football Showdown!](https://www.codewars.com/kata/578af047e9fd1578fe00000d/ruby)
1. [Points On A Line](https://www.codewars.com/kata/53b7bc844db8fde50800020a/ruby)
1. [Ruby Functions #1: Define the "Each" Function](https://www.codewars.com/kata/578fe028b4defd49220001c8/ruby)

### ogryzek

1. [Color Ghost](https://www.codewars.com/kata/53f1015fa9fe02cbda00111a/ruby)
1. [Find the Capitals](https://www.codewars.com/kata/53573877d5493b4d6e00050c/ruby)
1. [Greet Me](https://www.codewars.com/kata/535474308bb336c9980006f2/ruby)
1. [Name Array Capping](https://www.codewars.com/kata/5356ad2cbb858025d800111d/ruby)
1. [Regular Ball Super Ball](https://www.codewars.com/kata/53f0f358b9cb376eca001079/ruby)

### devtheory

1. [Clean Slate](https://www.codewars.com/kata/578001ca79cdb3c6fc0022c3/ruby)
1. [Numbble](https://www.codewars.com/kata/572d098b8d04d28ae6000896/ruby)
1. [The Lamp: Revisited](https://www.codewars.com/kata/570e6e32de4dc8a8340016dd/ruby)
1. [The Lamp](https://www.codewars.com/kata/56a2e3419f9e920186000004/ruby)
1. [Word Frequency Table](https://www.codewars.com/kata/576ac45e726f4b9f7f000e4a/ruby)

### JonathanHallam

1. [Sudoku solver #1](https://www.codewars.com/kata/5873657a5cfd6bdb5c0001e7/ruby)
1. [Sudoku solver #2](https://www.codewars.com/kata/5873775069b6fde790000211/ruby)
1. [Sudoku solver #3](https://www.codewars.com/kata/5874b2a13793a344b50000ad/ruby)
1. [Sudoku solver #4](https://www.codewars.com/kata/5874c8cbee745a590c000038/ruby)
1. [Sudoku solver #5](https://www.codewars.com/kata/5874faf4231f90fac8000137/ruby)

### obnounce

1. [Calculate String Rotation](https://www.codewars.com/kata/5596f6e9529e9ab6fb000014/ruby)
1. [Greatest Common Divisor Bitcount](https://www.codewars.com/kata/54b45c37041df0caf800020f/ruby)
1. [Partial Word Searching](https://www.codewars.com/kata/54b81566cd7f51408300022d/ruby)
1. [Unique Substring From Joined Strings](https://www.codewars.com/kata/5778aa7c82d7d0b49c00001a/ruby)

### AcesOfGlory

1. [Age Range Compatibility Equation](https://www.codewars.com/kata/5803956ddb07c5c74200144e/ruby)
1. [Chinese Zodiac](https://www.codewars.com/kata/57a73e697cb1f31dd70000d2/ruby)
1. [Countdown -  Longest Word](https://www.codewars.com/kata/57a4c85de298a795210002da/ruby)
1. [Pernicious Numbers](https://www.codewars.com/kata/56e195d02bb22479e50016af/ruby)

### user8580805

1. [Assignment #3](https://www.codewars.com/kata/57241cafef90082e270012d8/ruby)
1. [Mirroring cipher](https://www.codewars.com/kata/571af500196bb01cc70014fa/ruby)
1. [ROT13 variant cipher](https://www.codewars.com/kata/56fb3cde26cc99c2fd000009/ruby)
1. [They say that only the name is long enough to attract attention. They also said that only a simple Kata will have someone to solve it. This is a sadly story #1: Are they opposite?](https://www.codewars.com/kata/574b1916a3ebd6e4fa0012e7/ruby)

### sahglie

1. [ASCII hex converter](https://www.codewars.com/kata/52fea6fd158f0576b8000089/ruby)
1. [Pyramid Array](https://www.codewars.com/kata/515f51d438015969f7000013/ruby)
1. [int32 to IPv4](https://www.codewars.com/kata/52e88b39ffb6ac53a400022e/ruby)
1. [ruby + accumulate](https://www.codewars.com/kata/52f863119ac9ced78b0006ff/ruby)

### wengzilla

1. [Clustering Arrays](https://www.codewars.com/kata/573b81d411e21c50c400032e/ruby)
1. [Next Highest Anagram Finder](https://www.codewars.com/kata/5334ce80ef9ff6b7ee000001/ruby)
1. [Prime factorization](https://www.codewars.com/kata/534a0c100d03ad9772000539/ruby)
1. [Split-form Addition](https://www.codewars.com/kata/5625ad73931e45d58e0000bb/ruby)

### hencethus

1. [First n Prime Numbers](https://www.codewars.com/kata/535bfa2ccdbf509be8000113/ruby)
1. [Making Change: Part 2](https://www.codewars.com/kata/5365c93f8d004c94c90002e7/ruby)
1. [Making Change](https://www.codewars.com/kata/5365bb5d5d0266cd010009be/ruby)
1. [Name That Integer](https://www.codewars.com/kata/535e88e608035176670014b8/ruby)

### mcclaskc

1. [1337 Classes](https://www.codewars.com/kata/53ab2721283d237fee00017f/ruby)
1. [Custom attr_accessor](https://www.codewars.com/kata/53a8a236a9198e218d000195/ruby)
1. [Look and say numbers](https://www.codewars.com/kata/53ea07c9247bc3fcaa00084d/ruby)
1. [Validate Credit Card Number](https://www.codewars.com/kata/5418a1dd6d8216e18a0012b2/ruby)

### noku

1. [Difference Of Squares](https://www.codewars.com/kata/558f9f51e85b46e9fa000025/ruby)
1. [Gigasecond](https://www.codewars.com/kata/53f99455573c064ad200010b/ruby)
1. [Scrabble Score](https://www.codewars.com/kata/558fa34727c2d274c10000ae/ruby)
1. [Slices of a Series of Digits](https://www.codewars.com/kata/53f9a36864b19d8be7000609/ruby)

### Dr Phil

1. [Angle Between Clock Hands](https://www.codewars.com/kata/543ddf69386034670d000c7d/ruby)
1. [Binary Genetic Algorithms](https://www.codewars.com/kata/526f35b9c103314662000007/ruby)
1. [The devil's chessboard](https://www.codewars.com/kata/544fb5dd24d7878bd10004d2/ruby)
1. [Trailing zeros in factorials, in any given integer base](https://www.codewars.com/kata/544483c6435206617a00012c/ruby)

### ZozoFouchtra

1. [FIRE and FURY](https://www.codewars.com/kata/59922ce23bfe2c10d7000057/ruby)
1. [Katastrophe!](https://www.codewars.com/kata/55a3cb91d1c9ecaa2900001b/ruby)
1. [Your Ride Is Here](https://www.codewars.com/kata/55491e9e50f2fc92f3000074/ruby)

### arwengu

1. [Decimals or groups of thousands??](https://www.codewars.com/kata/58379c3b51e3b680aa000164/ruby)
1. [\[Minecraft Series #1\] Steve wants to build a beacon pyramid](https://www.codewars.com/kata/5839cd780426f5d0ec00009a/ruby)
1. [\[Minecraft Series #3\] Lava is amazing!](https://www.codewars.com/kata/583a23d40cf946ec380002c2/ruby)
1. [\[Minecraft Series #4\] Lava is amazing, however...](https://www.codewars.com/kata/583a6b0b171f3a3c3f0003e3/ruby)

### nekokat

1. [Alex & snooker: points earned.](https://www.codewars.com/kata/58b96d99404be9187c000003/ruby)
1. [Alex & snooker: scores.](https://www.codewars.com/kata/58b28e5830473070e5000007/ruby)
1. [Simple Fun #190: Folding Paper](https://www.codewars.com/kata/58bfa1ea43fadb41840000b4/ruby)
1. [Simple Fun #198: Cake Slice](https://www.codewars.com/kata/58c8a41bedb423240a000007/ruby)

### Glyxerine

1. [ISBN-10 Validation](https://www.codewars.com/kata/51fc12de24a9d8cb0e000001/ruby)
1. [Interleaving Arrays](https://www.codewars.com/kata/523d2e964680d1f749000135/ruby)
1. [Mean Square Error](https://www.codewars.com/kata/51edd51599a189fe7f000015/ruby)
1. [Queue Battle](https://www.codewars.com/kata/5d617c2fa5e6a2001a369da2/ruby)

### ReganRyanNZ

1. [Base -2](https://www.codewars.com/kata/54c14c1b86b33df1ff000026/ruby)
1. [Hello new meta-class!](https://www.codewars.com/kata/59558556768165924500009d/ruby)
1. [Meta Mad Libs](https://www.codewars.com/kata/59260882a475b5d3e2000028/ruby)
1. [Unique(ish)](https://www.codewars.com/kata/595afed8c52e25d92c000072/ruby)

### CorsaiR

1. [Create a frame!](https://www.codewars.com/kata/5672f4e3404d0609ec00000a/ruby)
1. [Hangman](https://www.codewars.com/kata/567dbc875fc8f12b3900002c/ruby)
1. [Polynomial Class](https://www.codewars.com/kata/5272ad53b149fa71e400081f/ruby)

### ajLapid718

1. [Currency Conversion](https://www.codewars.com/kata/5a5c118380eba8a53d0000ce/ruby)
1. [Frequency Analysis With Buckets](https://www.codewars.com/kata/5ac95cb05624bac42e000005/ruby)
1. [High-Stakes Binary Blackjack](https://www.codewars.com/kata/59fd52b032b8b9abb200001d/ruby)
1. [Most Consecutive Zeros of a Binary Number](https://www.codewars.com/kata/59decdf40863c76ae3000080/ruby)

### pioraid

1. [Call Center Call Backs](https://www.codewars.com/kata/55c3e6472605d3f415000060/ruby)
1. [Convert integer to Whitespace format](https://www.codewars.com/kata/55b350026cc02ac1a7000032/ruby)
1. [Playing with cubes I](https://www.codewars.com/kata/55c0a79e20be94c91400014b/ruby)

### Javatlacati

1. [Anchorize me! ](https://www.codewars.com/kata/5722aeda785220c84900109b/ruby)
1. [Classic Hello World](https://www.codewars.com/kata/57036f007fd72e3b77000023/ruby)
1. [Make them bark!](https://www.codewars.com/kata/5535572c1de94ba2db0000f6/ruby)
1. [Printing Array elements with Comma delimiters](https://www.codewars.com/kata/56e2f59fb2ed128081001328/ruby)

### rails-kung-foo

1. [Generate UK Postcode](https://www.codewars.com/kata/55b51a889a6e76b24a000066/ruby)
1. [Your Mentors Film Library (Part 1)](https://www.codewars.com/kata/56017e16be7b7ab4ea000078/ruby)
1. [Your Mentors Film Library (Part 2)](https://www.codewars.com/kata/56055b7d81e4e2354e00000a/ruby)
1. [Your Mentors Film Library (Part 3)](https://www.codewars.com/kata/560a7310869363d853000061/ruby)

### dnolan

1. [Bocce](https://www.codewars.com/kata/55332880e679dd9cb3000081/ruby)
1. [Find Duplicates with String.match](https://www.codewars.com/kata/5532e9c750fa8cd12d000079/ruby)
1. [Weight of its Contents](https://www.codewars.com/kata/53921994d8f00b93df000bea/ruby)

### sergioet

1. [And the Mosckar goes to…](https://www.codewars.com/kata/56d1c62bdffdabacad000998/ruby)
1. [Credit Card Checker](https://www.codewars.com/kata/56d55dcdc87df58c81000605/ruby)
1. [List functions of an object  by length](https://www.codewars.com/kata/57067e00fb3008566300058a/ruby)

### boatmeme

1. [N-th Fibonacci](https://www.codewars.com/kata/522551eee9abb932420004a0/ruby)
1. [Pascal's Triangle](https://www.codewars.com/kata/5226eb40316b56c8d500030f/ruby)

### agram

1. [Grouped by commas](https://www.codewars.com/kata/5274e122fc75c0943d000148/ruby)
1. [Twisted Sum](https://www.codewars.com/kata/527e4141bb2ea5ea4f00072f/ruby)
1. [Yield to the Block](https://www.codewars.com/kata/5253d3a24f16f061cd000228/ruby)

### richardhsu

1. [Checkerboard Generation](https://www.codewars.com/kata/53dc08fa8a0c93229400023b/ruby)
1. [Remove Duplicates](https://www.codewars.com/kata/53e30ec0116393fe1a00060b/ruby)
1. [Sum Arrays](https://www.codewars.com/kata/53dc54212259ed3d4f00071c/ruby)

### craecke

1. [Exponent method](https://www.codewars.com/kata/5251f63bdc71af49250002d8/ruby)
1. [Incorrect division method](https://www.codewars.com/kata/54d1c59aba326343c80000e7/ruby)
1. [Integer to Musical Pitch Classes](https://www.codewars.com/kata/54d84dc118438a0eed000a42/ruby)

### chipit24

1. [Binary Coded Decimal](https://www.codewars.com/kata/5521d84b95c172461d0000a4/ruby)
1. [Matrix Trace](https://www.codewars.com/kata/55208f16ecb433c5c90001d2/ruby)
1. [Polybius Square](https://www.codewars.com/kata/56627b1d37bc4939ed00000b/ruby)

### SaladFork

1. [Inverting a Hash](https://www.codewars.com/kata/5b5604e26dc79e6832000101/ruby)
1. [Readable developer-friendly large numbers](https://www.codewars.com/kata/5b57a9bec19d96c0b80000c9/ruby)
1. [Text Door Neighbors - Phone Keypad](https://www.codewars.com/kata/5d5300a06b760900018d1b25/ruby)

### rohitpaulk

1. [Befunge Interpreter](https://www.codewars.com/kata/526c7b931666d07889000a3c/ruby)
1. [Choose featured projects for Gratipay's homepage!](https://www.codewars.com/kata/591b9c07266a3164c90001fe/ruby)
1. [Give me my booleans, Mr. Hash!](https://www.codewars.com/kata/5547d1576ab6fc7cda000096/ruby)

### benzrf

1. [Command-line Option Parser](https://www.codewars.com/kata/5280f37d2687a6a9f2000b64/ruby)
1. [Counterfeiting](https://www.codewars.com/kata/527c3755bb2890568500000d/ruby)
1. [Instant Runoff Voting](https://www.codewars.com/kata/52996b5c99fdcb5f20000004/ruby)

### mcelearr

1. [Decoding a message](https://www.codewars.com/kata/565b9d6f8139573819000056/ruby)
1. [Gone fishin'](https://www.codewars.com/kata/55a039a550415754cb000040/ruby)
1. [To buy or not to buy](https://www.codewars.com/kata/569a3221d69a2b6ee4000060/ruby)

### GeorgeSeeger

1. [Convert Symbol to Array](https://www.codewars.com/kata/580b3efd43a6be90aa000104/ruby)
1. [Deal a Shuffled Deck of Cards](https://www.codewars.com/kata/5810ad962b321bac8f000178/ruby)
1. [Rotate Rectangles By 45 Degree Jumps](https://www.codewars.com/kata/58f3a892f4447fe222000021/ruby)

### maipatana

1. [From..To..Series #7: from sentence to camelCase. Can you convert it?](https://www.codewars.com/kata/58097ae96037b88f57000105/ruby)
1. [Multiplication table](https://www.codewars.com/kata/534d2f5b5371ecf8d2000a08/ruby)
1. [Zero Terminated Sum](https://www.codewars.com/kata/5a2d70a6f28b821ab4000004/ruby)

### alexpop

1. [Bits Battle](https://www.codewars.com/kata/58856a06760b85c4e6000055/ruby)
1. [Injection](https://www.codewars.com/kata/588c83e96a297f643a00001b/ruby)
1. [SHA-256 Cracker](https://www.codewars.com/kata/587f0abdd8730aafd4000035/ruby)

### Antiokus314

1. [Abstract Model Magic](https://www.codewars.com/kata/54f6a06f5133754696000669/ruby)
1. [Chain me](https://www.codewars.com/kata/54fb853b2c8785dd5e000957/ruby)
1. [Memoized Fibonacci](https://www.codewars.com/kata/529adbf7533b761c560004e5/ruby)

### KSTNR

1. [Cats in hats](https://www.codewars.com/kata/57b5907920b104772c00002a/ruby)
1. [Help Bob count letters and digits.](https://www.codewars.com/kata/5738f5ea9545204cec000155/ruby)
1. [Volume of a Cuboid](https://www.codewars.com/kata/58261acb22be6e2ed800003a/ruby)

### Roy Gardiner

1. [Represent a number in words, e.g. '1' => 'one'](https://www.codewars.com/kata/531ef65d04da00d637000531/ruby)
1. [Search for letters](https://www.codewars.com/kata/52dbae61ca039685460001ae/ruby)
1. [Simple string validation](https://www.codewars.com/kata/5320399563dc3e63460003b5/ruby)

### Chrono79

1. [Making Copies](https://www.codewars.com/kata/53d2697b7152a5e13d000b82/ruby)
1. [Stacked Balls - 2D](https://www.codewars.com/kata/5bb804397274c772b40000ca/ruby)
1. [Stacked Balls - 3D (square base)](https://www.codewars.com/kata/5bb493932ce53339dc0000c2/ruby)

### kkavita92

1. [Code Breaker #1](https://www.codewars.com/kata/5907856bcece22eb6b000099/ruby)
1. [What comes after?](https://www.codewars.com/kata/590f5b4a7bbb3e246000007d/ruby)

### phaul

1. [Chess - Pawn move generator](https://www.codewars.com/kata/59858fbd480e9bc3c400006f/ruby)
1. [Iterate function](https://www.codewars.com/kata/59b7b7f0623654c2ce000021/ruby)
1. [Recipe DSL](https://www.codewars.com/kata/581a65e83280d61ccb000877/ruby)

### Fluffy

1. [Statistics Algorithm - Calculate Mean](https://www.codewars.com/kata/514a7bb557cdc630ab00001d/ruby)
1. [Statistics Algorithm - Calculate Sample Space](https://www.codewars.com/kata/514a851457cdc630ab00002c/ruby)

### prestidigitation

1. [Convert a linked list to a string](https://www.codewars.com/kata/582c297e56373f0426000098/ruby)
1. [Mutual Recursion](https://www.codewars.com/kata/53a1eac7e0afd3ad3300008b/ruby)

### AJFarmar

1. [Draw a Circle.](https://www.codewars.com/kata/59c804d923dacc6c41000004/ruby)
1. [Pull your words together, man!](https://www.codewars.com/kata/59ad7d2e07157af687000070/ruby)

### lunitik

1. [Duplicate Arguments](https://www.codewars.com/kata/520d9c27e9940532eb00018e/ruby)
1. [Hash.flattened_keys](https://www.codewars.com/kata/521a849a05dd182a09000043/ruby)

### lokulin

1. [Cartesian coordinates from degree angle](https://www.codewars.com/kata/555f43d8140a6df1dd00012b/ruby)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/ruby)

### matstc

1. [Arrh, grabscrab!](https://www.codewars.com/kata/52b305bec65ea40fe90007a7/ruby)
1. [Readability is King](https://www.codewars.com/kata/52b2cf1386b31630870005d4/ruby)

### vgrichina

1. [Reverse linked list](https://www.codewars.com/kata/52f6be83172a8ba0be000342/ruby)
1. [Reverse polish notation calculator](https://www.codewars.com/kata/52f78966747862fc9a0009ae/ruby)

### CrowdHailer

1. [Hyper Sphere](https://www.codewars.com/kata/52de9bd621c71b919c000592/ruby)
1. [Palindromes Below](https://www.codewars.com/kata/530d0298e09e54a3620006c2/ruby)

### alessandrodalbello

1. [Simple card game](https://www.codewars.com/kata/53417de006654f4171000587/ruby)
1. [Thinking & Testing : Incomplete string](https://www.codewars.com/kata/56d9292cc11bcc3629000533/ruby)

### rsalgado

1. [Binary multiple of 3](https://www.codewars.com/kata/54de279df565808f8b00126a/ruby)
1. [Goldbach's Conjecture](https://www.codewars.com/kata/537ba77315ddd92659000fec/ruby)

### hagi

1. [Sherlock on numbers](https://www.codewars.com/kata/53b5e7d59c1553a0b40007f3/ruby)
1. [Sherlock on pockets](https://www.codewars.com/kata/53bb1201392478fefc000746/ruby)

### msg7086

1. [Colorful Number](https://www.codewars.com/kata/5441310626bc6a1e61000f2c/ruby)
1. [Print a Matrix in Spiral Form](https://www.codewars.com/kata/5441c2f15139c21eea00043d/ruby)

### Laurynas Lazauskas

1. [Keypad horror](https://www.codewars.com/kata/5572392fee5b0180480001ae/ruby)

### Tavio

1. [Integer division](https://www.codewars.com/kata/567cd2664b9255bfeb000001/ruby)
1. [Taxicab numbers](https://www.codewars.com/kata/5692d86f0b4a2736cd000030/ruby)

### sebaas

1. [Kids and candies](https://www.codewars.com/kata/56cca888a9d0f25985000036/ruby)

### donaldsebleung

1. [Esolang Interpreters #1 - Introduction to Esolangs and My First Interpreter (MiniStringFuck)](https://www.codewars.com/kata/586dd26a69b6fd46dd0000c0/ruby)
1. [The Prediction](https://www.codewars.com/kata/52672d961283975bd70002b0/ruby)

### Tokariev Serhii

1. [Shift Left](https://www.codewars.com/kata/5bdc191306a8a678f6000187/ruby)
1. [Vowel Recognition](https://www.codewars.com/kata/5bed96b9a68c19d394000b1d/ruby)

### JohanWiltink

1. [Largest product in a series](https://www.codewars.com/kata/529872bdd0f550a06b00026e/ruby)
1. [Next polydivisible number](https://www.codewars.com/kata/5e4a1a43698ef0002d2a1f73/ruby)

### user9935269

1. [Knapsack Part 1 - The Greedy Solution](https://www.codewars.com/kata/53ffbba24e9e1408ee0008fd/ruby)
1. [Physics - Mechanics - Atwood Machines in Series](https://www.codewars.com/kata/5408d81ccd2e25dc0b000d28/ruby)

### Unihedron

1. [Completed Mahjong Hands](https://www.codewars.com/kata/5a51bd11b7e2a95b2b000d99/ruby)
1. [Cryptic Cave: Episode 1](https://www.codewars.com/kata/5a5c5a1ab3bfa8728d00008d/ruby)

### pjfranzini

1. [Matrix Determinant](https://www.codewars.com/kata/52a382ee44408cea2500074c/ruby)
1. [Triple Trouble](https://www.codewars.com/kata/52aa64378d8ac51ec8000efb/ruby)

### BurstNova

1. [Friday the 13th Part 1](https://www.codewars.com/kata/5925acf31a9825d616000e74/ruby)
1. [The Greatest Warrior](https://www.codewars.com/kata/5941c545f5c394fef900000c/ruby)

### ggmoy

1. [Break the pieces](https://www.codewars.com/kata/527fde8d24b9309d9b000c4e/ruby)
1. [Tiny Three-Pass Compiler](https://www.codewars.com/kata/5265b0885fda8eac5900093b/ruby)

### tansaku

1. [Evaluate mathematical expression](https://www.codewars.com/kata/52a78825cdfc2cfc87000005/ruby)
1. [Linear Regression with One Variable](https://www.codewars.com/kata/556d55f46dbb07a5e900006c/ruby)

### cgthornt

1. [Hash With Indifferent Access](https://www.codewars.com/kata/537e8cbc53efd983c10001be/ruby)
1. [Roles and Permissions](https://www.codewars.com/kata/53640a429c51d5d89f000770/ruby)

### hassanmir92

1. [Extract Transform Load](https://www.codewars.com/kata/55f7e235d32a0f1cb700002d/ruby)
1. [Series](https://www.codewars.com/kata/55f99f3749fa83a89d000031/ruby)


### TheodoreDOttavio

1. [Car salesmen talk too much](https://www.codewars.com/kata/57ed6632bd793e3d280003b4/ruby)
1. [Shady Sam's Special Sweet Scented Candles](https://www.codewars.com/kata/57ee304a7b45eff6d60001e6/ruby)

### Leadboy

1. [Array Condenser Step Calculator](https://www.codewars.com/kata/59679d0c12f21f683f000afb/ruby)
1. [Counting Digits](https://www.codewars.com/kata/5d41d87bb29859002690d4fd/ruby)


### daveallie

1. [Fat Ninjas](https://www.codewars.com/kata/5c2f9d95fea5323cee220bfc/ruby)
1. [Galaxy Getaway](https://www.codewars.com/kata/5c2ff3fed3ed20313fd68a92/ruby)


### JoshBrodieNZ

1. [Don't rely on luck.](https://www.codewars.com/kata/5268af3872b786f006000228/ruby)
1. [Method Lockdown](https://www.codewars.com/kata/52788a9ae42add6b13000653/ruby)


### binarymason

1. [Brute Forcing a Password](https://www.codewars.com/kata/56be52e9c5dc03d97e001e22/ruby)
1. [Convert a Hashy String to a Hash](https://www.codewars.com/kata/57df097c1dbd8f971500003f/ruby)


### SnooperSnayk

1. [Given an array of numbers, which are perfect squares?](https://www.codewars.com/kata/53227465e4d01b5d5200011e/ruby)
1. [Rubyfunge Interpreter ](https://www.codewars.com/kata/54cbc7c4424fa85fe5000164/ruby)


### troglodite

1. [Approximate e](https://www.codewars.com/kata/530a59904beff5e6bc000046/ruby)
1. [Welcome to the City](https://www.codewars.com/kata/5302d846be2a9189af0001e4/ruby)


### zenAndroid

1. [Arithmetic List!](https://www.codewars.com/kata/541da001259d9ca85d000688/ruby)


### ozim

1. [Prepare for the Easter!](https://www.codewars.com/kata/549d55b1c36a0251ea000780/ruby)
1. [Power of 4](https://www.codewars.com/kata/544d114f84e41094a9000439/ruby)


### baaart

1. [Arithmetic sequence -  sum of n elements](https://www.codewars.com/kata/55cb0597e12e896ab6000099/ruby)
1. [Geometric sequence -  sum of all elements](https://www.codewars.com/kata/55cb000321ca31039e00007d/ruby)


### Drymonade

1. [From-To-Step Sequence Generator](https://www.codewars.com/kata/56459c0df289d97bd7000083/ruby)
1. [Well efficiency calculator](https://www.codewars.com/kata/5649b9f069dacef88400005e/ruby)


### nyi

1. [Internal Scrambler](https://www.codewars.com/kata/5719366a9906aff0ee000ecc/ruby)
1. [Magic Sum of 3s](https://www.codewars.com/kata/57193a349906afdf67000f50/ruby)


### nza

1. [Basic Math (Add or Subtract)](https://www.codewars.com/kata/5809b62808ad92e31b000031/ruby)
1. [Count letters in string](https://www.codewars.com/kata/5808ff71c7cfa1c6aa00006d/ruby)


### dinglemouse

1. [Cogs](https://www.codewars.com/kata/59e1b9ce7997cbecb9000014/ruby)
1. [Connect the Dots](https://www.codewars.com/kata/5d6a11ab2a1ef8001dd1e817/ruby)


### fizis

1. [Christmas Day](https://www.codewars.com/kata/52af9d951f5a1298b2000170/ruby)
1. [Simple Sentences](https://www.codewars.com/kata/5297bf69649be865e6000922/ruby)


### thatrubylove

1. [A functional deck of cards....](https://www.codewars.com/kata/535742c7e727388cdc000297/ruby)
1. [Lambdas as a mechanism for Open/Closed](https://www.codewars.com/kata/53574972e727385ad10002ca/ruby)


### mariohernandezv

1. [Simple transposition](https://www.codewars.com/kata/57a153e872292d7c030009d4/ruby)
1. [Simple transposition class](https://www.codewars.com/kata/57a20f88e298a7fd49000bd8/ruby)


### jdonor

1. [Check if binary tree is balanced](https://www.codewars.com/kata/5a8dcb1757c562350100016c/ruby)
1. [Find kth to last element of singly-linked list](https://www.codewars.com/kata/5a8de339fd5777ebab000173/ruby)

### Others

1. [Pirates!! Are the Cannons ready!??](https://www.codewars.com/kata/5748a883eb737cab000022a6/ruby)
1. [Remove Odd Hashes](https://www.codewars.com/kata/521d8d1a123ebb5a8900008a/ruby)
1. [Palindrome chain length](https://www.codewars.com/kata/525f039017c7cd0e1a000a26/ruby)
1. [Line Type Parser](https://www.codewars.com/kata/5265a8beff1d1500a30005e9/ruby)
1. [The Power of Exponents](https://www.codewars.com/kata/53270633b7320eeb0500031d/ruby)
1. [Orthogonal Vectors](https://www.codewars.com/kata/53670c5867e9f2222f000225/ruby)
1. [Delta Bits](https://www.codewars.com/kata/538948d4daea7dc4d200023f/ruby)
1. [Credit Card Mask](https://www.codewars.com/kata/5412509bd436bd33920011bc/ruby)
1. [The dropWhile Function](https://www.codewars.com/kata/54f9c37106098647f400080a/ruby)
1. [Count the Ones](https://www.codewars.com/kata/5519e930cd82ff8a9a000216/ruby)
1. [Candy problem](https://www.codewars.com/kata/55466644b5d240d1d70000ba/ruby)
1. [Figure Out the Notes](https://www.codewars.com/kata/5602e85d255e3240c2000024/ruby)
1. [80's Kids #2: Help ALF Find His Spaceship](https://www.codewars.com/kata/5660aa3d5e011dfd6e000063/ruby)
1. [Genetic Algorithm Series - #3 Crossover](https://www.codewars.com/kata/567d71b93f8a50f461000019/ruby)
1. [Array of all primes up to number N](https://www.codewars.com/kata/56ce75f63ae564179200211c/ruby)
1. [Credit card issuer checking](https://www.codewars.com/kata/5701e43f86306a615c001868/ruby)
1. [Powers of 3](https://www.codewars.com/kata/57be674b93687de78c0001d9/ruby)
1. [Pluralization](https://www.codewars.com/kata/57fe7ea808d102a2ba000edd/ruby)
1. [Coding Meetup #1 - Higher-Order Functions Series - Count the number of JavaScript developers coming from Europe](https://www.codewars.com/kata/582746fa14b3892727000c4f/ruby)
1. [Coding Meetup #2 - Higher-Order Functions Series - Greet developers](https://www.codewars.com/kata/58279e13c983ca4a2a00002a/ruby)
1. [Coding Meetup #4 - Higher-Order Functions Series - Find the first Python developer](https://www.codewars.com/kata/5827bc50f524dd029d0005f2/ruby)
1. [Magic Three](https://www.codewars.com/kata/588622835d173135b7000103/ruby)
1. [Do you know how to make Query String?](https://www.codewars.com/kata/595249fc10b69f4f7a000003/ruby)
1. [STRING-ASCII_STRING??](https://www.codewars.com/kata/5abbb33396194245d5000161/ruby)
1. [Life of Possibilities](https://www.codewars.com/kata/514a17e911ea4fb54200005a/ruby)
1. [Strip Url Params](https://www.codewars.com/kata/51646de80fd67f442c000013/ruby)
1. [Calculate Hypotenuse of Right-angled Triangle](https://www.codewars.com/kata/525a3d6b85a9a47fcf00055a/ruby)
1. [Good vs Evil](https://www.codewars.com/kata/52761ee4cffbc69732000738/ruby)
1. [Who has the most money?](https://www.codewars.com/kata/528d36d7cc451cd7e4000339/ruby)
1. [Pascal's Triangle #2](https://www.codewars.com/kata/52945ce49bb38560fe0001d9/ruby)
1. [Dreidel dreidel](https://www.codewars.com/kata/52b013920b1d45c8b4000355/ruby)
1. [Adding ordinal indicator suffixes to numbers](https://www.codewars.com/kata/52dca71390c32d8fb900002b/ruby)
1. [Sort sentence pseudo-alphabetically](https://www.codewars.com/kata/52dffa05467ee54b93000712/ruby)
1. [Atbash Cipher Helper](https://www.codewars.com/kata/52f2f5ecc807c0ab1a00001a/ruby)
1. [Palindrome for your Dome](https://www.codewars.com/kata/53046ceefe87e4905e00072a/ruby)
1. [Big to Little Endian](https://www.codewars.com/kata/5369997d56eb45c602000161/ruby)
1. [Evil Autocorrect Prank](https://www.codewars.com/kata/538ae2eb7a4ba8c99b000439/ruby)
1. [What adds up](https://www.codewars.com/kata/53cce49fdf221844de0004bd/ruby)
1. [Bracket Duplicates](https://www.codewars.com/kata/5411c4205f3a7fd3f90009ea/ruby)
1. [Wind component calculation](https://www.codewars.com/kata/542c1a6b25808b0e2600017c/ruby)
1. [House of cards](https://www.codewars.com/kata/543abbc35f0461d28f000c11/ruby)
1. [Ping-Pong service problem](https://www.codewars.com/kata/544bdc2ec29fb3456e00064a/ruby)
1. [Run-length encoding](https://www.codewars.com/kata/546dba39fa8da224e8000467/ruby)
1. [NATO Phonetic Alphabet Ruby](https://www.codewars.com/kata/548113c7d68e97048a00026a/ruby)
1. [Triangular matrices.](https://www.codewars.com/kata/551602850cc0afa0a60000e6/ruby)
1. [Triangle number check](https://www.codewars.com/kata/557e8a141ca1f4caa70000a6/ruby)
1. [Enigeliisohe too Eniigeeliiisoohee Toroanisoliatooro](https://www.codewars.com/kata/55a5d97d81a010881800004a/ruby)
1. [Crack the Encrypted Email](https://www.codewars.com/kata/55ff2ca7d49961915600000e/ruby)
1. [Next level string padding](https://www.codewars.com/kata/56f3ca069821793533000a3a/ruby)
1. [Backspaces in string](https://www.codewars.com/kata/5727bb0fe81185ae62000ae3/ruby)
1. [Let's flat them out](https://www.codewars.com/kata/572cc218aedd20cc83000679/ruby)
1. [Doors in the school](https://www.codewars.com/kata/57c15d314677bb2bd4000017/ruby)
1. [0 to 100, real quick!](https://www.codewars.com/kata/57d0dd58eca260728900140d/ruby)
1. [DotNotation Transformer](https://www.codewars.com/kata/580115e197917fe18c000027/ruby)
1. [The Wolf of Wall Street](https://www.codewars.com/kata/58341551565e129399000460/ruby)
1. [Unique Strings](https://www.codewars.com/kata/586c7cd3b98de02ef60001ab/ruby)
1. [Reversing Euclid's GCD. Parameters out of results](https://www.codewars.com/kata/58cd7f6914e656400100005a/ruby)
1. [Keith Numbers](https://www.codewars.com/kata/590e4940defcf1751c000009/ruby)
1. [IBAN Validator](https://www.codewars.com/kata/5990b52710038aa522000010/ruby)
1. [Pythagorean Triplets](https://www.codewars.com/kata/59c32c609f0cbce0ea000073/ruby)
1. [Vonhyou's Math Class!](https://www.codewars.com/kata/5a5191208803859da10001a7/ruby)
1. [Squares in a Rectangle](https://www.codewars.com/kata/5a62da60d39ec5d947000093/ruby)
1. [Read a UPC/Barcode](https://www.codewars.com/kata/5b7dfd8cbfae24e5f200004d/ruby)
1. [Word Segmentation: MaxMatch](https://www.codewars.com/kata/5be350bcce5afad8020000d6/ruby)
1. [Where my anagrams at?](https://www.codewars.com/kata/523a86aa4230ebb5420001e1/ruby)
1. [Rotate an array matrix](https://www.codewars.com/kata/525a566985a9a47bc8000670/ruby)
1. [My smallest code interpreter (aka Brainf**k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/ruby)
1. [Greed is Good](https://www.codewars.com/kata/5270d0d18625160ada0000e4/ruby)
1. [Email Validation](https://www.codewars.com/kata/52711e5cc961c233d0000048/ruby)
1. [Convert PascalCase string into snake_case](https://www.codewars.com/kata/529b418d533b76924600085d/ruby)
1. [Can you get the loop ?](https://www.codewars.com/kata/52a89c2ea8ddc5547a000863/ruby)
1. [#Hashtag](https://www.codewars.com/kata/52ae2db783f47875d0000064/ruby)
1. [Trip Checker](https://www.codewars.com/kata/52ee76fdf5f13567000005ae/ruby)
1. [Tree Reconstruction](https://www.codewars.com/kata/52f56c2be248dfbdc6000f87/ruby)
1. [Blackjack Scorer](https://www.codewars.com/kata/534ffb35edb1241eda0015fe/ruby)
1. [Integer to English](https://www.codewars.com/kata/53c94a82689f84c2dd00007d/ruby)
1. [Cycle Detection: Floyd's The  Tortoise and the The Hare](https://www.codewars.com/kata/5416f1b54c24607e4c00069f/ruby)
1. [self_converge](https://www.codewars.com/kata/54ab259e15613ce0c8001bab/ruby)
1. [Earliest Occurring Unique Value  in Stream](https://www.codewars.com/kata/5567a3eec36c96a414000060/ruby)
1. [Endianness Conversion](https://www.codewars.com/kata/56f2dd31e40b7042ad001026/ruby)
1. [Quipu Calculator](https://www.codewars.com/kata/57eada2fccc3b8b66100002e/ruby)
1. [Fouriest transformation](https://www.codewars.com/kata/59e1254d0863c7808d0000ef/ruby)
1. [Most frequently used words in a text](https://www.codewars.com/kata/51e056fe544cf36c410000fb/ruby)
1. [Snail](https://www.codewars.com/kata/521c2db8ddc89b9b7a0000c1/ruby)
1. [The observed PIN](https://www.codewars.com/kata/5263c6999e0f40dee200059d/ruby)
1. [Sort binary tree by levels](https://www.codewars.com/kata/52bef5e3588c56132c0003bc/ruby)
1. [Carmichael function](https://www.codewars.com/kata/53c92d34689f84a2d5000e48/ruby)
1. [Recover a secret string from random triplets](https://www.codewars.com/kata/53f40dff5f9d31b813000774/ruby)
1. [Pyramid Slide Down](https://www.codewars.com/kata/551f23362ff852e2ab000037/ruby)
1. [Find all possible number combos that sum to a number](https://www.codewars.com/kata/555b1890a75b930e63000023/ruby)
1. [Longest Common Subsequence (Performance version)](https://www.codewars.com/kata/593ff8b39e1cc4bae9000070/ruby)
1. [Calculator](https://www.codewars.com/kata/5235c913397cbf2508000048/ruby)
1. [Rail Fence Cipher:  Encoding and Decoding ](https://www.codewars.com/kata/58c5577d61aefcf3ff000081/ruby)
1. [Knight's Attack! ](https://www.codewars.com/kata/58e6d83e19af2cb8840000b5/ruby)
1. [Decode the Morse code, for real](https://www.codewars.com/kata/54acd76f7207c6a2880012bb/ruby)
1. [Count the likes](https://www.codewars.com/kata/5532686f0408dfe458000117/ruby)
1. [Cable Matching Problem](https://www.codewars.com/kata/5549dea83e7e6cda420000c4/ruby)
1. [Synchonizing records](https://www.codewars.com/kata/577176fc533ac2530100029d/ruby)
1. [counting in dot notation](https://www.codewars.com/kata/5f243837ff32c40015fd363c/ruby)
1. [Count IPv6 Addresses (ruby only)](https://www.codewars.com/kata/52887a962021f9bbfe000009/ruby)
1. [Create a linked list class and its methods](https://www.codewars.com/kata/536350c4c43aa788aa000cdd/ruby)
1. [German Unicode Characters to ASCII Equivalents](https://www.codewars.com/kata/54c6b5de791878e85b00077d/ruby)
1. [Date Range Formatter](https://www.codewars.com/kata/5511e549f237b10811000954/ruby)
1. [Texas Hold'em Poker](https://www.codewars.com/kata/5552e59cb8e6283701000047/ruby)
1. [Reverse word order in place.](https://www.codewars.com/kata/55b5945c54b4010dcc000024/ruby)
1. [Best GF (Guardian Force) junctions based on compatibility](https://www.codewars.com/kata/5611a112f296612fe300003c/ruby)
1. [Playfair cipher](https://www.codewars.com/kata/562d18d5e661819ead000008/ruby)
1. [Palindromes](https://www.codewars.com/kata/563006c01af445d0940000c0/ruby)
1. [Word proposals](https://www.codewars.com/kata/5674c663b58ed4b655000018/ruby)
1. [Square Root Games](https://www.codewars.com/kata/56fb5fd91f5a93a5480001ff/ruby)
1. [Mahjong II: Is this complex set a winning set?](https://www.codewars.com/kata/56fd0d6445040066b4001e04/ruby)
1. [Dependency check](https://www.codewars.com/kata/5807e2a162ceb048b300012d/ruby)
1. [Clock hands angle](https://www.codewars.com/kata/58ec3e6f5741db935b0000aa/ruby)
1. [How many dots are covered](https://www.codewars.com/kata/590c6a479f4b9f28e6000084/ruby)
1. [Rep The Set, Gotta Rep The Power Set](https://www.codewars.com/kata/5982531a6463ffa940000005/ruby)
1. [Count the number of instances of three identical digits on a four-digit digital  clock](https://www.codewars.com/kata/5f2ccaf7e568cf00016b72e9/ruby)
1. [Connecting Linked Lists](https://www.codewars.com/kata/6030242fbf2b26002cda69c4/ruby)
1. [Basic variable assignment](https://www.codewars.com/kata/50ee6b0bdeab583673000025/ruby)
1. [Push a hash/an object into array](https://www.codewars.com/kata/527b3cd0492b6b15250060af/ruby)
1. [Incorrect array_remove method](https://www.codewars.com/kata/56f282ec9cf0284f5e0005f2/ruby)
1. [Failed Sort - Bug Fixing #4](https://www.codewars.com/kata/55c7f90ac8025ebee1000062/ruby)
1. [Broken Collatz](https://www.codewars.com/kata/57e8c68c97a05990b10000c3/ruby)
1. [Not very secure](https://www.codewars.com/kata/526dbd6c8c0eb53254000110/ruby)
1. [Gravity Flip](https://www.codewars.com/kata/5f70c883e10f9e0001c89673/ruby)
1. [Find the max depth in an array](https://www.codewars.com/kata/540f550ebfd623e28b000cd3/ruby)
1. [Number of Rectangles in a Grid](https://www.codewars.com/kata/556cebcf7c58da564a000045/ruby)
1. [Slamming Lockers](https://www.codewars.com/kata/55a5085c1a3d379fbb000062/ruby)
1. [Thinking & Testing : Uniq or not Uniq](https://www.codewars.com/kata/56d949281b5fdc7666000004/ruby)
1. [5 without alphanums!!!](https://www.codewars.com/kata/5a751a31373c2e645b000096/ruby)
1. [Player Contact Manager](https://www.codewars.com/kata/5b203de891c7469b520000b4/ruby)
1. [Hard Time Bomb](https://www.codewars.com/kata/52532cc8e9ea83b89b000008/ruby)
1. [Feynman's square question](https://www.codewars.com/kata/551186edce486caa61000f5c/ruby)
1. [Mysterious function](https://www.codewars.com/kata/55217af7ecb43366f8000f76/ruby)
1. [Sum #1](https://www.codewars.com/kata/58733d9b0e9cf3a824000050/ruby)
1. [Mr. Safety's treasures](https://www.codewars.com/kata/592c1dfb912f22055b000099/ruby)
1. [XOR string reduction](https://www.codewars.com/kata/5ad6e5bdb0e8d46b4500201a/ruby)
1. [Button sequences](https://www.codewars.com/kata/5bec507e1ab6db71110001fc/ruby)
1. [Towers of Hanoi](https://www.codewars.com/kata/52f3cbc295d6bf9c3d00241b/ruby)
1. [Luck check](https://www.codewars.com/kata/5314b3c6bb244a48ab00076c/ruby)
1. [Cheating a bit...](https://www.codewars.com/kata/536cce5f49aa8b3648000b52/ruby)
1. [A Chain adding function](https://www.codewars.com/kata/539a0e4d85e3425cb0000a88/ruby)
1. [Did I Finish my Sudoku?](https://www.codewars.com/kata/53db96041f1a7d32dc0004d2/ruby)
1. [Base64 Numeric Translator](https://www.codewars.com/kata/5632e12703e2037fa7000061/ruby)
1. [Find the code and open the safe](https://www.codewars.com/kata/57a369307cb1f385230002e2/ruby)
1. [Sting like a bee, float like a sponge?](https://www.codewars.com/kata/52962fcbdbad8fa3c900076a/ruby)
1. [Path Finder #4: where are you?](https://www.codewars.com/kata/5a0573c446d8435b8e00009f/ruby)
1. [Ruby’s Eleven](https://www.codewars.com/kata/5309441451e700dea00000f4/ruby)
1. [6 By 6 Skyscrapers](https://www.codewars.com/kata/5679d5a3f2272011d700000d/ruby)
1. [Haskellish Syntax](https://www.codewars.com/kata/59a8dda8dbe3b0b6f700008d/ruby)
1. [Guess the Passtune](https://www.codewars.com/kata/52bcdbd3b290b15cbc00063c/ruby)
1. [The cross-stitch Kata](https://www.codewars.com/kata/556c138a49403cb0b30000c8/ruby)
1. [stripper_namer](https://www.codewars.com/kata/5453101cc8e60b804f002113/ruby)
1. [Natural Language Calculator](https://www.codewars.com/kata/56e0c242ef935682280004cf/ruby)
1. [Easy hacking #1](https://www.codewars.com/kata/58dba98cfe181abb0b000015/ruby)
1. [Triangular Peg Solitaire Solver](https://www.codewars.com/kata/5b4c2d19bdd0746b4e000127/ruby)
1. [Improving hashes.](https://www.codewars.com/kata/52c974a26e511108a70001cf/ruby)
1. [Grader](https://www.codewars.com/kata/53d16bd82578b1fb5b00128c/ruby)
1. [Counting sheep...](https://www.codewars.com/kata/54edbc7200b811e956000556/ruby)
1. [Are arrow functions odd?](https://www.codewars.com/kata/559f80b87fa8512e3e0000f5/ruby)
1. [Who ate the cookie?](https://www.codewars.com/kata/55a996e0e8520afab9000055/ruby)
1. [Grasshopper - Messi Goals](https://www.codewars.com/kata/55ca77fa094a2af31f00002a/ruby)
1. [Compare within margin](https://www.codewars.com/kata/56453a12fcee9a6c4700009c/ruby)
1. [Add new item (collections are passed by reference)](https://www.codewars.com/kata/566dc05f855b36a031000048/ruby)
1. [Remove First and Last Character Part Two](https://www.codewars.com/kata/570597e258b58f6edc00230d/ruby)
1. [Merging sorted integer arrays (without duplicates)](https://www.codewars.com/kata/573f5c61e7752709df0005d2/ruby)
1. [Thinkful - Number Drills: Blue and red marbles](https://www.codewars.com/kata/5862f663b4e9d6f12b00003b/ruby)
1. [Ensure question](https://www.codewars.com/kata/5866fc43395d9138a7000006/ruby)
1. [Who is going to pay for the wall?](https://www.codewars.com/kata/58bf9bd943fadb2a980000a7/ruby)
1. [Help the Elite Squad of Brazilian forces BOPE](https://www.codewars.com/kata/5ab52526379d20736b00000e/ruby)
1. [Area or Perimeter](https://www.codewars.com/kata/5ab6538b379d20ad880000ab/ruby)
1. [Ruby Metaprogramming 101 - Dynamic Method Calls](https://www.codewars.com/kata/5ce55047cb83dc0024cfadc6/ruby)
1. [No Modulo](https://www.codewars.com/kata/521fd22c15fe6ad91d0001f0/ruby)
1. [Flatten](https://www.codewars.com/kata/5250a89b1625e5decd000413/ruby)
1. [Power of two](https://www.codewars.com/kata/534d0a229345375d520006a0/ruby)
1. [Re-open class](https://www.codewars.com/kata/53d628de83db278fb1000710/ruby)
1. [We Have Liftoff](https://www.codewars.com/kata/53d6387b83db278202000802/ruby)
1. [Last](https://www.codewars.com/kata/541629460b198da04e000bb9/ruby)
1. [greetings with First Name AND Last Name](https://www.codewars.com/kata/54582f970a80d2ca46000f25/ruby)
1. [Lazily executing a function](https://www.codewars.com/kata/5458d4d2cbae2a9438000389/ruby)
1. [Next birth-day of the week finder](https://www.codewars.com/kata/547336f44481cf5ecc000dde/ruby)
1. [Find sum of top-left to bottom-right diagonals](https://www.codewars.com/kata/5497a3c181dd7291ce000700/ruby)
1. [sum_eq_n?](https://www.codewars.com/kata/54b68c9f48245d382a000f2a/ruby)
1. [Center of the Matrix](https://www.codewars.com/kata/54c91b5228ec4c3b5900036e/ruby)
1. [Converting integer to currency format](https://www.codewars.com/kata/54e9554c92ad5650fe00022b/ruby)
1. [Big Factorial](https://www.codewars.com/kata/54f0d5447872e8ce9f00013d/ruby)
1. [Do you speak retsec?](https://www.codewars.com/kata/5516ab668915478845000780/ruby)
1. [Russian postal code checker](https://www.codewars.com/kata/552e45cc30b0dbd01100001a/ruby)
1. [Parsing Commandline Arguments](https://www.codewars.com/kata/55538e3de348a57f7e000076/ruby)
1. [Find Duplicates ](https://www.codewars.com/kata/5558cc216a7a231ac9000022/ruby)
1. [Counting Array Elements](https://www.codewars.com/kata/5569b10074fe4a6715000054/ruby)
1. [Help the Fruit Guy](https://www.codewars.com/kata/557af4c6169ac832300000ba/ruby)
1. [Is n divisible by (...)?](https://www.codewars.com/kata/558ee8415872565824000007/ruby)
1. [Capitals first!](https://www.codewars.com/kata/55c353487fe3cc80660001d4/ruby)
1. [Trigrams](https://www.codewars.com/kata/55d8dc4c8e629e55dc000068/ruby)
1. [Filter Coffee](https://www.codewars.com/kata/56069d0c4af7f633910000d3/ruby)
1. [Array comparator](https://www.codewars.com/kata/561046a9f629a8aac000001d/ruby)
1. [Quicksum](https://www.codewars.com/kata/569924899aa8541eb200003f/ruby)
1. [Simple template](https://www.codewars.com/kata/56ae72854d005c7447000023/ruby)
1. [Translate anything into French !](https://www.codewars.com/kata/57238e345b21bb8c4b0000fc/ruby)
1. [Integer Difference](https://www.codewars.com/kata/57741d8f10a0a66915000001/ruby)
1. [Sum squares of numbers in list that may contain more lists](https://www.codewars.com/kata/57882daf90b2f375280000ad/ruby)
1. [Personalising Spammy Marketing Emails](https://www.codewars.com/kata/57e402969cb1193746000744/ruby)
1. [Exclamation marks series #18: a simple slot machine that only contains exclamation marks and question marks](https://www.codewars.com/kata/57fb4b289610ce39f70000de/ruby)
1. [String Scramble](https://www.codewars.com/kata/5822d89270ca28c85c0000f3/ruby)
1. [Changing letters](https://www.codewars.com/kata/5831c204a31721e2ae000294/ruby)
1. [No yelling!](https://www.codewars.com/kata/587a75dbcaf9670c32000292/ruby)
1. [TIY-FizzBuzz](https://www.codewars.com/kata/5889177bf148eddd150002cc/ruby)
1. [Return the first M multiples of N](https://www.codewars.com/kata/593c9175933500f33400003e/ruby)
1. [Reverse the bits in an integer](https://www.codewars.com/kata/5959ec605595565f5c00002b/ruby)
1. [Odder Than the Rest](https://www.codewars.com/kata/5983cba828b2f1fd55000114/ruby)
1. [Remove B M W](https://www.codewars.com/kata/59de795c289ef9197f000c48/ruby)
1. [Alphabetically ordered ](https://www.codewars.com/kata/5a8059b1fd577709860000f6/ruby)
1. [Knight position](https://www.codewars.com/kata/5b5736abf1d553f844000050/ruby)
1. [Dropzone](https://www.codewars.com/kata/5b6d065a1db5ce9b4c00003c/ruby)
1. [Alphabetical Sequence](https://www.codewars.com/kata/5bd00c99dbc73908bb00057a/ruby)
1. [Bob's Treasure Map](https://www.codewars.com/kata/5c3d3b73c48b71654d5eb15c/ruby)
1. [Will you survive the zombie onslaught?](https://www.codewars.com/kata/5deeb1cc0d5bc9000f70aa74/ruby)
1. [Custom each() Array method](https://www.codewars.com/kata/513e7e1aee7d36073e00000d/ruby)
1. [Title Case](https://www.codewars.com/kata/5202ef17a402dd033c000009/ruby)
1. [Bag#every?](https://www.codewars.com/kata/523912f03f3cb3df5000010e/ruby)
1. [Two Sum](https://www.codewars.com/kata/52c31f8e6605bcc646000082/ruby)
1. [Format a string of names like 'Bart, Lisa & Maggie'.](https://www.codewars.com/kata/53368a47e38700bd8300030d/ruby)
1. [Array Exchange](https://www.codewars.com/kata/5353212e5ee40d4694001114/ruby)
1. [Command line parameters](https://www.codewars.com/kata/53689951c8a5ca91ac000566/ruby)
1. [Word a10n (abbreviation)](https://www.codewars.com/kata/5375f921003bf62192000746/ruby)
1. [Pretty date](https://www.codewars.com/kata/53988ee02c2414dbad000baa/ruby)
1. [Grouping and Counting ](https://www.codewars.com/kata/53a452dd0064085711001205/ruby)
1. [Flexible Card Game](https://www.codewars.com/kata/5436fdf34e3d6cb156000350/ruby)
1. [Harshad or Niven numbers](https://www.codewars.com/kata/54a0689443ab7271a90000c6/ruby)
1. [Multi-tap Keypad Text Entry on an Old Mobile Phone](https://www.codewars.com/kata/54a2e93b22d236498400134b/ruby)
1. [Tick Toward](https://www.codewars.com/kata/54bd06539f075cece0000feb/ruby)
1. [Format Text](https://www.codewars.com/kata/559c7b6e3c38b1d1b900006f/ruby)
1. [Tree Depth](https://www.codewars.com/kata/55cf9b9e66e66c42fa000013/ruby)
1. [Polynomial Evaluation - Binomial Form](https://www.codewars.com/kata/56782b25c05cad45f700000f/ruby)
1. [Find the biggest piece of gold](https://www.codewars.com/kata/571943d59906affd0b001078/ruby)
1. [Lucky Sevens](https://www.codewars.com/kata/58275b63083e128edb00098d/ruby)
1. [Parse HTML/CSS Colors](https://www.codewars.com/kata/58b57ae2724e3c63df000006/ruby)
1. [Markings to White Triangles and How to Find Them](https://www.codewars.com/kata/592dcbfedc403be22f00018f/ruby)
1. [Ka Ka Ka cypher - words only vol 1](https://www.codewars.com/kata/5934d648d95386bc8200010b/ruby)
1. [Matrix Rotation](https://www.codewars.com/kata/593e978a3bb47a8308000b8f/ruby)
1. [How many feelings?](https://www.codewars.com/kata/5a33ec23ee1aaebecf000130/ruby)
1. [The Strongest Tree in the Forest](https://www.codewars.com/kata/5a436b18c5e28457bb00005d/ruby)
1. [Extract the domain name from a URL](https://www.codewars.com/kata/514a024011ea4fb54200004b/ruby)
1. [Custom Enumerators - Fibonacci](https://www.codewars.com/kata/5168313f6d34f7af2000002b/ruby)
1. [Gift Unwrapping](https://www.codewars.com/kata/52f44932f85fada5a000322d/ruby)
1. [Vector Class](https://www.codewars.com/kata/532a69ee484b0e27120000b6/ruby)
1. [Find All Array Values That Fall Within a Given Difference](https://www.codewars.com/kata/533f854e8fedc222fd000001/ruby)
1. [Dynamic instance variables & attributes](https://www.codewars.com/kata/539924a253f510c2e5001645/ruby)
1. [Sum of pairs](https://www.codewars.com/kata/54d81488b981293527000c8f/ruby)
1. [Pandigital Sequence](https://www.codewars.com/kata/5ac69d572f317bdfc3000124/ruby)
1. [Fluent Calculator](https://www.codewars.com/kata/52a1feca5ec9c508d10006f8/ruby)
1. [To BrainFuck Transpiler](https://www.codewars.com/kata/59f9cad032b8b91e12000035/ruby)
1. [Word statistics](https://www.codewars.com/kata/540afd11dc9f615d5e000435/ruby)
1. [Clock Hands](https://www.codewars.com/kata/54605ca35bff82c575000d86/ruby)
1. [Tug-o'-War](https://www.codewars.com/kata/547fb94931cce5f5de00024f/ruby)
1. [Construct Javascript-method syntax in Ruby](https://www.codewars.com/kata/54a2daeb1817ec97d300121c/ruby)
1. [Temp Tracker: Max, Min, Mean and Mode](https://www.codewars.com/kata/54d512973a742a920d0001be/ruby)
1. [Server: Connection Pool](https://www.codewars.com/kata/55b2a1a0a8bbaf0cf500002a/ruby)
1. [Strings to worded numbers](https://www.codewars.com/kata/564f3c99c76798c8b5000198/ruby)
1. [Easter Eggs](https://www.codewars.com/kata/568e2693e63cf8deb400003d/ruby)
1. [Convert to ledger format](https://www.codewars.com/kata/57be0457517c6d96d900143b/ruby)
1. [Cost of Shopping](https://www.codewars.com/kata/584e4ef56cf17fc491000e0a/ruby)
1. [Lat/Long Parser](https://www.codewars.com/kata/594620d5e80216ec6700003a/ruby)
1. [Event Date Dilemma](https://www.codewars.com/kata/5591849485592c336c000024/ruby)
1. [Implement a client for an API](https://www.codewars.com/kata/56113aaacc951d7488000001/ruby)
1. [Call a block on an array multiple times](https://www.codewars.com/kata/56a98fc99903dc1f4b00008e/ruby)
1. [DIY ActiveRecord a.k.a KataRecord](https://www.codewars.com/kata/5703c332e55d300d310012bd/ruby)
1. [Narcissistic Numbers](https://www.codewars.com/kata/5743f4ab03fa4a66a300020b/ruby)
1. [Robot Walk](https://www.codewars.com/kata/574e0af02be0e2dca00004c6/ruby)
1. [Brainunpack](https://www.codewars.com/kata/57696a24b8ed4a011100132a/ruby)
1. [Compress string to return letter followed by numbers of times it occurs in a string](https://www.codewars.com/kata/5830721ffd25e9551a000118/ruby)
1. [Stop worrying!](https://www.codewars.com/kata/58555e3db45c01bada0001e0/ruby)
1. [Go Shopping](https://www.codewars.com/kata/587aadea872647618600005d/ruby)
1. [Gammas text manipulation 1: Detecting errors using regexp](https://www.codewars.com/kata/58bc149c237d7ed6160000d1/ruby)
1. [Non-consecutive Pairs](https://www.codewars.com/kata/5980aaeb410cc67924000009/ruby)
1. [Lucky Number - Simple](https://www.codewars.com/kata/59a260ad7ac7fd90d400007f/ruby)
1. [Clear the Catacombs!](https://www.codewars.com/kata/59a6fc8357019085a4000040/ruby)
1. [Morse Code (translate text to and from morse code)](https://www.codewars.com/kata/5a1344faba2a14ffb3000072/ruby)
1. [The Black Panther Language ](https://www.codewars.com/kata/5aa15a8f87f78e956b001d08/ruby)
1. [Truncate string to first n words](https://www.codewars.com/kata/5cd2cf0d0734c90001606d36/ruby)
1. [Basic Statement Coverage in Unit Testing](https://www.codewars.com/kata/5fad5be0ff1ef6000f928448/ruby)
1. [Group your pupils](https://www.codewars.com/kata/60589f5ee61f07002e761183/ruby)