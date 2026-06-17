# Building wolfTPM on Linux / macOS

## Prerequisites

wolfTPM depends on wolfSSL/wolfCrypt. Build and install wolfSSL first:

```bash
cd wolfssl
./autogen.sh    # requires autoconf, automake, libtool
./configure --enable-wolftpm
make
sudo make install
```

For post-quantum support, add `--enable-mldsa --enable-mlkem --enable-experimental` to the wolfSSL configure line. For FIPS-certified builds, contact support@wolfssl.com.

## Autotools (primary build system)

From a git checkout (not a release tarball), generate the configure script first:

```bash
./autogen.sh    # requires autoconf, automake, libtool
```

Then build and test:

```bash
./configure
make
make check      # runs all tests — do this before submitting any PR
sudo make install
```

On Linux x86_64 and aarch64, `./configure` auto-enables `--enable-swtpm` and `--enable-fwtpm` when no hardware vendor flag is specified. On other platforms or when a vendor flag is set, the default is hardware-only.

### Common configure flags

| Flag | Purpose |
|------|---------|
| `--enable-swtpm` | Software TPM simulator (socket transport, Microsoft TPM simulator protocol) |
| `--enable-fwtpm` | Built-in firmware TPM server (`fwtpm_server` binary) — no external simulator needed |
| `--enable-devtpm` | Use Linux kernel TPM driver (`/dev/tpmX`) |
| `--enable-infineon` | Infineon SLB9670 / SLB9672 TPM (SPI) |
| `--enable-infineon=slb9673` | Infineon SLB9673 (I2C; also requires `--enable-i2c --enable-advio`) |
| `--enable-st33` | STMicroelectronics ST33KTPMx / ST33TPHFx |
| `--enable-microchip` | Microchip ATTPM20 |
| `--enable-nuvoton` | Nuvoton NPCT650 / NPCT750 |
| `--enable-nations` | Nations Technologies NS350 / Z32H330 |
| `--enable-spi` | Intent flag for SPI hardware (disables auto-enabled swtpm/fwtpm defaults) |
| `--enable-i2c` | I2C transport |
| `--enable-mmio` | Memory-mapped I/O transport |
| `--enable-pqc` | Post-quantum ML-DSA / ML-KEM (lean subset; requires wolfSSL built with `--enable-mldsa --enable-mlkem --enable-experimental`) |
| `--enable-v185` | Full TPM 2.0 Library Spec v1.85 (all new commands including PQC) |
| `--enable-spdm` | SPDM 1.3 attestation (DMTF DSP0274) over TCG SPDM-over-TPM binding |
| `--enable-debug` | Debug symbols and wolfTPM debug logging |
| `--enable-autodetect` | Runtime detection of hardware vs. kernel driver vs. swtpm |

The full list is in `./configure --help`.

### Hardware TPM with Linux kernel driver

```bash
./configure --enable-devtpm
make
```

The library will open `/dev/tpm0` or `/dev/tpmrm0` (the resource-manager device). No root is needed if the user is in the `tss` group.

### Hardware TPM over direct SPI

```bash
./configure --enable-spi --enable-infineon
make
```

Provide a platform-specific IO callback by implementing `TPM2_IoCb` (see `hal/tpm_io.c` and the per-vendor files in `hal/`).

### Software TPM simulator

Run an external swtpm instance (e.g. `swtpm socket --tpmstate dir=/tmp/tpm --ctrl type=tcp,port=2322 --server type=tcp,port=2321 --flags not-need-init`) then:

```bash
./configure --enable-swtpm
make
make check
```

Or use the built-in fwTPM — no external process needed:

```bash
./configure --enable-fwtpm
make
make check
```

### Post-quantum build

```bash
# wolfSSL with ML-DSA + ML-KEM
cd wolfssl
./configure --enable-wolftpm --enable-mldsa --enable-mlkem --enable-experimental
make && sudo make install

# wolfTPM with PQC
cd wolfTPM
./configure --enable-fwtpm --enable-pqc
make
make check
```

## CMake (secondary)

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

Key CMake variables mirror the autotools flags:

| CMake variable | Purpose |
|----------------|---------|
| `WOLFTPM_FWTPM=yes` | Enable built-in firmware TPM server |
| `WOLFTPM_INTERFACE=SWTPM` | Software TPM socket transport |
| `WOLFTPM_INTERFACE=DEVTPM` | Linux kernel `/dev/tpmX` |
| `WOLFTPM_INTERFACE=WINAPI` | Windows TBS API (auto-selected on Windows) |
| `WOLFTPM_DEBUG=yes` | Debug logging |
| `CMAKE_BUILD_TYPE=Debug` | Debug symbols |

```bash
cmake .. -DWOLFTPM_FWTPM=yes -DCMAKE_BUILD_TYPE=Debug
cmake --build .
```

Primary development and CI use autotools. CMake is a supported secondary path.

## Running Tests

```bash
make check    # full test suite via autotools
```

For a quick crypto-layer check without hardware, run the fwTPM server in one terminal and the wrap test in another:

```bash
./fwtpm_server &
./examples/wrap/wrap_test
```

CI uses the built-in fwTPM so no external simulator is required.
