NativeCIL tries to be a relatively well structured compiler, by compiling any language to a lower-level, closer to bare metal IR (Intermediate Representation).

Let's say we have an IR to AMD64 compiler. With such, compiling would go like this:

```
CIL -> IR -> Native AMD64 code
```

By design, the CIL to IR compiler should take the most time out of the whole compilation process. This is because it handles everything .NET. The IL to the specific architecture compiler should know nothing about the previous language (for example CIL). It should also be blazing fast, as it should (almost) be a 1:1 copy of the IR instructions, but wth x86 opcodes and operand encoding.

**Note**: The IR has been designed around x86, and so does a pretty bad job at being translated to other architectures (such as ARM). Such architectures are and probably will not be supported, unless the design of the IR changes over time.