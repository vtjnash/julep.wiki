This is a complement to [Julep 0001: Enhanced static compilation and C interface](https://github.com/vtjnash/julep/wiki/0001:-Enhanced-static-compilation-and-C-interface).

# Primary issue
The current implementation of `llvmcall` is very useful, but has a number of usability issues:
  - Not statically compilable
  - The `FunctionMover` pass is fundamentally invalid
  - The parsing rules are based on awkward (and inaccurate) string interpolation
  - Parser failures aren't reported until runtime (even though the content is required to be constant)
  - LLVM Types don't transform correctly
  - Significant duplication with ccall (functionality and implementation), but much less robust, less tested, and less flexible

The previous Julep introduced `llvmcall` as a way of emitting direct calls to llvm intrinsics. The intent of this Julep is to expand that support to allow the user to call any arbitrary `llvm::Function&`, and declare other arbitrary global `llvm::GlobalValue&` and `llvm::Constant&` values. The intent also is to provide full serialization support for these.

# Goals / non-goals

See [Julep 0001](https://github.com/vtjnash/julep/wiki/0001:-Enhanced-static-compilation-and-C-interface).

# Design Option 1 (preferred)

The basic idea is to introduce a new API for working with LLVM objects from the Julia level. Note that this structure hides the runtime-dependent pointers behind a stable index so that this value can be serialized and hashed easily (and it can be immutable), and looked up quickly. This also allows deleting the source bitcode. It depends on a Julia module being the unit of incremental compilation, but that is already true and I don't expect that to change.

```julia
baremodule LLVM
using Base
immutable Module
    owner::Core.Module # each module holds its own bitcode-to-pointer table
    index::UInt # pointer into the owner module bitcode table
    hash::UInt128 # used for verification
    let no_constructor end
end

function eval(bitcode::Vector{UInt8}) end

macro Module_str(asm::String) end

immutable Function
    definition::Module
    name::String
    index::UInt
    Function(m::Module, name::String) = new(m, name, get_index_of(m, name))
    # note that this constructor is a pure function, so it'll constant fold naturally
end
end
```

# Design Option 2 (for comparison)

The basic idea of option 2 is to define that a `Module` is uniquely identified by its bitcode representation. This gives us uniquing of bitcode "for free". The downside is that this could merge bitcode (and thus the global values in them), even if they were intended to be unique. The upside is that it is perhaps less confusing to handle `@generated` llvmcall Modules. The basic interface is the same, only the fields (and serialization characteristics) are different:

```julia
baremodule LLVM
using Base
immutable Module
    bitcode::Vector{UInt8}
    hash::UInt128 # used to help with faster lookup
    let no_constructor end
end

function eval(bitcode::Vector{UInt8}) end

macro Module_str(asm::String) end

immutable Function
    definition::Module
    name::String
end
end
```

# Example Usage:

Here we put LLVM's "hello world" example from the Language Reference Manual into a function and show how we can call it:

```julia
function mycall()
    HelloWorld = LLVM.Module"""
        ; Declare the string constant as a global constant.
        @.str = private unnamed_addr constant [13 x i8] c"hello world\0A\00"

        ; External declaration of the puts function
        declare i32 @puts(i8* nocapture) nounwind

        ; Definition of main function
        define i32 @main() {   ; i32()*
          ; Convert [13 x i8]* to i8  *...
          %cast210 = getelementptr [13 x i8], [13 x i8]* @.str, i64 0, i64 0

          ; Call puts function to write out the string to stdout.
          call i32 @puts(i8* %cast210)
          ret i32 0
        }

        ; Named metadata
        !0 = !{i32 42, null, !"string"}
        !foo = !{!0}
        """
    fptr = LLVM.Function(HelloWorld, "main")
    return ccall(fptr, :llvmcall, Int32, ()) == 0
end
```

# Edit history
10/20/16 vtjnash: replaced `LLVM.@Module_str(bitcode)` with `LLVM.eval(bitcode)`

# Comments