# ADC → FIR (CMSIS-DSP) → DAC — STM32F407VGT6

Real-time FIR low-pass filter on STM32F407 using CMSIS-DSP.

- **Input:** ADC1, channel 1 (PA1), triggered by TIM2 TRGO
- **Sampling:** Fs = 10 kHz
- **Filter:** FIR, 31 taps, fc = 1 kHz (`arm_fir_f32`)
- **Output:** DAC (PA4)

## Structure

```
ADC_DSP_DAC/
├── ADC_DSP_DAC.ioc      # STM32CubeMX configuration
├── Core/                # Application code (main.c, ...)
├── Drivers/             # HAL + CMSIS / CMSIS-DSP
├── Startup/             # Startup file
├── STM32F407VGTX_FLASH.ld
└── Makefile
```

## Build

```bash
cd ADC_DSP_DAC
make
```

Or open `ADC_DSP_DAC.ioc` in STM32CubeMX / STM32CubeIDE and regenerate the project.
