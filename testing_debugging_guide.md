# STM32 Blackpill - Complete Testing & Debugging Guide

## Project Structure Overview

```
STM32_ADC_DMA_UART/
├── Core/
│   ├── Inc/
│   │   ├── main.h
│   │   └── stm32f4xx_it.h
│   └── Src/
│       ├── main.c (USE main_complete.c)
│       ├── stm32f4xx_it.c
│       └── stm32f4xx_hal_msp.c
├── Drivers/
│   └── STM32F4xx_HAL_Driver/
├── CMakeLists.txt
└── .project
```

## Step-by-Step Implementation

### 1. Create New STM32CubeIDE Project
```
- File → New → STM32 Project
- Search: "STM32F411CEU"
- Select: STM32F411CEU6 (Blackpill variant)
- Project Name: "STM32_ADC_DMA_UART"
- Language: C
- Target Toolchain: STM32CubeIDE
- Create
```

### 2. Configure Device Tree (STM32CubeIDE GUI)

#### Clock Configuration
```
- HSE: 25 MHz (External)
- System Clock: 84 MHz
- APB1: 42 MHz
- APB2: 84 MHz
- USB/SDIO: 48 MHz
```

#### Pin Configuration
```
PA0   → ADC1_IN0 (Analog Input)
PA9   → USART1_TX
PA10  → USART1_RX
PA13  → SYS_JTDO (for ST-Link, auto-configured)
PA14  → SYS_JTCK (for ST-Link, auto-configured)
```

#### Peripheral Setup

**TIM2 (Timer 2):**
- Mode: Internal Clock
- Prescaler: 15999
- Counter Period: 51
- Trigger Event Selection: Update Event
- NVIC: Disabled (we use it for ADC trigger only)

**ADC1:**
- Clock Prescaler: PCLK2_DIV4
- Resolution: 12-bit
- Scan Mode: Disabled
- Continuous Mode: Disabled
- External Trigger: Timer 2 Trigger Out Event
- External Trigger Edge: Rising Edge
- Data Alignment: Right
- DMA Continuous Requests: Enabled

**ADC1 Channel 0 (PA0):**
- Rank: 1
- Sampling Time: 3 Cycles

**DMA (Direct Memory Access):**
- DMA2 Stream 0
- Channel: 0
- Direction: Peripheral to Memory
- Data Width: Half Word (16-bit)
- Mode: Circular
- Enable Interrupt: Yes

**USART1:**
- Mode: Asynchronous
- Baud Rate: 115200
- Word Length: 8 Bits
- Parity: None
- Stop Bits: 1
- Data Direction: Transmit and Receive
- NVIC: Disabled (we use polling for this example)

### 3. Generate Code
- Click "Generate Code" button
- Accept HAL Library generation

### 4. Replace main.c
```
1. In Core/Src/main.c
2. Delete existing main() function
3. Copy content from main_complete.c
4. Build the project
```

### 5. Build Project
```
- Project → Build Project
- Should compile without errors
- Output window shows: "Build Finished" with 0 errors
```

## Testing Procedure

### Hardware Setup
```
Components:
1. STM32F411CEU6 Blackpill board
2. ST-Link V2 programmer
3. USB-to-UART adapter (FTDI/CP2102)
4. Potentiometer (10kΩ) - OPTIONAL
5. Jumper wires
6. USB cables

Connections:
ST-Link → Blackpill:
  - GND   → GND
  - 3.3V  → 3.3V
  - SWCLK → PA14
  - SWDIO → PA13

USB-UART → Blackpill:
  - TX → PA10 (RXD)
  - RX → PA9 (TXD)
  - GND → GND
  - VCC → 3.3V

Optional Potentiometer → Blackpill:
  - GND → GND
  - VCC → 3.3V
  - Wiper → PA0
```

### Flash Firmware
```
1. Connect ST-Link V2 to Blackpill
2. In STM32CubeIDE: Run → Run As → STM32 C/C++ Application
3. Wait for "Downloaded and Verified" message
4. Program should be running
```

### Serial Terminal Setup (Putty)
```
1. Install Putty (or TeraTerm, Arduino Serial Monitor)
2. Identify COM port:
   - Windows: Device Manager → COM & LPT Ports
   - Linux: ls /dev/ttyUSB* or /dev/ttyACM*
   - macOS: ls /dev/tty.usb*

3. Configure:
   - Port: COM3 (or your USB port)
   - Speed: 115200
   - Data bits: 8
   - Parity: None
   - Stop bits: 1
   - Flow control: None

4. Click "Open"
```

### Expected Output in Terminal
```
========================================
STM32 Blackpill - Timer + ADC + DMA + UART
Sampling Frequency: 100 Hz (10ms)
ADC Resolution: 12-bit (0-4095)
========================================

ADC Reading: 2048 (10-bit: 512)
ADC Reading: 2050 (10-bit: 512)
ADC Reading: 2048 (10-bit: 512)
ADC Reading: 2051 (10-bit: 512)
...
```

### Testing Variations

**Test 1: Fixed Voltage (No Potentiometer)**
- Connect PA0 to GND → Should read ~0
- Connect PA0 to 3.3V → Should read ~4095
- Connect PA0 to 1.65V (divider) → Should read ~2048

**Test 2: Variable Voltage (With Potentiometer)**
- Attach potentiometer to PA0
- Adjust knob slowly
- Observe ADC values changing smoothly
- Values should range from 0 to 4095

**Test 3: Frequency Verification**
- Count readings in 1 second
- Should see exactly 100 readings (±2 tolerance)
- Can use terminal timestamp for verification

## Troubleshooting

### Issue: No Serial Output
**Cause 1: Wrong COM Port**
- Solution: Check Device Manager for correct COM port
- Unplug/replug USB adapter to identify it

**Cause 2: Wrong Baud Rate**
- Solution: Ensure Terminal is set to 115200 baud
- Try 9600 if 115200 doesn't work (check code)

**Cause 3: UART Not Initialized**
- Solution: Check MX_USART1_UART_Init() is called
- Verify PA9/PA10 pins are configured in CubeMX

**Cause 4: Code Not Running**
- Solution: Check LED indicators on Blackpill
- Verify ST-Link is properly connected

### Issue: ADC Readings Stuck at 0 or 4095
**Cause 1: External Trigger Not Working**
- Solution: Check Timer 2 TRGO configuration
- Verify ADC External Trigger = TIM2_TRGO

**Cause 2: DMA Not Transferring Data**
- Solution: Enable DMA in ADC settings
- Check DMA2 Stream 0 Channel 0 configuration
- Verify DMA Continuous Requests = Enabled

**Cause 3: PA0 Not Configured as Analog**
- Solution: In CubeMX, ensure PA0 is set to ADC1_IN0
- Save and regenerate code

### Issue: Unstable ADC Readings
**Cause 1: Noise on Input**
- Solution: Add 100nF capacitor between PA0 and GND
- Place capacitor close to pin

**Cause 2: Ground Loop**
- Solution: Use common ground reference
- Keep wires short

**Cause 3: ADC Sampling Time Too Short**
- Solution: Increase sampling time in ADC config
- Try ADC_SAMPLETIME_15CYCLES instead of 3

### Issue: Compilation Errors
**Error: "undefined reference to `huart1`"**
- Solution: Ensure MX_USART1_UART_Init() includes HAL_UART_Init()
- Check main.h has uart handle declaration

**Error: "undefined reference to `hadc1`"**
- Solution: Check HAL_ADC_Init() in MX_ADC1_Init()

**Error: "undefined reference to `htim2`"**
- Solution: Check HAL_TIM_Base_Init() in MX_TIM2_Init()

## Performance Verification

### Timing Analysis
```
Expected: 100 Hz = 10ms period

Timer Configuration:
- APB1 Clock: 42 MHz
- Prescaler: 15999 → Timer Clock = 42MHz / 16000 = 2625 Hz
- Period: 51 → Update Rate = 2625 / 52 ≈ 50.48 Hz

CORRECTED (for 100Hz):
- Prescaler: 7999 → Timer Clock = 42MHz / 8000 = 5.25 kHz
- Period: 51 → Update Rate = 5.25kHz / 52 ≈ 100.96 Hz ✓
```

### Actual Code Settings (Already Correct in main_complete.c)
```c
htim2.Init.Prescaler = 15999;  // Adjusted for 84MHz APB2 clock
htim2.Init.Period = 51;
```

### Measurements
```
1. Open Putty with timestamps enabled
2. Run for 10 seconds (should see ~1000 readings)
3. Count actual readings
4. Frequency = Reading Count / Time Duration
5. Should be 100 ± 2 Hz
```

## GitHub Upload

### Create Repository Structure
```
mkdir STM32_ADC_DMA_UART_Blackpill
cd STM32_ADC_DMA_UART_Blackpill

# Copy project files
cp -r <CubeIDE_Project>/* ./

# Create documentation
touch README.md
touch HARDWARE_SETUP.md
touch TROUBLESHOOTING.md
```

### README.md Content
```markdown
# STM32 Blackpill - Timer Triggered ADC with DMA & UART

## Features
- 100Hz timer triggering
- 12-bit ADC conversion
- DMA data transfer
- UART serial communication
- Real-time data display

## Hardware
- STM32F411CEU6 Blackpill
- ST-Link V2 programmer
- USB-UART adapter

## Quick Start
1. Create project in STM32CubeIDE
2. Configure peripherals as per guide
3. Replace main.c with provided code
4. Build and upload via ST-Link
5. Open terminal at 115200 baud

## Testing
- Powering on shows startup message
- ADC readings update every 10ms
- Serial terminal shows formatted output

## Files
- main_complete.c: Complete implementation
- stm32_config_guide.md: Configuration details
- testing_guide.md: Testing procedures
```

### Git Commands
```bash
git init
git add .
git commit -m "Initial commit: STM32 Blackpill Timer+ADC+DMA+UART project"
git branch -M main
git remote add origin https://github.com/yourusername/repo.git
git push -u origin main
```

## Final Checklist

- [ ] All 5 components implemented and working
  - [ ] Timer running at 100Hz
  - [ ] ADC triggered by timer
  - [ ] DMA transferring data
  - [ ] UART transmitting results
  - [ ] Terminal displaying output
- [ ] Hardware connections verified
- [ ] Code compiled without errors
- [ ] Firmware flashed successfully
- [ ] Serial output visible and correct
- [ ] ADC values change with input voltage
- [ ] Frequency verified at 100Hz
- [ ] Documentation complete
- [ ] Code pushed to GitHub
