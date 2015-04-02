### SSA

Per LLVM tutorial [Chapter 7](http://llvm.org/docs/tutorial/LangImpl7.html#memory-in-llvm), all mutable variables should simply be placed on the stack; the mem2reg pass will sort things out. So we don't need to worry about doing SSA transformation ourselves.
