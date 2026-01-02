# STM32 Blackpill - Quick Reference & Cheat Sheet

## Pin Connections - Quick Reference

```
╔═══════════════════════════════════════════════════════════════╗
║           STM32F411CEU6 BLACKPILL PIN CONFIGURATION          ║
╠═══════════════════════════════════════════════════════════════╣
║ Functional Group    │ Pin    │ Configuration                 ║
╠════════════════════════════════════════════════════════════════╣
║ ADC Input           │ PA0    │ ADC1_IN0 (Analog)             ║
║ UART TX             │ PA9    │ USART1_TX (Output)            ║
║ UART RX             │ PA10   │ USART1_RX (Input)             ║
║ ST-Link Debug (CLK) │ PA14   │ JTCK (Auto-configured)        ║
║ ST-Link Debug (DIO) │ PA13   │ JTDO (Auto-configured)        ║
║ Power               │ GND    │ Ground Reference              ║
║ Power               │ 3.3V   │ Supply Voltage                ║
╚════════════════════════════════════════════════════════════════╝
```

## Timer Calculation

```
TIM2 Configuration for 100Hz:

System Clock:  84 MHz
APB1 Clock:    42 MHz (APB1 prescaler = 2)

Formula:
f = (APB1_Clock) / ((Prescaler + 1) × (Period + 1))

For 100Hz:
100 = 42,000,000 / ((Prescaler + 1) × (Period + 1))
100 = 84,000,000 / (2 × (Prescaler + 1) × (Period + 1))

Settings:
- Prescaler: 15999 (or 7999 depending on clock)
- Period: 51

Actual Frequency: ~100.96 Hz ✓
Period: 10.09 ms
```

## ADC Configuration Summary

```
┌─────────────────────────────────────────────┐
│        ADC1 CONFIGURATION                   │
├─────────────────────────────────────────────┤
│ Resolution          │ 12-bit (0-4095)       │
│ Clock Prescaler     │ PCLK2 / 4             │
│ Scan Mode           │ Disabled              │
│ Continuous Mode     │ Disabled (Timer-trig) │
│ External Trigger    │ TIM2_TRGO             │
│ Channel 0 (PA0)     │ Rank 1, 3 cycles     │
│ DMA Continuous      │ Enabled               │
│ Data Alignment      │ Right                 │
└─────────────────────────────────────────────┘
```

## DMA Configuration Summary

```
┌─────────────────────────────────────────────┐
│        DMA2 CONFIGURATION                   │
├─────────────────────────────────────────────┤
│ Stream              │ Stream 0              │
│ Channel             │ Channel 0             │
│ Direction           │ Peripheral → Memory   │
│ Data Width          │ Half Word (16-bit)    │
│ Mode                │ Circular              │
│ Increment           │ Mem: Enable, Per: Dis│
│ Interrupt           │ Transfer Complete    │
│ Buffer Size         │ 1 element             │
└─────────────────────────────────────────────┘
```

## UART Configuration Summary

```
┌─────────────────────────────────────────────┐
│        USART1 CONFIGURATION                 │
├─────────────────────────────────────────────┤
│ Baud Rate           │ 115200 bps            │
│ Word Length         │ 8 bits                │
│ Parity              │ None                  │
│ Stop Bits           │ 1                     │
│ Flow Control        │ None                  │
│ Mode                │ TX + RX               │
│ Data Direction      │ Transmit & Receive   │
└─────────────────────────────────────────────┘
```

## Code Flow Diagram

```
START
  │
  ├─→ HAL_Init()
  │
  ├─→ SystemClock_Config() [84 MHz]
  │
  ├─→ Initialize Peripherals:
  │   ├─ MX_GPIO_Init()
  │   ├─ MX_DMA_Init()
  │   ├─ MX_ADC1_Init()
  │   ├─ MX_USART1_UART_Init()
  │   └─ MX_TIM2_Init()
  │
  ├─→ adc_timer_dma_init():
  │   ├─ HAL_ADC_Start_DMA()
  │   └─ HAL_TIM_Base_Start()
  │
  ├─→ Send Startup Message via UART
  │
  └─→ MAIN LOOP:
      ├─ Wait for DMA_complete_flag
      │
      ├─ If flag set:
      │   ├─ Read adc_buffer[0]
      │   ├─ Format as string
      │   └─ Send via UART
      │
      └─ Repeat every 10ms
```

## Interrupt Handling Flow

```
TIM2 Update Event (every 10ms)
          │
          ↓
    ADC Conversion Starts
          │
          ↓
    ADC Conversion Complete
          │
          ├─→ DMA Transfer to adc_buffer[0]
          │
          ↓
    DMA Transfer Complete (Interrupt)
          │
          ├─→ HAL_ADC_ConvCpltCallback()
          │
          ├─→ Sets dma_complete_flag = 1
          │
          ↓
    Main Loop Detects Flag
          │
          ├─→ Reads adc_buffer[0]
          │
          ├─→ Formats & Sends via UART
          │
          └─→ Clears flag for next cycle
```

## Key Handles Used

```c
// Handle for ADC1 peripheral
ADC_HandleTypeDef hadc1;

// Handle for Timer 2
TIM_HandleTypeDef htim2;

// Handle for UART1
UART_HandleTypeDef huart1;

// Global ADC result buffer
volatile uint16_t adc_buffer[1];

// Flag for DMA completion
volatile uint8_t dma_complete_flag;
```

## Common Commands

### Build Project
```
Project → Build Project
Shortcut: Ctrl+B
```

### Run/Debug
```
Run → Run As → STM32 C/C++ Application
Shortcut: Ctrl+F11
```

### Download to Device
```
Run → Run
Automatic with above command
```

### Open Debugger
```
Run → Debug As → STM32 C/C++ Application
Shortcut: F11
```

## Serial Terminal Commands

### Putty
```
Settings:
- Serial line: COM3 (or your port)
- Speed: 115200
- Data bits: 8
- Stop bits: 1
- Parity: None
- Flow control: None

Shortcuts:
- Alt+P: Print screen
- Alt+L: Save log
- Ctrl+A: Clear screen
```

### Linux (minicom)
```bash
minicom -D /dev/ttyUSB0 -b 115200
# Exit: Ctrl+A, then X
```

### Linux (screen)
```bash
screen /dev/ttyUSB0 115200
# Exit: Ctrl+A, then Ctrl+D
```

### Windows (Arduino IDE)
```
Tools → Board → Generic STM32F4 series
Tools → Port → COM3 (your port)
Tools → Serial Monitor (115200 baud)
```

## Debugging Macros

### Enable Debugging Output
Add to main.c:
```c
// For printf debugging
#define DEBUG 1

#if DEBUG
  #define DEBUG_PRINT(fmt, ...) \
    sprintf(debug_buf, fmt, ##__VA_ARGS__); \
    uart_send_string(debug_buf)
#else
  #define DEBUG_PRINT(fmt, ...)
#endif
```

### Check Timer Frequency
```c
// In main loop:
volatile static uint32_t count = 0;
static uint32_t last_count = 0;

if (dma_complete_flag) {
    dma_complete_flag = 0;
    count++;
    
    // Every 1000 conversions (should be ~10 seconds)
    if (count % 100 == 0) {
        sprintf(uart_tx_buffer, "Count: %u\r\n", count);
        uart_send_string(uart_tx_buffer);
    }
}
```

### ADC Voltage Calculation
```c
// Convert 12-bit reading to voltage (0-3.3V)
float voltage = (adc_value / 4095.0) * 3.3;

// Format and send
snprintf(uart_tx_buffer, UART_TX_BUFFER_SIZE,
    "ADC: %u, Voltage: %.2f V\r\n",
    adc_value, voltage);
uart_send_string(uart_tx_buffer);
```

## Performance Specifications

```
┌────────────────────────────────────────────┐
│       ACHIEVED PERFORMANCE                 │
├────────────────────────────────────────────┤
│ Sampling Rate           │ 100 Hz           │
│ Period                  │ 10 ms            │
│ ADC Resolution          │ 12-bit           │
│ Max ADC Value           │ 4095             │
│ Voltage Range           │ 0 - 3.3V         │
│ UART Baud Rate          │ 115200           │
│ CPU Usage               │ Minimal (<5%)    │
│ Power Consumption       │ ~50-100 mA       │
└────────────────────────────────────────────┘
```

## Troubleshooting Quick Fixes

| Issue | Quick Fix |
|-------|-----------|
| No serial output | Check COM port in Device Manager |
| Garbled characters | Change baud rate to 9600 |
| ADC stuck at 0 | Verify PA0 is ADC1_IN0 in CubeMX |
| ADC stuck at 4095 | Check if PA0 is shorted to 3.3V |
| Timer not triggering ADC | Enable TIM2_TRGO as External Trigger |
| DMA not working | Enable DMA Continuous Requests |
| Compilation error | Regenerate code from CubeMX |
| ST-Link not detected | Check SWDIO/SWCLK connections |
| Program won't upload | Try RUN instead of DEBUG mode |

## Important Notes

1. **Prescaler Calculation:**
   - Prescaler divides the peripheral clock
   - If using APB1 (42MHz), prescaler settings differ from APB2 (84MHz)

2. **DMA Circular Mode:**
   - Automatically restarts after transfer complete
   - Don't set flag; it's automatic

3. **ADC Sampling Time:**
   - 3 cycles = 71.4 ns (fast but may be noisy)
   - 15 cycles = 357 ns (more stable)
   - 56 cycles = 1.34 µs (very stable, slower)

4. **UART Transmit:**
   - HAL_UART_Transmit() is blocking
   - Safe for low-speed serial (100Hz)
   - Use DMA for high-speed serial

5. **Power Supply:**
   - Blackpill needs 3.3V reference
   - USB adapter provides 5V (use regulator)
   - ST-Link can provide 3.3V
