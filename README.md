# GCC `-Warray-bounds` false positive

Minimal C++ reproducer for a GCC `-Warray-bounds` false positive on an
inlined, bounds-checked `std::vector<std::pair<int, int>>` access.

The function returns before indexing when `index >= values.size()`. With
optimization enabled, the call using `index == values.size()` is nevertheless
diagnosed as an out-of-bounds access.

## Status

**Still reproducible in stable GCC releases as of 2026-12-10.**

The unchanged `test.cpp` was compiled with the official GCC Docker images
targeting Linux x86-64 (`linux/amd64`) using
`-std=c++23 -O2 -Wall -Wextra -Werror -c`.

| GCC version | Result |
| --- | --- |
| 13.3.0 | False positive reproduced |
| 13.5.0 | False positive reproduced |
| 14.2.0 | False positive reproduced |
| 14.4.0 | False positive reproduced |
| 15.3.0 | False positive reproduced |
| 16.2.0 | False positive reproduced |

All six versions emitted the same `-Werror=array-bounds=` diagnostic.
The table records actual test results, not claims about untested versions.

## Reproduce

With GCC installed:

```bash
g++ -std=c++23 -O2 -Wall -Wextra -Werror -c test.cpp -o /tmp/test.o
```

Or use an official Docker image from the repository root (works on Apple
Silicon with x86-64 emulation):

```bash
docker run --rm --platform linux/amd64 -v "$PWD:/src:ro" -w /src gcc:16.2.0 g++ -std=c++23 -O2 -Wall -Wextra -Werror -c test.cpp -o /tmp/test.o
```

Observed diagnostic:

```text
error: array subscript 3 is outside array bounds of
       'std::pair<int, int> [3]' [-Werror=array-bounds=]
```

The optional Xmake test (originally verified with Xmake 3.1.1) treats the
expected compilation failure as success:

```bash
xmake test
```

## Continuous integration

[GitHub Actions](https://github.com/H-Shen/gcc-warray-bounds-false-positive/actions/workflows/ci.yml)
runs the six pinned stable GCC versions in independent matrix jobs on push,
pull request and manual dispatch. Each job must reproduce the expected
array-bounds diagnostic at the guarded access.

A passing job means the bug is reproduced, not that the compiler is fixed.
Successful compilation, unrelated compilation failures and Docker setup
failures are reported as CI failures. If a pinned image no longer reproduces
the diagnostic, investigate and update the expected status based on evidence.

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
