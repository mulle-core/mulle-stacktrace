## 0.6.0



* a plain ``add_subdirectory()`` consumer that links the library privately can again find installed-style headers such as ``<mulle-core/mulle-core.h>``
* whole-archive force-link propagation is now gated on CMake 3.30, so 3.24-3.29 no longer abort the generate step and older CMake falls back to a silent no-op



* Explain that mulle-stacktrace now defaults to libbacktrace as its stacktrace backend
* Point the install link at the current mulle-sde documentation site
* Drop the note claiming libbacktrace is bundled with no separate dependency


feature: support standalone builds of the embedded libbacktrace

* libbacktrace can now be built as a top-level CMake project on its own
* config and prefix headers are located in `mulle/` when sources are flattened by `clibmode=copy`


### 0.5.3











* DllMain is emitted again for Windows debug dynamic builds after mulle-core renamed `MULLE__CORE__ALL_LOAD_BUILD` to `MULLE__CORE__ALL__LOAD_BUILD`

### 0.5.2





* backend macro renamed to ``MULLE_STRACKTRACE_BACKEND`` so the execinfo backend is now actually enabled on Apple/BSD/Linux (previously ``MULLE_STRACKTRACE_STYLE`` was defined and ignored)
* new ``MULLE_STACKTRACE_NO_LIBBACKTRACE`` define to force-disable the libbacktrace backend at build time



* added missing license headers to internal include files
* corrected project name and copyright years in source file headers
* added API summary documentation link to README

### 0.5.1


feature: add Windows cross-compilation support

* add unwind library dependency for Windows platforms
* move libbacktrace include from public to private headers
* guard libbacktrace usage behind `_WIN32` check for non-Windows only
* rename export macro from `DEMO_GLOBAL/BUILD` to `MULLE__STACKTRACE_GLOBAL`
