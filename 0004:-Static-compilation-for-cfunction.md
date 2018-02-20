# Primary issue
The way `cfunction` is defined requires that we have a compiler available at runtime to emit the calling-convention translator. Since calling-conventions in C are fixed (no dispatch), it not clear how much this functionality is used in practice. This Julep is a corollary to [0001: static-ccall](https://github.com/vtjnash/julep/wiki/0001:-Enhanced-static-compilation-and-C-interface)). Secondly, `cfunction` doesn't handle closures (non-singleton functions), which is somewhat surprising for a runtime construct, and has led to further limits in its actual usage.

For example, let’s use the posix function `qsort_r` to demonstrate how we might _currently_ use cfunction for a relatively advanced example:
```julia
function sort!(a::Array{T}, cmp::C) where {T, C}
    if isbits(T)
        compar_bits(cmp, a, b)::Cint = cmp(a, b)
        c = cfunction(compar_bits, Cint, Tuple{Ref{C}, Ref{T}, Ref{T}})
        width = sizeof(T)
    elseif is_pointer_array(a) # = !Base.datatype_pointerfree(Base.RefValue{T})
        compar_ptr(cmp, a, b)::Cint = cmp(a::T, b::T)
        c = cfunction(compar_ptr, Cint, Tuple{Ref{C}, Ref{Any}, Ref{Any}})
        width = sizeof(Ptr{T})
    else
        error("Array{$T} does not have a C-compatible layout")
    end
    ccall(:qsort_r, Cvoid, (Ptr{T}, Csize_t, Csize_t, Ptr{Cvoid}, Ptr{Cvoid}),
        a, length(a), width, Ref(cmp), c)
    return a
end
```

# Summary of changes
Remove the `jl_function_ptr` function and the `cfunction` call. Replace with a `@cfunction` macro with similar syntax.
In the example above, this is just a small change to the syntax of the call:
```julia
    cmp = @cfunction(compar_bits, Cint, (Ref{C}, Ref{T}, Ref{T}))
```
In most cases, FemtoCleaner.jl should be able to do this transform without difficulty. Although a few cases (Gtk.jl, for example) will require also changing the caller to a macro.

This would expand to: `Expr(:cfunction, $compar_bits, $Cint, $svec(Ref{C}, Ref{T}, Ref{T}), :(:ccall))`. This ensures all necessary information is preserved in the IR for directly emitting the `cfunction` pointer immediately after method definition – no dependence on runtime information which might change later.

Evaluate signature parameters using `ccall` rules:

  - Eval all arguments in global scope + sparams-env. Same spec as ccall:
    - Permit dependencies on the static parameters of the enclosing function that resolve to simple UnionAll bounds and don't impact the ABI of the type (all pointers are equivalent, but other values may not be handled identically across all ABIs).
    - Don't permit uncomputable dependencies on the static parameters of the function
  - Don't permit dependancies on the later definition of other functions, late binding resolution, etc.

Lowering is very similar to `ccall`. In general:
```julia
@cfunction(fcn, ReturnType, (ArgTypes...,), attrs...)
```
splices into the AST the result of evaluating:
```julia
Expr(:cfunction, fcn, ReturnType, svec(ArgTypes...), :(:ccall), :(attrs)...)
```

# Goals
- Perfectly statically compilable (use declarative syntax rather than runtime discovery)
- Handle
- No dependency on ccall to a C++ code-generator at runtime
- Support all current features
  - Parameterized return and call types for Ptr, Array, Ref
  - Calls happen in new jl_current_world environment
  - Calls can happen on a thread (and in theory, could also init julia)
  - Can be exposed as aliases (for static compilation)
- Add support for attributes (pure, fortran, compiler target)
- Add support for calling convention on cfunction
- Don't require the evaluation of arbitrary code to compile the function body
- Removed features
  - Type signature must now be static at definition time
  - Called function must now be a global-bound name (Q: allow local function *definitions*?)
- Simplify / hide the cfunction internal cache (and related logic) – this should make it easier to add support for attributes
  - Removing jl_function_ptr from runtime means we won’t need care about performance
  - Removes the special-case in ccall for intercepting the call to `jl_function_ptr`
  - Avoid needing to add logic to inference to infer this ccall

# Non-goals
- Supporting va_args more (left as an exercise for future PR)

# Supporting details

# Edit history

# Comments