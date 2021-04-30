- [Warnings](#warnings)
- [`using namespace std;` in Preloaded](#using-namespace-std-in-preloaded)


## Warnings

The following C++ kata outputs warnings when tested against the reference solution. The table is sorted by the number of warnings generated (the second column). The third columns is the size of the warnings in bytes (noisiness).

Kata | Count | Bytes | Warnings
---- | ----: | ----: | --------
[Break the pieces](https://www.codewars.com/kata/527fde8d24b9309d9b000c4e) | 19 | 5104 | sign-compare
[Blaine is a pain](https://www.codewars.com/kata/59b47ff18bcb77a4d1000076) | 18 | 5205 | sign-compare,unused-function,unused-lambda-capture
[Gerrymander Solver](https://www.codewars.com/kata/5a70285ab17101627a000024) | 17 | 4330 | sign-compare,unused-variable
[Cut the cake](https://www.codewars.com/kata/586214e1ef065414220000a8) | 13 | 3683 | sign-compare
[Balancing planes](https://www.codewars.com/kata/5f2b67a2f35718001cc39699) | 13 | 2622 | sign-compare,unused-value
[[NCP] No Comments Please : erase all comments in a C/C++ code .](https://www.codewars.com/kata/59d4fb429b769948a00008d6) | 8 | 2171 | parentheses-equality,unused-parameter
[Multiplying numbers as strings](https://www.codewars.com/kata/55911ef14065454c75000062) | 8 | 2696 | sign-compare
[Square sums](https://www.codewars.com/kata/5a667236145c462103000091) | 7 | 1627 | sign-compare
[BECOME IMMORTAL](https://www.codewars.com/kata/59568be9cc15b57637000054) | 7 | 2617 | format,shift-op-parentheses
[ASCII Games: Warning: Ice!](https://www.codewars.com/kata/58f4cc4e43251b1be6000082) | 7 | 2513 | sign-compare
[The boolean order](https://www.codewars.com/kata/59eb1e4a0863c7ff7e000008) | 6 | 1415 | sign-compare
[Regular expression parser](https://www.codewars.com/kata/5470c635304c127cad000f0d) | 6 | 3616 | missing-field-initializers,parentheses
[Range Extraction](https://www.codewars.com/kata/51ba717bb08c1cd60f00002f) | 6 | 1468 | sign-compare
[Insane Coloured Triangles](https://www.codewars.com/kata/5a331ea7ee1aae8f24000175) | 6 | 1261 | constant-conversion,ignored-qualifiers
[Cable Matching Problem](https://www.codewars.com/kata/5549dea83e7e6cda420000c4) | 6 | 1506 | sign-compare
[Boggle Word Checker](https://www.codewars.com/kata/57680d0128ed87c94f000bfd) | 6 | 1473 | sign-compare
[Whitespace Interpreter](https://www.codewars.com/kata/52dc4688eca89d0f820004c6) | 4 | 1420 | overloaded-virtual,sign-compare
[Train your skills in writing/reading from files while using classes](https://www.codewars.com/kata/5ba575f239d1afa14c000052) | 4 | 1012 | sign-compare
[Tic-Tac-Toe (3D)](https://www.codewars.com/kata/5aa67541373c2e69a20000c9) | 4 | 872 | missing-braces,sign-compare
[Mexican Wave](https://www.codewars.com/kata/58f5c63f1e26ecda7e000029) | 4 | 1165 | sign-compare
[Matrix creation](https://www.codewars.com/kata/5a34da5dee1aae516d00004a) | 4 | 961 | sign-compare
[LCM Cardinality](https://www.codewars.com/kata/5c45bef3b6adcb0001d3cc5f) | 4 | 946 | sign-compare
[Inside Out Strings](https://www.codewars.com/kata/57ebdf1c2d45a0ecd7002cd5) | 4 | 820 | sign-compare
[How many feelings?](https://www.codewars.com/kata/5a33ec23ee1aaebecf000130) | 4 | 1042 | sign-compare
[Fiber Optic Network](https://www.codewars.com/kata/5a288fe68882f3cb420000e0) | 4 | 518 | unused-variable
[Digital cypher](https://www.codewars.com/kata/592e830e043b99888600002d) | 4 | 1326 | sign-compare
[Custom Christmas Tree III: the center of leaves](https://www.codewars.com/kata/5a4076f3e1ce0ee6d4000010) | 4 | 976 | sign-compare
[Counting Change Combinations](https://www.codewars.com/kata/541af676b589989aed0009e7) | 4 | 885 | sign-compare
[Cartesian neighbors distance](https://www.codewars.com/kata/59cd39a7a25c8c117d00020c) | 4 | 696 | unused-parameter
[Alphabet war - airstrike - letters massacre](https://www.codewars.com/kata/5938f5b606c3033f4700015a) | 4 | 1004 | sign-compare
[Simple letter removal](https://www.codewars.com/kata/5b728f801db5cec7320000c7) | 3 | 932 | sign-compare
[See You Next Happy Number](https://www.codewars.com/kata/5b234007d74b5b90f20000a8) | 3 | 3527 | sign-compare
[Lottery Ticket](https://www.codewars.com/kata/57f625992f4d53c24200070e) | 3 | 617 | sign-compare,unused-variable
[Leonardo numbers](https://www.codewars.com/kata/5b2117eea454c89d4400005f) | 3 | 770 | sign-compare
[Counting Rectangle Triangles ](https://www.codewars.com/kata/57d99f6bbfcdc5b3b0000286) | 3 | 749 | sign-compare
[Containers](https://www.codewars.com/kata/5b80dea49895f71f3e00002d) | 3 | 745 | ignored-qualifiers,sign-compare
[C/C++ Puzzle: Arithmetic Maze](https://www.codewars.com/kata/5a0fb51eba2a14cb0a000062) | 3 | 330 | unused-function,unused-variable
[Vonhyou's Math Class!](https://www.codewars.com/kata/5a5191208803859da10001a7) | 2 | 466 | sign-compare
[Vault experience (1): Enough water for how many days?](https://www.codewars.com/kata/576d209bed916d2ea30000f7) | 2 | 506 | sign-compare
[Tri-Bicolor Tiling](https://www.codewars.com/kata/599266b417bc9785f2000001) | 2 | 474 | sign-compare
[The learning game - Machine Learning #1](https://www.codewars.com/kata/5695995cc26a1e90fe00004d) | 2 | 301 | return-type,unused-parameter
[Srot the inner ctonnet in dsnnieedcg oredr](https://www.codewars.com/kata/5898b4b71d298e51b600014b) | 2 | 432 | unused-parameter
[Solve a 3×3 Lights Out game](https://www.codewars.com/kata/5a9b5bec5ee396162000014b) | 2 | 198 | unused-variable
[Schrödinger's Boolean](https://www.codewars.com/kata/5a5f9f80f5dc3f942b002309) | 2 | 348 | unused-parameter
[Minimum and Maximum Product of k Elements - Advanced](https://www.codewars.com/kata/5b05867c87566a947a00001c) | 2 | 422 | sign-compare
[Indexed capitalization](https://www.codewars.com/kata/59cfc09a86a6fdf6df0000f1) | 2 | 660 | sign-compare
[Imaginary Base Conversion](https://www.codewars.com/kata/583a47342fb0ba1418000060) | 2 | 572 | sign-compare
[GA-DE-RY-PO-LU-KI cypher vol 2](https://www.codewars.com/kata/592b7b16281da94068000107) | 2 | 590 | sign-compare
[GA-DE-RY-PO-LU-KI cypher](https://www.codewars.com/kata/592a6ad46d6c5a62b600003f) | 2 | 590 | sign-compare
[Factorial tail](https://www.codewars.com/kata/55c4eb777e07c13528000021) | 2 | 297 | sign-compare,unused-variable
[Expression Transpiler](https://www.codewars.com/kata/597ccf7613d879c4cb00000f) | 2 | 1586 | parentheses
[Explosive Sum](https://www.codewars.com/kata/52ec24228a515e620b0005ef) | 2 | 362 | sign-compare
[Even numbers in an array](https://www.codewars.com/kata/5a431c0de1ce0ec33a00000c) | 2 | 426 | sign-compare
[Escape with your booty!](https://www.codewars.com/kata/5b0560ef4e44b721850000e8) | 2 | 4899 | delete-non-abstract-non-virtual-dtor
[Digital cypher vol 2](https://www.codewars.com/kata/592edfda5be407b9640000b2) | 2 | 577 | sign-compare
[Counting ASCII Art Squares](https://www.codewars.com/kata/5bf71b94e50d1b00590000fe) | 2 | 627 | sign-compare
[Battleship field validator](https://www.codewars.com/kata/52bb6539a4cf1b12d90005b7) | 2 | 457 | sign-compare
[Basics 02: String - Array - Result?](https://www.codewars.com/kata/56b5dc05e3a3a7691c000c1e) | 2 | 527 | sign-compare
[Backspaces in string](https://www.codewars.com/kata/5727bb0fe81185ae62000ae3) | 2 | 369 | ignored-qualifiers,sign-compare
[Alphabet symmetry](https://www.codewars.com/kata/59d9ff9f7905dfeed50000b0) | 2 | 590 | sign-compare
[Tiny Three-Pass Compiler](https://www.codewars.com/kata/5265b0885fda8eac5900093b) | 1 | 260 | sign-compare
[Symbolic differentiation of prefix expressions](https://www.codewars.com/kata/584daf7215ac503d5a0001ae) | 1 | 245 | sign-compare
[Path Finder #4: where are you?](https://www.codewars.com/kata/5a0573c446d8435b8e00009f) | 1 | 303 | sign-compare
[N queens problem (with one mandatory queen position) - challenge version](https://www.codewars.com/kata/5985ea20695be6079e000003) | 1 | 238 | sign-compare
[Naive subarray](https://www.codewars.com/kata/595a1cd5ae807b48d7000034) | 1 | 347 | mismatched-new-delete
[Minimum Number of Coins](https://www.codewars.com/kata/5ed025a21fb44f002440e751) | 1 | 245 | sign-compare
[Kolakoski Sequence](https://www.codewars.com/kata/5c9068b203b4237e32316244) | 1 | 243 | sign-compare
[Help  Mrs Jefferson](https://www.codewars.com/kata/59321f29a010d5aa80000066) | 1 | 153 | unused-variable
[Find most frequent element in a list](https://www.codewars.com/kata/59b1314d44a4b7b93b000073) | 1 | 358 | unused-variable
[Esolang Interpreters #4 - Boolfuck Interpreter](https://www.codewars.com/kata/5861487fdb20cff3ab000030) | 1 | 535 | parentheses
[Counting Valleys](https://www.codewars.com/kata/5da9973d06119a000e604cb6) | 1 | 207 | unused-parameter
[Cigar Strings (Easy)](https://www.codewars.com/kata/5b64d2cd83d64828ce000039) | 1 | 346 | sign-compare
[Zero Sequence](https://www.codewars.com/kata/5f05e270fa2ae0001be4e345) | 0 | 10471 | None, but outputs to stderr
[Fibonacci Numbers](https://www.codewars.com/kata/5de21e21e02b3c001dd27479) | 0 | 452 | None, but outputs to stderr

## `using namespace std;` in Preloaded

1. [Add All](https://www.codewars.com/kata/5b7d7ce57a0c9d86c700014b/cpp)
1. [altERnaTIng cAsE <=> ALTerNAtiNG CaSe](https://www.codewars.com/kata/56efc695740d30f963000557/cpp)
1. [Areas of Voronoi cells](https://www.codewars.com/kata/58bf8041aa4014a09e000013/cpp)
1. [Array  combinations](https://www.codewars.com/kata/59e66e48fc3c499ec5000103/cpp)
1. [Basic Encryption](https://www.codewars.com/kata/5862fb364f7ab46270000078/cpp)
1. [Basic Mathematical Operations](https://www.codewars.com/kata/57356c55867b9b7a60000bd7/cpp)
1. [Battleship field validator](https://www.codewars.com/kata/52bb6539a4cf1b12d90005b7/cpp)
1. [Centre of attention](https://www.codewars.com/kata/58c8c723df10450b21000024/cpp)
1. [Complete The  Pattern #1 ](https://www.codewars.com/kata/5572f7c346eb58ae9c000047/cpp)
1. [Complete The Pattern #2](https://www.codewars.com/kata/55733d3ef7c43f8b0700007c/cpp)
1. [Complete The Pattern #3 (Horizontal Image of #2)](https://www.codewars.com/kata/557341907fbf439911000022/cpp)
1. [Containers](https://www.codewars.com/kata/5b80dea49895f71f3e00002d/cpp)
1. [Count ones in a segment](https://www.codewars.com/kata/596d34df24a04ee1e3000a25/cpp)
1. [Decode the Morse code, for real](https://www.codewars.com/kata/54acd76f7207c6a2880012bb/cpp)
1. [Disgruntled Employee](https://www.codewars.com/kata/541103f0a0e736c8e40011d5/cpp)
1. [Eulerian motion](https://www.codewars.com/kata/5ac6ec892f45cef6a7000030/cpp)
1. [Exes and Ohs](https://www.codewars.com/kata/55908aad6620c066bc00002a/cpp)
1. [Fantabulous Birthday](https://www.codewars.com/kata/5be83eb488c754f304000185/cpp)
1. [Find ingredients for making glass](https://www.codewars.com/kata/5aea1b7fd2ee276c4b000011/cpp)
1. [Find most frequent element in a list](https://www.codewars.com/kata/59b1314d44a4b7b93b000073/cpp)
1. [Find N smallest points in 2-D plane.](https://www.codewars.com/kata/599212a601726fdadd000008/cpp)
1. [Find Screen Size](https://www.codewars.com/kata/5bbd279c8f8bbd5ee500000f/cpp)
1. [Find the centre of a sphere](https://www.codewars.com/kata/5f4dd6dcac9fa3001a65e030/cpp)
1. [Find the in-between point](https://www.codewars.com/kata/58a672d6426bf38be4000057/cpp)
1. [Geometry Basics: Cross Product in  3D](https://www.codewars.com/kata/58e440d8acfd3edfb2000aee/cpp)
1. [Geometry Basics: Dot Product in  3D](https://www.codewars.com/kata/58e3ea29a33b52c1dc0000c0/cpp)
1. [Help  Mrs Jefferson](https://www.codewars.com/kata/59321f29a010d5aa80000066/cpp)
1. [Image Processing](https://www.codewars.com/kata/5239078120eeabe18f0000da/cpp)
1. [Ka Ka Ka cypher - words only vol 1](https://www.codewars.com/kata/5934d648d95386bc8200010b/cpp)
1. [Large Factorials](https://www.codewars.com/kata/557f6437bf8dcdd135000010/cpp)
1. [Lemmings Battle!](https://www.codewars.com/kata/5b7d2cca7a2013f79f000129/cpp)
1. [Less or Equal](https://www.codewars.com/kata/5b9ff042875de917e400024d/cpp)
1. [Make Upper](https://www.codewars.com/kata/59b77ed64f98a8bfc500004d/cpp)
1. [Matrix Calculator](https://www.codewars.com/kata/5eb16a63739e3900291d5dd3/cpp)
1. [Maximum  subarray sum](https://www.codewars.com/kata/54521e9ec8e60bc4de000d6c/cpp)
1. [Megamind](https://www.codewars.com/kata/5baf21542d15ec9453000147/cpp)
1. [Micro-World ](https://www.codewars.com/kata/5ba068642ab67b95da00011d/cpp)
1. [Multiplication table for number](https://www.codewars.com/kata/5a2fd38b55519ed98f0000ce/cpp)
1. [Music Fun #1 - Major Scale](https://www.codewars.com/kata/5c1b25bc85042749e9000043/cpp)
1. [Odd Is Real](https://www.codewars.com/kata/5bbad85af6e30d9350000027/cpp)
1. [Odd or Even?](https://www.codewars.com/kata/5949481f86420f59480000e7/cpp)
1. [Optical character recognition ](https://www.codewars.com/kata/5ec9e176721b990029ebce83/cpp)
1. [Permutations](https://www.codewars.com/kata/5254ca2719453dcc0b00027d/cpp)
1. [Pick peaks](https://www.codewars.com/kata/5279f6fe5ab7f447890006a7/cpp)
1. [Prime Factors](https://www.codewars.com/kata/542f3d5fd002f86efc00081a/cpp)
1. [Prime Word](https://www.codewars.com/kata/5b1e2c04553292dacd00009e/cpp)
1. [Remove a Specific Element of an Array](https://www.codewars.com/kata/581bb3c1c221fb8e790001ef/cpp)
1. [Remove the parentheses](https://www.codewars.com/kata/5f7c38eb54307c002a2b8cc8/cpp)
1. [Reverse words](https://www.codewars.com/kata/5259b20d6021e9e14c0010d4/cpp)
1. [Roman Numerals Encoder](https://www.codewars.com/kata/51b62bf6a9c58071c600001b/cpp)
1. [Roman Numerals Helper](https://www.codewars.com/kata/51b66044bce5799a7f000003/cpp)
1. [Rooks](https://www.codewars.com/kata/5bc2c8e230031558900000b5/cpp)
1. [Shift Left](https://www.codewars.com/kata/5bdc191306a8a678f6000187/cpp)
1. [Shortest Word](https://www.codewars.com/kata/57cebe1dc6fdc20c57000ac9/cpp)
1. [Simple Fun #234: Euler's Totient Function](https://www.codewars.com/kata/5908033e30e4f546bc00003d/cpp)
1. [Simple Fun #399: Make Ascending Sequences](https://www.codewars.com/kata/5be0f1786279697939000157/cpp)
1. [Simple Fun #79: Delete a Digit](https://www.codewars.com/kata/5894318275f2c75695000146/cpp)
1. [Splitting Numbers ](https://www.codewars.com/kata/5b7d72b77a2013975700015c/cpp)
1. [String ends with?](https://www.codewars.com/kata/51f2d1cafc9c0f745c00037d/cpp)
1. [Subtract the Sum](https://www.codewars.com/kata/56c5847f27be2c3db20009c3/cpp)
1. [Sum Factorial](https://www.codewars.com/kata/56b0f6243196b9d42d000034/cpp)
1. [Sum of a Beach](https://www.codewars.com/kata/5b37a50642b27ebf2e000010/cpp)
1. [Testing 1-2-3](https://www.codewars.com/kata/54bf85e3d5b56c7a05000cf9/cpp)
1. [The Speed of Letters](https://www.codewars.com/kata/5fc7caa854783c002196f2cb/cpp)
1. [Thinkful - String Drills: Repeater](https://www.codewars.com/kata/585a1a227cb58d8d740001c3/cpp)
1. [Tic-Tac-Toe (3D)](https://www.codewars.com/kata/5aa67541373c2e69a20000c9/cpp)
1. [Tiny Three-Pass Compiler](https://www.codewars.com/kata/5265b0885fda8eac5900093b/cpp)
1. [Tiptoe through the circles](https://www.codewars.com/kata/58b617f15705ae68cc0000a9/cpp)
1. [Train your skills in creation of classes.](https://www.codewars.com/kata/5ab4f002379d20e82500008c/cpp)
1. [Train your skills in writing/reading from files while using classes](https://www.codewars.com/kata/5ba575f239d1afa14c000052/cpp)
1. [Tram Capacity](https://www.codewars.com/kata/5b190aa7803388ec97000054/cpp)
1. [TV Remote (symbols)](https://www.codewars.com/kata/5b3077019212cbf803000057/cpp)
1. [Two Oldest Ages](https://www.codewars.com/kata/511f11d355fe575d2c000001/cpp)
1. [Unique Pairs](https://www.codewars.com/kata/540c013634e6bac0350000a5/cpp)
1. [Vowel Recognition](https://www.codewars.com/kata/5bed96b9a68c19d394000b1d/cpp)