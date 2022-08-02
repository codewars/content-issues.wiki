We have TypeScript kata stuck in 2.x that must be updated before adding a newer version.

## Background

Since TypeScript 3.x, we changed to use `--strict` and stopped concatenating with the optional preloaded code.

After running a script to automatically update existing kata, we found that most of them are written like JavaScript (contains implicit `any` in reference solutions or test helpers). Also, many of them doesn't follow best practices (e.g., unnecessary class with static method is exported).

## How to Update

Use the new "Fork" feature to update kata:

![](https://user-images.githubusercontent.com/639336/145141942-4808f278-e911-4e50-9960-4a864219a3e5.png)

You don't need to open an issue/suggestion and wait to edit. Forking a kata in a language is similar to forking an approved translation, but better because
- all languages can be forked, including those added directly in Kata Editor and the original language
- it's never outdated because it forks from the kata

You should see "Fork" when viewing a kata with the language you've completed in selected. Click that to open a translation editor with the current version filled in. The proposed changes can be merged or rejected after publishing, just like translations.

If there's a `/// <reference` comment, remove them as well.
For most errors, solutions shouldn't be invalidated if it's written properly.

If a kata uses preloaded code, it needs to be imported explicitly (`import { foo } from "./preloaded"`). This might invalidate solutions depending on the usage.

Also, consider fixing unidiomatic TypeScript:
- **Using static methods in unnecessary class instead of simple function.**
- Extending prototypes of builtins

Don't worry about invalidating solutions.

## List of Kata

The following kata are stuck in 2.x. Any help will be appreciated.

1. [Crazy Arrays](https://www.codewars.com/kata/5d433acd863362001d310749/typescript)
1. [Getting along with Integer Partitions](https://www.codewars.com/kata/55cf3b567fc0e02b0b00000b/typescript)

The following kata must be updated to enable 4.2.

1. [Bob's reversing obfuscator](https://www.codewars.com/kata/559ee79ab98119dd0100001d/typescript)
1. [Factorial tail](https://www.codewars.com/kata/55c4eb777e07c13528000021/typescript)
1. [If you can't beat 'em, join 'em!](https://www.codewars.com/kata/5d37899a3b34c6002df273ee/typescript)
1. [Learning TypeScript. Advanced Types. Intersection Types](https://www.codewars.com/kata/5916c87540ef95d8e1000007/typescript)
1. [The Baum-Sweet sequence](https://www.codewars.com/kata/5d2659626c7aec0022cb8006/typescript)
1. [The PaperFold sequence](https://www.codewars.com/kata/5d26721d48430e0016914faa/typescript)