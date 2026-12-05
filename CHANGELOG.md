# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Calendar Versioning](https://calver.org/).
The **first number** of the version is the year.
The **second number** is incremented with each release, starting at 1 for each year.
The **third number** is when we need to start branches for older releases (only for emergencies).

<!-- changelog follows -->


## [Unreleased](https://github.com/hynek/argon2-cffi-bindings/compare/26.2.0...HEAD)

<!-- [[[cog
# Extract commit ID; refresh using `tox -e cog`
import subprocess
out = subprocess.check_output(["git", "submodule"], text=True)
id = out.strip().split(" ", 1)[0]
link = f'[**`{id[:7]}`**](https://github.com/P-H-C/phc-winner-argon2/commit/{id})'
print(f"Vendoring *Argon2* @ {link}.")
]]] -->
Vendoring *Argon2* @ [**`f57e61e`**](https://github.com/P-H-C/phc-winner-argon2/commit/f57e61e19229e23c4445b85494dbf7c07de721cb).
<!-- [[[end]]] -->


## [26.2.0](https://github.com/hynek/argon2-cffi-bindings/compare/26.1.0...26.2.0) - 2026-11-13


Vendoring *Argon2* @ [**`f57e61e`**](https://github.com/P-H-C/phc-winner-argon2/commit/f57e61e19229e23c4445b85494dbf7c07de721cb).


### Added

- Free-threaded stable ABI ([PEP 803](https://peps.python.org/pep-0803/)) wheels.
  Free-threaded CPython 3.15 and later is covered by a single `cp315-abi3.abi3t` wheel that also installs on GIL-enabled CPython 3.15+.
  [#143](https://github.com/hynek/argon2-cffi-bindings/pull/143)


## [26.1.0](https://github.com/hynek/argon2-cffi-bindings/compare/25.1.0...26.1.0) - 2026-08-20


Vendoring *Argon2* @ [**`f57e61e`**](https://github.com/P-H-C/phc-winner-argon2/commit/f57e61e19229e23c4445b85494dbf7c07de721cb).


### Added

- Python 3.15 wheels.
  [#112](https://github.com/hynek/argon2-cffi-bindings/pull/112)

- PyPy 3.11 wheels.

- Linux on RISC-V 64bit wheels.
  [#106](https://github.com/hynek/argon2-cffi-bindings/pull/106)

- *pyemscripten* wheels for Python 3.13 and 3.14.
  [#129](https://github.com/hynek/argon2-cffi-bindings/pull/129)


### Changed

- The bindings are now built with [*scikit-build-core*](https://scikit-build-core.readthedocs.io/) and CMake instead of *setuptools*.
  The C source for the extension module is generated from `_ffi.cdef.txt` and `_ffi.csrc.c` using CFFI's [`cffi-gen-src`](https://cffi.readthedocs.io/en/stable/cffi-gen-src.html) tool and committed to the repository as `_ffi.c`.
  The build compiles that file directly and needs no CFFI at build time.
  Building from source requires CMake now.
  If none is found, it is downloaded automatically as part of the build.
  [#173](https://github.com/hynek/argon2-cffi-bindings/pull/173)


### Removed

- Python 3.9 support.
  [#173](https://github.com/hynek/argon2-cffi-bindings/pull/173)

- Python 3.13t wheels.
  Free-threading on 3.13 was always only experimental and both [*manylinux*](https://github.com/pypa/manylinux/issues/1882) and [*cibuildwheel*](https://github.com/pypa/cibuildwheel/pull/2684) dropped support for it.


- macOS on Intel (x86-64) CPUs.


## [25.1.0](https://github.com/hynek/argon2-cffi-bindings/compare/21.2.0...25.1.0) - 2025-07-30


Vendoring Argon2 @ [**`f57e61e`**](https://github.com/P-H-C/phc-winner-argon2/commit/f57e61e19229e23c4445b85494dbf7c07de721cb).


### Added

- Official Python 3.12, 3.13, and 3.14 support.
  No code or packaging changes were necessary.

- Support for free-threading (aka nogil) on Python 3.14.
  [#70](https://github.com/hynek/argon2-cffi-bindings/pull/70)
  [#93](https://github.com/hynek/argon2-cffi-bindings/pull/93)

- Wheels for Windows on ARM64.
  [#83](https://github.com/hynek/argon2-cffi-bindings/pull/83)


### Removed

- Python 3.6, 3.7, and 3.8 support.
  There is very little activity on the bindings repo, so it doesn't make sense to carry around the build complexity of those ancient Python versions.
  The [21.2.0 wheels on PyPI](https://pypi.org/project/argon2-cffi-bindings/21.2.0/) include support for Python 3.6 and are based on the same Argon2 version.


## [21.2.0](https://github.com/hynek/argon2-cffi-bindings/compare/21.1.0...21.2.0) - 2021-12-01

Vendoring Argon2 @ [**`f57e61e`**](https://github.com/P-H-C/phc-winner-argon2/commit/f57e61e19229e23c4445b85494dbf7c07de721cb).


### Added

- Native macOS wheels for Apple Silicon (`universal2`).
  [#2](https://github.com/hynek/argon2-cffi-bindings/pull/2)

### Changed

- The compilation of the vendored Argon2 C library is now left to CFFI.
  This prevents the accidental usage of a system-wide Argon2 installation.
  [#1](https://github.com/hynek/argon2-cffi-bindings/pull/1)


## [21.1.0](https://github.com/hynek/argon2-cffi-bindings/releases/tag/21.1.0) - 2021-11-28

Vendoring Argon2 @ [**`f57e61e`**](https://github.com/P-H-C/phc-winner-argon2/commit/f57e61e19229e23c4445b85494dbf7c07de721cb).

### Added

- Initial import from [*argon2-cffi*](https://github.com/hynek/argon2-cffi).
