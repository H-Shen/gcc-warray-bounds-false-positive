# GCC `-Warray-bounds` false positive

Minimal C++ reproducers for a GCC `-Warray-bounds` false positive on an
inlined, bounds-checked `std::vector<std::pair<int, int>>` access.

The function returns before indexing when `index >= values.size()`. With
optimization enabled, the call using `index == values.size()` is nevertheless
diagnosed as an out-of-bounds access.

| File | Elements | Call |
| --- | --- | --- |
| `test.cpp` | 3 | `test(values, 3)` |
| `test_even.cpp` | 10 | `test(values, 10)` |

`test_even.cpp` exists because GCC 17 trunk hides `test.cpp` without fixing
the bug; see [GCC 17 trunk](#gcc-17-trunk-masked-not-fixed).

## Status

**Still reproducible in stable GCC releases as of 2026-12-11.**

Both files were compiled unchanged with the official GCC Docker images
targeting Linux x86-64 (`linux/amd64`) using
`-std=c++23 -O2 -Wall -Wextra -Werror -c`.

| GCC version | `test.cpp` | `test_even.cpp` |
| --- | --- | --- |
| 13.3.0 | False positive reproduced | False positive reproduced |
| 13.5.0 | False positive reproduced | False positive reproduced |
| 14.2.0 | False positive reproduced | False positive reproduced |
| 14.4.0 | False positive reproduced | False positive reproduced |
| 15.3.0 | False positive reproduced | False positive reproduced |
| 16.2.0 | False positive reproduced | False positive reproduced |
| 17 trunk (`2af099d3d91`, aarch64) | Not diagnosed (masked) | False positive reproduced |

Every reproduced case emitted a `-Werror=array-bounds=` diagnostic at the
guarded access. The table records actual test results, not claims about
untested versions. GCC 17 trunk was built from source and tested on
aarch64 Linux only.

## Reproduce

With GCC installed:

```bash
g++ -std=c++23 -O2 -Wall -Wextra -Werror -c test.cpp -o /tmp/test.o
g++ -std=c++23 -O2 -Wall -Wextra -Werror -c test_even.cpp -o /tmp/test_even.o
```

Or use an official Docker image from the repository root (works on Apple
Silicon with x86-64 emulation):

```bash
docker run --rm --platform linux/amd64 -v "$PWD:/src:ro" -w /src gcc:16.2.0 g++ -std=c++23 -O2 -Wall -Wextra -Werror -c test.cpp -o /tmp/test.o
```

Observed diagnostics (GCC 13.3.0 to 16.2.0):

```text
test.cpp:      error: array subscript 3 is outside array bounds of
               'std::pair<int, int> [3]' [-Werror=array-bounds=]
test_even.cpp: error: array subscript 10 is outside array bounds of
               'std::pair<int, int> [10]' [-Werror=array-bounds=]
```

GCC 17 trunk reports `test_even.cpp` against `'void [80]'` instead.

The optional Xmake test (originally verified with Xmake 3.1.1) covers
`test.cpp` only and treats the expected compilation failure as success:

```bash
xmake test
```

## Root cause

At `-O2`, `-Warray-bounds` runs during the first VRP pass. In `main`, after
inlining, GCC already knows that the vector's storage came from
`operator new(24)`. However, `_M_finish` is the pointer returned by the
element-by-element copy loop in `std::__uninitialized_copy_a`. At this point
GCC has not yet proved that the loop runs exactly three times, so
`size() == 3` is unknown. The guard `index >= size()` therefore cannot be
folded, and the access `values[3]` on the never-taken path is diagnosed
against the 24-byte object. Later passes do work out the size and delete the
path, but by then the warning has already been emitted.

## GCC 17 trunk: masked, not fixed

`test.cpp` stops warning on GCC 17 trunk, but the compiler is not fixed.

`git bisect` was run over libstdc++ while the compiler was held at GCC
16.2.0. The first commit that removes the `test.cpp` diagnostic is
[`acfdad706d8`](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=acfdad706d8acca6c4ed6ef3b63c2e02f1c47881)
*libstdc++: Use allocate_at_least in vector, string (P0401) [PR118030]*,
committed to master on 2026-05-19. Its parent `cce6cc2a791b` still warns.
This commit is not on `releases/gcc-16`.

| Compiler | libstdc++ headers | `test.cpp` |
| --- | --- | --- |
| GCC 16.2.0 | 16.2.0 | Warns |
| trunk | 16.2.0 | **Warns** |
| GCC 16.2.0 | trunk | Clean |
| trunk | trunk | Clean |

With that commit, `std::allocator` rounds each request up to
`__STDCPP_DEFAULT_NEW_ALIGNMENT__` (16 bytes) and the vector uses the extra
space as capacity. Three 8-byte pairs request 24 bytes but receive 32, so
`values[3]` (offset 24) is inside the allocated object and is no longer
reported. The guard is still not folded in time.

Results with the trunk toolchain, brace-initialising `n` elements of
`std::pair<int, int>` and calling `test(values, n)`:

| `n` | Bytes | GCC 16.2.0 | GCC 17 trunk |
| --- | --- | --- | --- |
| odd (1, 3, 5, 7, 9, 11) | 8, 24, …, 88 | Warns | Clean (rounded up) |
| even (2, 4, 6, 8, 10, 12) | 16, 32, …, 96 | Warns | **Warns** |

Three elements of `std::pair<long, long>` (16 bytes each, no rounding) also
still warn on trunk.

## Workaround: libstdc++ patch

The `patches/` directory contains a local libstdc++ workaround. It changes
`std::vector` construction from a forward range (initializer list,
forward iterators, sized range) so that `_M_finish` is set to `start + n`,
not to the pointer returned by the copy. GCC then knows `size() == n`
immediately, and the never-taken path is removed before `-Warray-bounds`
runs. Copying still goes through `std::__uninitialized_copy_a`, and the
behaviour when a copy throws is unchanged.

| Patch | Applies to |
| --- | --- |
| `libstdc++-vector-range-init-gcc13-14.2.patch` | GCC 13.3.0, 13.5.0, 14.2.0 |
| `libstdc++-vector-range-init-gcc14.4-16.patch` | GCC 14.4.0, 15.3.0, 16.2.0 |
| `libstdc++-vector-range-init-trunk.patch` | GCC source tree at `2af099d3d91` |

To patch an installed GCC (the path shown is for the official Docker images):

```bash
cd /usr/local/include/c++/16.2.0
patch -p3 < /path/to/patches/libstdc++-vector-range-init-gcc14.4-16.patch
```

To patch a GCC source tree, run `git apply` (or `patch -p1`) from the
top-level source directory.

Verified on the six pinned releases (official images, `linux/amd64`) after
patching the installed headers:

- `test.cpp` and `test_even.cpp` compile cleanly with
  `-O2 -Wall -Wextra -Werror`.
- An unguarded out-of-bounds access (`v[3]` on a 3-element vector) is still
  diagnosed.
- A runtime test passes at `-O0` and `-O2` with
  `-fsanitize=address,undefined`. It covers initializer lists, `std::list`
  iterators, empty lists, and a copy that throws partway (no leaks, no
  double destruction).

Additionally verified on aarch64 Linux:

- GCC 16.2.0 headers: odd and even `n` from 1 to 12 and `std::pair<long, long>`
  compile cleanly at `-O1`, `-O2` and `-O3`.
- Trunk: the same variants compile cleanly with the trunk compiler at `-O2`;
  an unguarded `v[4]` on a 4-element vector is still diagnosed; the libstdc++
  `23_containers/vector` conformance tests report 485 expected passes and
  no failures.

Limitations:

- Only this construction path is changed. Other paths that set `_M_finish`
  from a returned pointer, such as `vector(n, value)`, copy construction and
  `push_back` growth, were neither tested nor modified.
- This is a workaround in the library. The underlying compiler issue
  ([PR 110620](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=110620)) is
  unchanged.
- CI does not test the patches. Doing so would require building GCC or
  modifying the images' headers, which the CI intentionally does not do.

## Continuous integration

[GitHub Actions](https://github.com/H-Shen/gcc-warray-bounds-false-positive/actions/workflows/ci.yml)
runs the six pinned stable GCC versions in independent matrix jobs. Each job
must reproduce the expected array-bounds diagnostic at the guarded access in
both `test.cpp` and `test_even.cpp`. Both files are always checked, even if
the first one fails.

Runs are triggered by pushes to `main` and by pull requests, but only when
`test.cpp`, `test_even.cpp` or the workflow file changes. They can also be
started manually. A newer push cancels an in-progress run for the same ref,
and each job times out after 10 minutes.

A passing job means the bug is reproduced, not that the compiler is fixed.
Successful compilation, unrelated compilation failures and Docker setup
failures are reported as CI failures. If a pinned image no longer reproduces
the diagnostic, investigate and update the expected status based on evidence.
When GCC 17 is released, `test.cpp` is expected to stop reproducing because
of the libstdc++ change above; `test_even.cpp` is the case that tracks the
compiler bug.

## Related GCC PRs

- [PR 110620: spurious array-bounds](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=110620)
  is the direct upstream match. Its reproducer also uses an inlined,
  size-guarded access to `std::vector<std::pair<int, int>>` at `-O2`. GCC's
  analysis notes that the reported access is on a path which has not yet been
  proved unreachable when the warning runs; a later optimization removes it.
  This repository demonstrates the same issue using an early-return guard and
  `index == size()` at the call site.
- [PR 56456: bogus/missing `-Warray-bounds`](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=56456)
  is GCC's umbrella tracking bug for incorrect `-Warray-bounds` diagnostics;
  PR 110620 is linked to that tracker.
- [PR 118030](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=118030) is the
  libstdc++ `allocate_at_least` work whose commit masks `test.cpp` on GCC 17
  trunk.
