The following kata needs to fixed to enable C# 7.3/8.0. Any help will be appreciated.

1. [Isomorphism](https://www.codewars.com/kata/5922543bf9c15705d0000020/csharp) doesn't compile in any version

### Preloaded shadowing `System` namespace to disable built-in functions

1. ~~[Basics 07: Calculate Sin(x) - too easy?](https://www.codewars.com/kata/56bc5f83e8936f3d200009ac/csharp)~~ Should be **retired** instead since the sine function ban can be bypassed in all 4 existing languages

---

### `CSharpCodeProvider` and `CodeDomProvider` does not exist anymore

Ref: https://github.com/codewars/codewars-runner-cli/issues/809

Error message:

```
The type name 'CodeDomProvider' could not be found in the namespace 'System.CodeDom.Compiler'. This type has been forwarded to assembly 'System.CodeDom, Version=4.0.3.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51' Consider adding a reference to that assembly.
```

Looks like `System.CodeDom` assembly needs to be added as a reference.

**UPDATE** The following packages are now available:

- `Microsoft.CodeAnalysis.CSharp` `3.8.0`
- `Microsoft.CodeAnalysis.CSharp.Scripting` `3.8.0`
- `System.CodeDom` `5.0.0`

*nil*