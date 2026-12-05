# Lessons: writing Julia with coding agents

General lessons from building a performance-sensitive Julia library with
coding agents. Each one is a mistake that was actually made, or nearly
made, and the rule that came out of it. The agent directives in
`directives/` carry the short form of the ones that are rules of conduct;
the `lint-*` rules in `rules/` catch the ones that are visible in syntax.

Each lesson is laid out as **symptom**, **cause**, **rule**, **example**.

---

## 1. Two signatures that look different can be the same method

- **Symptom**: the package loads in the REPL but precompilation aborts with
  `Method overwriting is not permitted during Module precompilation`.
- **Cause**: `f(x::T) where {T <: Real}` and `f(x::Real)` are the same
  signature to Julia. The second definition replaces the first instead of
  adding a method, and precompilation refuses to overwrite.
- **Rule**: make the parametric method and the fallback disjoint. Narrow the
  type bound on one of them; never rely on "the generic one" and "the
  specific one" being different when only the spelling differs.
- **Example**:
  ```julia
  # Same signature twice: the second overwrites the first.
  half(x::T) where {T <: Real} = x / 2
  half(x::Real) = half(float(x))

  # Disjoint: floats take the fast path, everything else converts first.
  half(x::T) where {T <: AbstractFloat} = x / 2
  half(x::Real) = half(Float64(x))
  ```
  Lint: `lint-overlapping-supertype-method`.

## 2. Measure allocations inside a function, never at top level

- **Symptom**: `@allocated` reports a few dozen bytes for code that should
  allocate nothing, and the number changes between a script and a test set.
- **Cause**: at top level (including inside `@testset`) the operands are
  untyped globals. The measurement includes boxing and dynamic dispatch at
  the call site, not the code under test.
- **Rule**: wrap the measured call in a function and assert on that
  function's result. Call it once first so compilation is not counted.
- **Example**:
  ```julia
  bytes_for(a, b) = @allocated a * b
  bytes_for(x, y)              # warm up
  @test bytes_for(x, y) == 0
  ```
  Lint: `lint-allocated-outside-function`.

## 3. Pair every value-returning hot operation with an in-place one

- **Symptom**: an operation on a fixed-size value is fast in isolation but
  allocates once per call inside a loop.
- **Cause**: building the result in a temporary mutable buffer and
  returning it as a new object can force a heap allocation when the
  buffer escapes the function.
- **Rule**: offer both forms. The functional form (`c = a * b`) is for
  clarity; the mutating form (`mul!(c, a, b)`) writes into a buffer the
  caller owns and is the one the hot loop uses. Check the mutating form
  allocates zero bytes (lesson 2).
- **Example**:
  ```julia
  function scaled!(out::Vector{T}, a::Vector{T}, s::T) where {T}
      @inbounds for i in eachindex(out, a)
          out[i] = s * a[i]
      end
      return out
  end
  scaled(a, s) = scaled!(similar(a), a, s)
  ```

## 4. Abstract field types make every access dynamic

- **Symptom**: `@code_warntype` shows `Any` or a `Union` where a field is
  read; a loop over a struct's data allocates on every iteration.
- **Cause**: a field declared `::AbstractVector`, `::Real` or not declared
  at all has no concrete type, so the compiler cannot specialise code that
  reads it. Nesting such a struct inside another spreads the problem.
- **Rule**: give every field a concrete type or a type parameter, all the
  way down. A container of abstractly typed elements is acceptable only
  where you have measured that dispatch on it is not the bottleneck.
- **Example**:
  ```julia
  struct LooseSamples                         # unstable: abstract field
      data::AbstractVector
  end
  struct Samples{T, V <: AbstractVector{T}}   # stable: concrete per instance
      data::V
  end
  ```
  Lint: `lint-abstract-struct-field`, `lint-untyped-struct-field`.

## 5. Standard libraries have fixed UUIDs, and the test target is not free

- **Symptom**: `Pkg.resolve()` looks for an unregistered package called
  `LinearAlgebra`; or `using Random` works in the REPL and fails under
  `Pkg.test()`.
- **Cause**: a hand-written `[deps]` entry with an invented UUID names a
  different package. And a test environment only sees what `[extras]` and
  `[targets]` list, standard libraries included.
- **Rule**: take a stdlib's UUID from Julia, not from memory, and check the
  test target before using a stdlib in tests.
- **Example**:
  ```julia
  Base.identify_package("LinearAlgebra").uuid
  # UUID("37e2e46d-f89d-539d-b4ee-838fcccc9c8e")
  ```

## 6. Lay batches out as structure-of-arrays for SIMD

- **Symptom**: a loop over a `Vector` of small structs runs far slower than
  the arithmetic suggests.
- **Cause**: an array of structs interleaves the components in memory, so
  the loop cannot load several values of the same component at once.
- **Rule**: for batch kernels, store one contiguous vector per component
  and write the loop over the index with `@simd`. Decide early whether
  those fields are `Vector{T}` or `AbstractVector{T}`: only the second
  accepts a `view`, which is what lets you later split the batch into
  chunks without copying.
- **Example**:
  ```julia
  struct Points{T, V <: AbstractVector{T}}
      x::V
      y::V
  end
  function shift!(p::Points, dx, dy)
      @inbounds @simd for i in eachindex(p.x, p.y)
          p.x[i] += dx
          p.y[i] += dy
      end
      return p
  end
  ```

## 7. A type parameter is not an invariant until the default constructor is gone

- **Symptom**: a parametric struct documents "the `K` parameter is always
  checked", yet `Tagged{3, Float64}(data)` with the wrong data succeeds.
- **Cause**: Julia generates a default constructor for every struct. When a
  parameter is not tied to any field, that constructor accepts any value
  for it, and every checked factory function beside it is only advisory.
- **Rule**: declare at least one inner constructor; that suppresses the
  defaults. Put the check there, or make the inner constructor take a
  private tag and route every public spelling through the checked path.
- **Example**:
  ```julia
  struct Tagged{K, T}
      data::Vector{T}
      function Tagged{K, T}(data::Vector{T}) where {K, T}
          length(data) == K || throw(ArgumentError("expected $K entries"))
          return new{K, T}(data)
      end
  end
  ```
  Lint: `lint-unchecked-type-parameter`.

## 8. Dispatch is the adapter, and the test oracle is the raw call

- **Symptom**: a port from another language grows `from_x`, `compute_y_as_z`
  style adapter functions; a test comparing an adapter against a written-out
  decimal fails by one unit in the last place.
- **Cause**: languages without overloading need a new name per argument
  type; Julia does not. And `9.0 * 1e-3` is not the same `Float64` as the
  literal `0.009`, so a transcribed constant is a different oracle from the
  computation it stands for.
- **Rule**: add a method to the existing function instead of a new name, so
  a wrongly typed argument is a `MethodError`. Test the new method against
  the raw call on the same converted inputs, with `===` for bits types, not
  against a decimal you typed.
- **Example**:
  ```julia
  # Assume a units type `Length`, a constructor `cm` and `meters(::Length)::Float64`.
  area(w::Real, h::Real) = w * h
  area(w::Length, h::Length) = area(meters(w), meters(h))   # a method, not a new name

  @test area(cm(90.0), cm(10.0)) === area(meters(cm(90.0)), meters(cm(10.0)))
  ```
  (`===` compares bits for immutable values but identity for mutable
  ones: two equal `Vector`s are not `===`. Check the type before reaching
  for it.)

## 9. A test helper that implements the behaviour under test is a gap

- **Symptom**: a test against an external oracle has always passed, yet the
  exported function it is meant to cover does something different.
- **Cause**: the test file carries its own decoder or normaliser that does
  the right thing, and the assertion compares the oracle with the helper's
  output rather than with the library's.
- **Rule**: route every oracle comparison through the public API. If a test
  helper is doing real work, that work is either missing from the library
  or the test is checking the helper. Delete it, or move it into the
  library and test it there.
- **Example**:
  ```julia
  # Gap: passes whatever `parse_terms` does.
  @test normalise_in_test(raw) == expected

  # Coverage: fails until the library behaves.
  @test MyPkg.parse_terms(raw) == expected
  ```

## 10. Threading is deterministic when the kernel has no memory

- **Symptom**: you need to promise that a threaded batch function returns
  bit-identical results to the serial one, at any thread count.
- **Cause**: that promise holds only for element-wise kernels: no
  reduction, no running accumulator, no `@fastmath`, and no mutable global
  state. Chunking such a loop changes its bounds and nothing else.
- **Rule**: before writing threaded code, check that the module has no
  mutable globals (a `grep` for `Ref{` and non-constant globals is enough),
  run the suite at several thread counts on the unchanged code, and keep the
  serial kernel as the one implementation each chunk calls. Add the
  threaded variant as a separate name; do not make an existing function
  start spawning tasks.
- **Example**:
  ```julia
  @test scale_threaded!(similar(a), a, 2.0) == scale!(similar(a), a, 2.0)  # ==, not ≈
  # A fast path that must not spawn: a Task allocates, so zero bytes proves it.
  @test bytes_for_threaded_small_input() == 0
  ```

## 11. Check a new export against the built module, not just `Base`

- **Symptom**: adding `const Length = ...` makes the package fail to load,
  or makes `Vector{Float64}` ambiguous in user code.
- **Cause**: the name is already bound, either by `Base` or by a package
  your module brings in with `using`. `isdefined(Base, :Length)` misses the
  second case.
- **Rule**: before exporting new names, check each one against your own
  loaded module, whose bindings include everything its `using` statements
  imported. When methods are added to `Base` operators, also run
  `Test.detect_ambiguities`.
- **Example**:
  ```julia
  using MyPkg, Test
  candidates = [:Length, :Area, :Volume]
  filter(s -> isdefined(MyPkg, s), candidates)        # must be empty before defining
  @test isempty(detect_ambiguities(MyPkg; recursive = false))
  ```

## 12. Default positional arguments define more than one method

- **Symptom**: an assertion such as `length(methods(f)) == 1` fails after
  a harmless-looking signature change.
- **Cause**: `f(a, b, c = 0)` defines `f(a, b)` and `f(a, b, c)`. Each
  default positional argument adds a method.
- **Rule**: assert the property you mean, such as which argument types the
  methods accept, rather than a method count.
- **Example**:
  ```julia
  f(a, b, c = 0) = a + b + c
  length(methods(f))                                  # 2
  @test all(m -> m.sig <: Tuple{typeof(f), Any, Any, Vararg}, methods(f))
  ```

## 13. A hardware test must fail when the hardware is missing

- **Symptom**: a GPU test suite is green on a machine with no usable GPU, or
  on one whose GPU is listed by the driver tools but cannot be initialised.
- **Cause**: the tests guard each device call with `if !available; return;
  end`. A test that returns early counts as a pass, so the run proves
  nothing about the device.
- **Rule**: make the hardware suite its own entry point and have it raise
  when no functional device exists. Keep the "no device" behaviour as a
  separate test, and run that one on a GPU machine too by hiding the device.
  When a device is unexpectedly unavailable, ask for the reason before
  touching the code: `CUDA.functional(true)` throws the underlying error
  where `CUDA.functional()` only returns `false`.
- **Example**:
  ```julia
  using Test, CUDA

  # Hardware suite: no device is an error, never a skip.
  CUDA.functional() || error("no functional CUDA device; no hardware tests ran")
  @testset "device results match the CPU" begin
      x = rand(Float32, 1024)
      @test Array(CuArray(x) .* 2) ≈ x .* 2
  end
  ```
  ```sh
  # The same machine can run the no-device branch.
  CUDA_VISIBLE_DEVICES="" julia --project test/no_device.jl
  ```

## 14. A package-manager crash under CPU emulation is not a dependency bug

- **Symptom**: `Pkg.add` or `Pkg.test` dies with `signal 11` while
  downloading artifacts or precompiling, and the same command passes on a
  rerun or on another machine.
- **Cause**: the process is an x86-64 Julia running under CPU emulation, for
  example an x86-64 Linux container on an ARM laptop. The crash is in the
  runtime, not in the package being installed.
- **Rule**: before recording that a dependency "does not install" on some
  Julia version, check whether the CPU is emulated, and reproduce on native
  hardware. Write the environment down next to the result. A crash log that
  omits it sends the next reader after the wrong cause. The same holds for
  threads: under emulation a multi-threaded program can crash inside the
  scheduler or the compiler with no fault of its own, most readily when
  several threads compile the same new method at once. Do not "harden" the
  code until the crash reproduces on native hardware, and when a change makes
  the crash go away, time the function at two thread counts to see that it
  still runs in parallel.
- **Example**:
  ```julia
  # On Linux, an emulated x86-64 guest on Apple silicon reports itself.
  emulated = Sys.islinux() && occursin("VirtualApple", read("/proc/cpuinfo", String))
  emulated && @warn "x86-64 under emulation: treat crashes here as environmental"
  ```
  Package manager output is also buffered when it is not a terminal, so a
  log that has been silent for minutes may belong to a healthy install.
  Look for live precompilation workers with `ps` before calling it hung.

## 15. `Task(f)` plus `schedule` does not run in parallel

- **Symptom**: a function with `parallel` in its name returns correct results
  but is no faster with more threads, and one core does all the work.
- **Cause**: a task created with `Task(f)`, `@task` or `@async` is sticky. It
  stays on the thread that scheduled it, so several such tasks take turns on
  one thread. `Threads.@spawn` is the way out. Clearing `task.sticky` by hand
  is not enough: from Julia 1.12 the main task runs on the interactive
  thread, a task made with `Task(f)` inherits that pool, and a pool of one
  thread has nowhere to move it. `Threads.@spawn` also puts the task in the
  default pool.
- **Rule**: start parallel work with `Threads.@spawn`. Then test the
  parallelism itself. A test that compares the threaded result with the
  serial one passes whether or not anything ran in parallel, so add one that
  records where the chunks ran, and time the function at two thread counts
  before claiming a speedup.
- **Example**:
  ```julia
  busy(n) = sum(sin, 1:n)

  # Sticky: with four threads, all four chunks still run on one thread.
  function chunk_threads_sticky(chunks)
      ids = zeros(Int, chunks)
      tasks = map(1:chunks) do chunk
          schedule(Task(() -> (ids[chunk] = Threads.threadid(); busy(10^7))))
      end
      foreach(wait, tasks)
      ids
  end

  # Free to migrate: the chunks spread over the available threads.
  function chunk_threads_spawned(chunks)
      ids = zeros(Int, chunks)
      @sync for chunk in 1:chunks
          Threads.@spawn (ids[chunk] = Threads.threadid(); busy(10^7))
      end
      ids
  end

  if Threads.nthreads() > 1
      @test length(unique(chunk_threads_sticky(4))) == 1
      @test length(unique(chunk_threads_spawned(4))) > 1
  end
  ```

## 16. An allocation measured in a normal session can differ under `Pkg.test`

- **Symptom**: `@test (@allocated f(x)) == 0` passes when the test file is run
  with `julia --project test/file.jl` and fails inside `Pkg.test`, with an
  allocation of a few hundred bytes per call.
- **Cause**: `Pkg.test` runs the tests with `--check-bounds=yes`, which turns
  every `@inbounds` back into a checked access. A mutable static buffer that
  is written at computed indices can then throw, so the compiler no longer
  keeps it on the stack. The function is as allocation-free as before in
  normal use; the measurement is of a different build of it.
- **Rule**: run a new allocation assertion through `Pkg.test` before
  committing it, not only through the REPL or a direct run of the file. When
  the function under test builds on a kernel that allocates under bounds
  checking, state the budget relative to that kernel, or assert zero only when
  `Base.JLOptions().check_bounds != 1`. Do not rewrite a correct kernel to
  silence a number that only exists in the test harness.
- **Example**:
  ```julia
  using StaticArrays

  const TABLE = [(mod(7i + 3j, 32) + 1, isodd(i + j) ? -1.0 : 1.0) for i in 1:32, j in 1:32]

  function table_product(a::SVector{32, Float64}, b::SVector{32, Float64})
      out = zeros(MVector{32, Float64})
      @inbounds for i in 1:32, j in 1:32
          slot, sign = TABLE[i, j]
          out[slot] += sign * a[i] * b[j]
      end
      SVector{32, Float64}(out)
  end

  allocated(a, b) = @allocated table_product(a, b)
  # julia script.jl                      -> 0 bytes
  # julia --check-bounds=yes script.jl   -> 272 bytes, as under Pkg.test
  ```
