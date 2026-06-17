# Building wolfTPM for Embedded / RTOS

wolfTPM runs on bare-metal and RTOS targets. Embedded builds bypass autotools and use a `user_settings.h` file (via `WOLFSSL_USER_SETTINGS`) to configure wolfSSL/wolfCrypt features at compile time. wolfTPM itself has no separate user_settings mechanism — configure it through your build system's preprocessor defines.

## General Embedded Build Steps

1. Add wolfSSL sources (`wolfcrypt/src/`) to your project with `WOLFSSL_USER_SETTINGS` defined and a suitable `user_settings.h`.
2. Add wolfTPM sources from `src/` to your project.
3. Add your platform HAL file from `hal/` (see table below) or implement `TPM2_IoCb` yourself.
4. Define the transport interface macro: one of `WOLFTPM_SWTPM`, `WOLFTPM_DEVTPM`, or a vendor macro such as `WOLFTPM_SPI_INFINEON`.
5. Build and run `tests/wrap/wrap_test.c` to verify.

## HAL Drivers

The `hal/` directory provides IO callback implementations for each platform. Pick the one that matches your hardware:

| File | Platform / Chip |
|------|----------------|
| `hal/tpm_io.c` | Top-level dispatcher; calls the active platform file |
| `hal/tpm_io_linux.c` | Linux (SPI via spidev or `/dev/tpmX`) |
| `hal/tpm_io_infineon.c` | Infineon SLB9670 / SLB9672 (SPI) |
| `hal/tpm_io_st.c` | STMicroelectronics ST33KTPMx / ST33TPHFx |
| `hal/tpm_io_microchip.c` | Microchip ATTPM20 (Atmel ASF SPI) |
| `hal/tpm_io_espressif.c` | Espressif ESP32 (ESP-IDF SPI) |
| `hal/tpm_io_atmel.c` | Atmel ASF (generic) |
| `hal/tpm_io_qnx.c` | QNX SPI resource manager |
| `hal/tpm_io_xilinx.c` | Xilinx Zynq / MicroBlaze (SPI) |
| `hal/tpm_io_barebox.c` | Barebox bootloader |
| `hal/tpm_io_uboot.c` | U-Boot |
| `hal/tpm_io_zephyr.c` | Zephyr RTOS SPI |
| `hal/tpm_io_mmio.c` | Memory-mapped I/O |
| `hal/tpm_io_fwtpm.c` | Built-in firmware TPM (fwTPM) |

Implement `TPM2_IoCb` with your platform's SPI/I2C transfer primitives if no existing HAL file matches. The callback signature is in `wolftpm/tpm2_types.h`.

## Espressif ESP32 (ESP-IDF)

A complete ESP-IDF component project is in `IDE/Espressif/`. It includes:

- `CMakeLists.txt` and `main/` with a sample application
- `components/` with wolfSSL and wolfTPM component definitions
- `sdkconfig.defaults` for a working default configuration
- `partitions_singleapp_large.csv` for flash layout

Build with ESP-IDF v5.x:

```bash
cd IDE/Espressif
idf.py set-target esp32
idf.py build
idf.py flash monitor
```

The HAL file `hal/tpm_io_espressif.c` implements the SPI callback for the ESP32 SPI master driver. Configure the SPI pins in your `sdkconfig` or by editing the HAL directly.

## IAR Embedded Workbench (IAR-EWARM)

Project files are in `IDE/IAR-EWARM/`:

- `ewarm-tpm2.ewp` — IAR project file
- `ewarm-tpm2.eww` — IAR workspace
- `header/` — IAR-specific configuration headers
- `source/` — supplemental source files

Open `ewarm-tpm2.eww` in IAR Embedded Workbench for ARM. Set preprocessor defines for the target chip and transport (e.g., `WOLFTPM_SPI_INFINEON` for Infineon over SPI). The wolfSSL library must be built separately and linked in — follow IAR's documentation for including a prebuilt library.

## QNX

`IDE/QNX/` contains build files for QNX SDP (Software Development Platform). The HAL file `hal/tpm_io_qnx.c` uses the QNX SPI resource manager (`/dev/spi*`).

```bash
cd IDE/QNX
make
```

Set `QNX_TARGET` and `QNX_HOST` as required by your QNX SDP installation. The QNX build links against the QNX system libraries; wolfSSL must be built for the same QNX target.

## STM32Cube

`IDE/STM32CUBE/` contains an STM32CubeIDE project using STM32 HAL SPI:

- `README.md` — step-by-step setup instructions
- `wolftpm_test.c` / `wolftpm_test.h` — entry points for the test application
- `default_conf.ftl` — FreeMarker template for STM32CubeMX configuration

In STM32CubeIDE:

1. Import the project from `IDE/STM32CUBE/`.
2. Configure SPI (Mode: Full-Duplex Master, Prescaler to match your TPM's clock requirement — typically 10–33 MHz).
3. Set preprocessor defines: `WOLFSSL_USER_SETTINGS`, and one of the chip defines (e.g., `WOLFTPM_SPI_INFINEON` for Infineon).
4. Add wolfSSL and wolfTPM sources to the project include and source paths.
5. Build and flash.

The HAL callback `hal/tpm_io_st.c` is provided for STMicro TPM chips; for Infineon chips on STM32, use `hal/tpm_io_infineon.c` adapted to the STM32 HAL SPI API.

## Zephyr RTOS

wolfTPM ships a Zephyr module in the `zephyr/` directory:

- `module.yml` — Zephyr module manifest
- `Kconfig` — Kconfig options for wolfTPM
- `CMakeLists.txt` — CMake integration
- `user_settings.h` — Zephyr-specific wolfSSL configuration
- `samples/` — sample applications

To use wolfTPM as a Zephyr module, add it to your `west.yml` manifest:

```yaml
projects:
  - name: wolftpm
    url: https://github.com/wolfSSL/wolfTPM
    revision: master
    path: modules/crypto/wolftpm
```

Then enable it in your application `CMakeLists.txt` and set the Kconfig options via `prj.conf`:

```
CONFIG_WOLFTPM=y
CONFIG_WOLFTPM_SPI=y
```

The HAL file `hal/tpm_io_zephyr.c` uses Zephyr's SPI driver API (`spi_transceive`).

## Minimizing Footprint

wolfTPM is already compact but can be trimmed further:

- Use `WOLFTPM_SMALL_STACK` for reduced stack usage on constrained targets.
- Disable unused examples: pass only the source files you need to your build system.
- In `user_settings.h`, enable only the wolfCrypt algorithms the TPM will actually use (SHA-256, AES, RSA or ECC for key operations).
- Use `WOLFTPM_NO_LOCK` / `WOLFTPM_SINGLE_THREADED` for single-threaded bare-metal targets to remove mutex overhead.
