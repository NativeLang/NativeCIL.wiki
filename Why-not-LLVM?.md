A question that you might ask yourself is: why not use LLVM?

The reason is simple: **it's overly complicated.** (At least, for the simple project that is NativeCIL.)

LLVM is a pretty complex compiler toolchain in general. So is its IR. This would make NativeCIL more complicated by design, which is not wanted.

Also, multiple CIL to LLVM compilers already exist out there (albeit outdated/abandonned), which can serve as examples on how to make one. Having another one of those would certainly make things redundant, and of course, less fun.