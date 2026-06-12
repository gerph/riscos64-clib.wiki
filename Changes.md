# Changes

The changelog tries to follow <https://keepachangelog.com/>, with the following definitions used for the sections:

- **Security**: Changes which affect security (whatever type of change they might be).
- **Added**: New features, or implemented functionality.
- **Changed**: Existing features, or interfaces, which have been updated. Unless it's a large functionality change, stubs being implemented or made configurable fall into this group.
- **Fixed**: Bugs in the implementation which have been addressed. This does not include the addition of missing functionality unless that functionality was meant to be present.
- **Removed**: Features or implementations which have been removed and are no longer present.

Internal and design changes are not documented here, unless they impact the behaviour of the system.




## 0.29 (12 Jun 2026)

### Changed
- linking: When creating relocations, `riscos64-mkreloc` now accepts symbols starting with numbers to work with rust.

### Fixed
- stdio: Fix for `%p` formatting producing only 32-bit values.
- stdlib: `calloc` now zeros the entire memory region, not just the first `size` bytes.


## 0.28 (25 May 2026)

### Fixed
- stdio: `sprintf` with an empty format string now returns a single terminator, rather than leaving the buffer unchanged.


## 0.27 (15 May 2026)

### Fixed
- libsupc++: Fix for the failure to link when allocators used (outline atomics using LSE).


## 0.26 (15 May 2026)

### Added
- libsupc++: `libsupc++` is now supplied as part of the build.

### Changed
- kernel: The `_kernel_*` typedefs now have structure names.
- kernel: Register widths are now defined for the SWI calls.
- tools: Unknown symbol relocation is no longer fatal in riscos-mkreloc to leave the linker to report error.

### Fixed
- builtins: LSE is disabled, so code which looks for it won't fail.


## 0.25 (15 Feb 2026)

### Changed
- stdio: `printf` now handles `%u` as a 32-bit value.
- stdio: `sscanf` now handles `%x`, `%X`, `%o`, and `%u` numeric formats.
- stdio: `sscanf` now handles leading space skipping on numeric formats.
- stdio: `sscanf` now handles `%c` character formats.
- stdio: `sscanf` now handles field widths on `%c`, and `%s` formats.
- stdio: `sscanf` now handles `%n` offset format.
- stdio: `sscanf` now handles parameter widths `h`, `hh`, `l`, `ll`, `z`, `j`, and `t`.
- stdio: `sscanf` now handles skipped conversions.
- swis: Guards added to the `swis.h` header.
- stdio: `printf` family of functions now handle FP formatting.


## 0.23 (30 Dec 2025)

### Security
- kernel: `_kernel_call` is now implemented.
- callx: `_callx`, like `_swix` is now implemented.

### Added
- math: `sincos` and `sincosf` are now implemented.

### Changed
- stdio: `sscanf` now supports `%d` and `%i` formats.

### Fixed
- signal: Update signal to have an alias of `__sysv_signal` to satisfy renamed symbols.
- linking: The `.internal` symbol prefix is now ignored, just like the `.hidden` prefix.
- stdio: `fgets` now reads a full line for file handles (previously would read only a single character).
- stdio: `sscanf` now handles literal characters (previously would fail to skip over them).


## 0.22 (08 Nov 2025)

### Added
- stdlib: `mktemp` now implemented.

### Changed
- linking: `riscos64-addsignatures` now trims the `.hidden ` labels from hidden symbols.

### Fixed
- stdio: `fgetc` and `_kernel_osbget` no longer return 0 for every call.


## 0.21 (02 Nov 2025)

### Added
- maths: `frexp`, `frexpf`, `frexpl` functions.
- string: `strcoll`, `strxfrm` functions.
- time: `difftime`, `mktime` functions.
- stdio: `fscanf`, `vfscanf` functions.

### Fixed
- stdlib: `rand()` no longer returns the same value on every call.
- kernel: Corrected name of `_kernel_NONX` in `kernel.h` header.
- swis: `_swi` now returns the correct register when `_RETURN()` is used.
- stdio: `fputs` no longer appends a newline after the string.


## 0.20 (13 Oct 2025)

### Fixed
- tools: `robuild64` environment has been fixed now so that it's possible to use much more easily.


## 0.19 (04 Oct 2025)

### Added
- kernel: `_kernel_raise_error` is now implemented.
- math: New functions: `log10`, `log2`, `cbrt`, `cbrtf`, `cbrtl`, `fmax`, `fmaxf`, `fmaxl`, `fmin`, `fminf`, `fminl`, `scalbnf`.
- math: New functions: `cosh`, `coshf`, `sinh`, `sinhf`, `tanh`, `tanhf`.
- math: New functions: `roundl`, `round` `roundf`, `exp`, `expf`, `expm1`, `expm1f`.
- math: New functions: `cimag`, `cimagf`, `cimagl`, `creal`, `crealf`, `creall`.

### Changed
- environment: Zero-init code for absolutes now checks whether there is enough memory before starting.
- stdlib: `atexit` now handles 32 registered functions (previously only handled 8).
- stdio: Character input from console now echos and returns `\n` for keyboard return (previously only returned raw characters).
- signal: Slight memory saving in the escape handler.

### Fixed
- kernel: `_kernel_osfile` and `__osfile2`/`__osfile3` now call the correct SWI (previously called `OS_Args`).
- linking: Hidden symbols are now recognised and not faulted.


## 0.18 (21 Aug 2025)

### Added
- kernel: `_kernel_osbget` is now implemented.
- environment: Commands now support redirection when supplied on the command line.
- clib: Added support for constructor/destructor calls within the C library operations.
- stdlib: `system` can now handle `chain:` type calls (but not `call:` type calls).
- stdio: `open_memstream` is now implemented (a POSIX function).
- stdio: The magic `:tt` filename is now supported to reopen the console handles.
- stdio: `fopen` now supports appending to files with the `a` mode.
- backtrace: Fix for hex conversion of 0 values not being aligned.

### Changed
- docs: `riscos64-mkreloc` now includes documentation for the relocation table format.
- clib: The error handler now reports a backtrace when it is called.
- stdio: EOF should now be handled more reliably, and remains sticky after being detected.
- stdio: `clearerr` will now clear the EOF state (although we still don't support error states).
- time: Reading lines or characters from `stdin` now freezes the `clock()`.
- backtrace: Checks for address range of parameters, to identify corrupt stacks.
- linking: Overlong function names are now truncated in signatures, rather than having their name omitted entirely.
- linking: R/W regions within absolutes and modules are now aligned to a page boundary.
- linking: Relocation table will now be created in a compact format so that it takes less space for most binaries.
- linking: Relocation code may be replaced by creating a routine `__RelocCode`.

### Fixed
- string: `strcat` and `strncat` actually append to the string now (previously would append after the terminator).
- stdio: Fix for `fgets` failing to include the trailing newline in the read line.
- stdio: `printf`/`sprintf`/`fprintf` now do nothing when supplied with `NULL` as the format string (previously crashed).
- stdio: Fix for `freopen` on stdin, stdout, or stderr causing a backtrace.
- kernel: Ensured that the SWIs are correctly flagged as functions in assembler.
- linking: More fixes for the relocation table, now allowing the relocation of symbols referencing the `.rodata` section, and references from the `.data.rel.ro` section.


## 0.17 (01 Aug 2025)

### Added
- docs: Changelog files created, to manange the release notes better.
- kernel: New implementation of `_kernel_osbyte`, `_kernel_fpavailable`.
- builtins: New implementation of `__multf3`, `__divtf3`, `__floatunditf`, `__floatunsitf`, `__fixunstfdi`, `__trunctfsf2`
- string: New implementation of `strtold`, `strtoll`, `stroull`
- math: New implementation of `ldexpl`, `scalbnl`, `copysignl`
- tests: `time` test is now run as part of tests.

### Changed
- docs: Project name changed to `riscos64-clib`.
- kernel: `kernel.h` includes beter documentation of functions.
- linking: `.data.ro` sections are now included in the executable outputs when linker scripts used (as used by `tcc`).

### Fixed
- kernel: `_kernel_last_oserror` is now set properly for `_kernel_osargs`, `_kernel_osfind` (and thus `fopen`), `_kernel_osword`, `_kernel_osgbpb`, `_kernel_oswrch`
- kernel: `_kernel_hostos` no longer calls `OS_CLI` (previously the wrong SWI was called).
- string: `strchr` and `strrchr` now return the string length when passed NUL as the char to look for.
- stdio: `printf` of 0 with 0 precision is now empty string (previously was a `0`)
- stdio: `puts` no longer crashes when `stdout` is sent to an output file.
- tests: `test_printf2` now reports failure status.


## 0.16 (12 Jul 2025)

### Added
- string: New implementation of `atol`
- stdio: New implementation of `freopen`
- stdio: New implementation of `tmpfile`
- math: New implementation of `atan2`, `atan2f`, `atan2l`
- math: New implementation of `fmod`, `fmodf`, `fmodl`
- math: New implementation of `modf`, `modff`, `modfl`

### Changed
- environment: Library initialisation performance improvements.
- environment: Command line arguments in quotes are now handled (and escaping with `\"` works).
- kernel: Backtraces on failures will now look further for the function names.
- stdio: I/O system has been reworked to be easier to extend, and to support `freopen`.
- stdio: `printf` of strings should be more efficient for simple strings.
- stdio: `tmpnam` now falls back to using `$` if `<Wimp$ScrapDir>` isn't set and `$.tmp` does not exist.
- stdio: The old special `stdin`, `stdout` and `stderr` handles are now given proper `FILE` objects, and so should not cause problems for some functions.
- stdio: File operations which are inappropriate for the mode of the file (eg write to a file opened for reading) are now faulted.
- string: `strpbrk` has much better performance for 2 character search strings.
- string: `strcspn` has much better performance for 2 and 3 character search strings.
- string: `memcpy` optimised to not use a bare byte copy.
- linking: Utilities using `.bss` sections should no longer be faulted (the zero-initialisation area is appended to the binary).
- tests: Regression tests can be run in CI with reporting (previously tests were run but it was a pass-or-fail state).

### Fixed
- kernel: `_kernel_osfile` no longer crashes (previously would pass the wrong register to the SWI).
- kernel: `kernel.h` now includes `_kernel_system` function prototype.
- memory: `realloc` now copies the correct amount of data to the new region when the default o1heap is used (previously would overrun the new buffer if the memory was reduced).
- stdio: File handles are now closed on application exit (previously would not close the files at all).
- stdio: `puts` no longer crashes if passed `NULL`.
- stdio: `fputs` now includes the trailing newline after the written string.


## 0.15 (08 Jul 2025)

### Fixed
- linking: Fix for broken relocation tables which prevented most binaries from working.


## 0.14 (06 Jul 2025)

### Added
- kernel: Much improved support for `kernel.h` functions.
- ctypes: New `is<type>` ctypes functions.
- stdlib: New implementations of `strerror`, `perror`.
- string: New implementations of `strpbrk`.
- kernel: New implementations of `_kernel_hostos`, `_kernel_osrdch`, `_kernel_oswrch`, `_kernel_osfind`, `_kernel_osargs`, `_kernel_osgbpb`, `_kernel_osword`.
- stdio: New implementations of `setbuf`, `setvbuf` (stub functions).
- stdio: New implementations of `fgetpos`, `fsetpos`, `rewind`.
- stdio: New implementations of `ungetc` (single character supported).
- stdio: New implementations of `clearerr`, `ferror` (stub functions).
- math: New implementations of `labs`.
- linking: Better handling of relocations.
- tests: Built code is tested through the build service.

### Changed
- stdio: `errno` should be set on the FS functions.
- stdio: `stdin`, `stdout`, and `stderr` can now be closed (although they will still work).
- linking: `addsignatures` and `mkreloc` tools now report syntax messages.
- linking: Linker scripts now use more consistent naming conventions.

### Fixed
- kernel: `_kernel_setenv` now deletes variables (previously would access zero page).
- stdio: `snprintf` should now correctly terminate rather than overrun buffers.
- stdio: `fread` returns the correct item count when the item size is not 1.
- linking: `addsignatures` handles the binary files properly (previously could omit large numbers of signatures from files).


## 0.13 (21 May 2025)

### Added
- environment: Environment handlers are now present for rudimentary handling of escape, errors and exits.
- kernel: New functions: `_swi`
- stdlib: New functions: `bsearch`
- string: New functions: `strtok`
- signal: New functions: `signal`, `raise`
- time: New functions: `asctime`, `localtime`, `strftime`
- math: New functions: `ceil`, `nextafter`
- linking: Relocating code should now be possible using `riscos64-mkreloc`.
- modules: Example modules include a C example.

### Changed
- ctypes: `toupper` and `tolower` avoid relocation code now.
- string: `memset` is now more efficient.
- linking: Code should be linked as fPIC now.

### Fixed
- stdio: `fgets`, `gets` weren't reading the file at all.
- stdio: `fgets` now works for `stdin`, using `OS_ReadLine`.
- time: `time` wasn't reporting the correct epoch.


## 0.12 (21 Dec 2024)

### Added
- clib: Some GCC builtins added to allow linking some maths functions.
- math: New maths functions `cos`, `cosf`, `sin`, `sinf`, `tan`, `tanf`
- math: New maths functions `fabs`, `fabsf`, `floor`, `floorf`, `floorl`, `trunc`, `truncf`, `truncl`
- math: New maths functions `scalbn`

### Fixed
- stdio: Fix for some integer printf formats outputting an extra `\0`.

### Removed
- math: Maths functions added to replace stubs in BBC BASIC.


## 0.11 (16 Dec 2024)

### Fixed
- stdio: Fix for `\n` not being expanded when `fputc` is used on an output stream.


## 0.10 (16 Dec 2024)

### Added
- stdlib: `abs` is implemented.
- stdlib: `rand` and `random` (and `srand` and `srandom`) are implemented.
- stdio: `puts` is implemented.
- stdio: `fputs`, `fileno` and `isatty` are implemented.
- stdio: `sscanf` and `vsscanf` implemented, but only supports `%s`.

### Changed
- stdio: `printf`-like stack guard checks are now implemented.

### Fixed
- ctypes: `toupper` and `tolower` using the macros now works (only ISO 8859-1 table present).
- time: `time(NULL)` no longer crashes.


## 0.09 (12 Dec 2024)

### Fixed
- stdio: `%s` really honours newlines properly.


## 0.08 (12 Dec 2024)

### Added
- absolutes: New hello world program, from ROOL.

### Fixed
- stdio: Fix for `%s` not outputting newlines properly.


## 0.07 (05 Dec 2024)

### Added
- ctypes: Implementation of `toupper`, `tolower`.
- stdlib: Implementation of `abort`.
- string: Implementation of `atoi`.
- stdio: Implementation of `remove`, `rename`, `tmpnam`.
- time: Implementation of `time` and `gmtime`.
- release: Rudimentary implementation of a build tool, `robuild64`, although the build environment will supplant this in the future.

### Changed
- environment: The `abort` implementation gives a backtrace, as well as it can.
- internal: Many of the files split up so that functions aren't linked if they aren't needed.

### Fixed
- time: `clock` now uses the program's start time as the base time, not the boot of the OS.
- linking: Function signature stamping should now recognise local symbols as well as global symbols.


## 0.06 (26 Oct 2024)

### Added
- string: `strtoul` supported.

### Changed
- stdio: `printf` now supports `*` modifier for the field width.
- stdio: `printf` handles more data types (byte, halfword, `size_t` and `ptrdiff_t`).
- stdio: `printf` handles left and right alignment on strings, hex and decimal values.
- stdio: `printf` handles alternate string output.
- stdio: `printf` has improved performance for decimal number printing.
- stdio: `printf` handles sign and precision for most numeric arguments.
- assert: `assert` now prints file and function.
- assert: `assert` now prints facktrace when an assertion happens.

### Fixed
- kernel: Fixes for the assembler functions not updating FP.
- stdio: `printf` now handles field width > 9 which was not being recognised.
- string: `strchr`/`strrchr` now truncate the wanted character to a single byte.
- release: This release includes the actual binary archives (the 0.05 should have included them, but a bug prevented them being attached).


## 0.05 (03 Sep 2024)

### Changed
- clib: We now create an exported library that can be used more easily, in releases.
- memory: Heap management can now be overridden with different heap allocators - defaults to an O(1) heap manager.
- stdio: `sprintf` supports `%X`, and the `%ll`, and `%h` modifiers are now supported.

### Fixed
- kernel: `_kernel_oscli` now returns the state the right way around.
- stdio: `FILE` handles now check they are being passed properly.
- stdio: Better handling of stdin, stdout and stderr being passed into the file functions.


## 0.04 (16 Aug 2024)

### Added
- environment: `os_*` calls are now `__os_*` calls to avoid issues with OSLib.
- environment: `exit` handling is much cleaner, and will clear up `FILE` objects which were opened.
- kernel: Support for `_swix` and `_kernel_swi`.
- kernel: Environment calls `getenv`, `_kernel_getenv` and `_kernel_setenv` are now implemented.
- stdlib: `qsort` is now supported.
- stdlib: `longjmp` and `setjmp` now implemented.
- string: A few string functions added: `strncat`, `strspn`, `strcspn`.
- math: `sin` and `cos` are implemented
- linking: Zero init is now performed.
- linking: Module linkage with _clib_initialisemodule and _clib_finalisemodule is now supported.
- absolutes: A `crash` absolute is provided, which will crash, allowing test of traceback.
- absolutes: A `hello_world_printf` absolute uses the C library's `printf` function.
- modules: Modules are supported and live in the `modules` directory.
- modules: A simple module which will initialise and print messages has been created.
- utilities: Utilities are supported and live in the utilities directories.
- utilities: A simple `hello world` utility has been created.

### Changed
- memory: Heap allocations now use application space rather than zero-init area, and will use `OS_Heap` rather than simple allocation.
- linking: Improved AIF header definition.
- absolutes: Absolutes are now in the absolutes directory

### Fixed
- environment: Application startup now calls `main` having decoded the entry string into `argv`.


## 0.03 (13 Jul 2024)

### Changed
- kernel: Exported SWIs updated for cog requirements.

### Fixed
- absolutes: Updated cog to animate properly, using bank flipping and a short delay.
- absolutes: Removed redundant data from cog, as only a single frame is needed.


## 0.02 (13 Jul 2024)

### Added
- linking: Added an option for adding function signatures to the binaries.

### Changed
- linking: Improved AArch64 AIF header, to allow it to generate errors on 32-bit systems.


## 0.01 (06 Jun 2024)

### Added
- absolutes: `hello_world` now prints out a simple Hello World.
- absolutes: `cog` draws a Cog on the screen using the Draw module.


