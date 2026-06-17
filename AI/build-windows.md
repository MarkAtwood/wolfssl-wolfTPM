# Building wolfTPM on Windows

## Prerequisites

wolfTPM requires wolfSSL/wolfCrypt. Build or install wolfSSL first. The simplest path on Windows is to build wolfSSL with CMake targeting the same Visual Studio toolchain you will use for wolfTPM.

```cmd
cd wolfssl
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022" -A x64 -DWOLFSSL_WOLFTPM=yes
cmake --build . --config Release
cmake --install . --config Release
```

## CMake (recommended)

```cmd
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

On Windows, CMake auto-selects `WOLFTPM_INTERFACE=WINAPI`, which uses the Windows TBS (TPM Base Services) API to communicate with the system TPM. No additional flags are needed for the built-in Windows TPM.

For other architectures:

```cmd
:: Win32
cmake .. -G "Visual Studio 17 2022" -A Win32

:: ARM64
cmake .. -G "Visual Studio 17 2022" -A ARM64
```

### Enabling features with CMake

```cmd
:: Software TPM simulator (socket transport) instead of Windows TBS
cmake .. -G "Visual Studio 17 2022" -A x64 -DWOLFTPM_INTERFACE=SWTPM

:: Debug logging
cmake .. -G "Visual Studio 17 2022" -A x64 -DWOLFTPM_DEBUG=yes

:: Built-in firmware TPM (note: fwTPM TIS/SHM transport requires Linux;
:: on Windows use --enable-swtpm socket transport with fwTPM)
cmake .. -G "Visual Studio 17 2022" -A x64 -DWOLFTPM_FWTPM=yes -DWOLFTPM_INTERFACE=SWTPM
```

Run `cmake -LH ..` to list all available options with descriptions.

### VS Code integration

Install the CMake Tools extension, open the wolfTPM directory, and select the appropriate generator. CMake Tools will detect the `CMakeLists.txt` automatically. Set `WOLFTPM_INTERFACE` via the CMake Tools settings or a `CMakeUserPresets.json`.

## Visual Studio solution (alternative)

A pre-built Visual Studio solution is available at `IDE/VisualStudio/wolftpm.sln`. It includes projects for:

- `wolftpm.vcxproj` — the wolfTPM client library
- `wolftpm_test.vcxproj` — crypto and wrap tests (using wolfcrypt_test.vcxproj)
- `wrap_test.vcxproj` — wrapper API test
- `wolfssl.vcxproj` — wolfSSL dependency

Open in Visual Studio 2019 or later and build the solution in Release or Debug configuration for x64 or Win32.

Command-line build (from a Developer Command Prompt):

```cmd
msbuild /m /p:Platform=x64 /p:Configuration=Release IDE\VisualStudio\wolftpm.sln
```

The solution uses the Windows TBS interface by default. To use the swtpm socket transport, add `WOLFTPM_SWTPM` to the preprocessor defines in the `wolftpm.vcxproj` property page. A `user_settings.h` in `IDE/VisualStudio/` controls wolfSSL/wolfCrypt feature selection.

## Running Tests on Windows

With the CMake build:

```cmd
cd build
ctest -C Release
```

With the Visual Studio solution, run `IDE\VisualStudio\x64\Release\wrap_test.exe` from a command prompt. An swtpm process must be listening on port 2321 if the swtpm interface was selected, or the system TPM must be accessible via TBS.
