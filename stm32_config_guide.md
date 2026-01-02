# STM32 Blackpill Timer + ADC + DMA + UART Project

## Hardware Setup

### Components Needed
- STM32F411CEU6 Blackpill board
- ST-Link V2 programmer
- USB-to-UART adapter (for serial terminal)
- Potentiometer (10kΩ) - optional for variable input
- Capacitors and resistors for stable operation

### Pin Connections
```
UART Configuration:
- PA9  → TX (transmit)
- PA10 → RX (receive)
- Baud Rate: 115200, 8N1

ADC Configuration:
- PA0  → ADC_IN0 (analog input channel)
- Or PA1/PA2/PA3/PA4 as needed

Programmer (ST-Link V2):
- PA13 (SWDIO)
- PA14 (SWCLK)
- GND
- 3.3V
```

## STM32CubeIDE Configuration

### Timer Configuration
1. **Timer Instance**: TIM2
2. **Prescaler**: 15999 (for 100Hz from 16MHz APB1)
3. **Counter Period (ARR)**: 99
4. **Frequency**: 100Hz (10ms interval)
5. **Master Output Trigger (TRGO)**: Update Event

### ADC Configuration
1. **ADC Instance**: ADC1
2. **Clock Prescaler**: DIV4
3. **Resolution**: 12-bit
4. **Scan Mode**: Enabled (if using multiple channels)
5. **Continuous Mode**: Disabled (triggered by timer)
6. **External Trigger**: Timer 2 Trigger Out Event (TIM2_TRGO)
7. **DMA Continuous Requests**: Enabled
8. **Channel**: PA0 (Channel 0)
9. **Sampling Time**: 3 cycles

### DMA Configuration
1. **DMA Instance**: DMA2
2. **Stream**: Stream 0
3. **Channel**: Channel 0
4. **Direction**: Peripheral to Memory
5. **Mode**: Circular
6. **Data Width**: Half Word (16-bit)
7. **Enable Interrupt**: Yes

### UART Configuration
1. **Instance**: USART1
2. **Mode**: Asynchronous
3. **Baud Rate**: 115200
4. **Word Length**: 8 bits
5. **Parity**: None
6. **Stop Bits**: 1
7. **Pins**: PA9 (TX), PA10 (RX)

## Expected Output Format

```
ADC Reading: 2048 (10-bit: 512)
ADC Reading: 2050 (10-bit: 512)
ADC Reading: 2048 (10-bit: 512)
```

Each line represents one ADC conversion triggered every 10ms (100Hz).

## Testing Steps

1. Create project in STM32CubeIDE
2. Configure all peripherals as above
3. Generate code
4. Add user code (provided in main.c)
5. Build project
6. Upload to Blackpill via ST-Link
7. Open serial terminal (Putty/TeraTerm) at 115200 baud
8. Connect potentiometer to PA0 and adjust voltage
9. Observe ADC readings changing in terminal
