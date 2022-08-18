NativeCIL tries to be a relatively well structured compiler, by compiling any language to a lower-level, closer to bare metal IR (Intermediate Representation).

Let's say we have an IR to AMD64 compiler. With such, compiling would go like this:

```
CIL -> IR -> Native AMD64 code
```

There are essentially 2 major stages.

By design, the CIL to IR compiler only knows about CIL stuff. As such, any lower-level compilers (e.g. IR to AMD64) doesn't know anything about CIL or what happened previously.

This makes it much easier to port other languages to native code (e.g. Java), since we'd only have to write a Java to IR compiler, and then we can use the existing IR to native code compilers.