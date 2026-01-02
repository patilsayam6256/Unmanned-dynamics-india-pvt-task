# STM32 Blackpill Project - Pre-Deployment Checklist

## Pre-Build Checklist

- [ ] **Code Setup**
  - [ ] main.c properly includes main.h
  - [ ] All includes are correctly formatted
  - [ ] No syntax errors visible in editor
  - [ ] Function signatures match declarations

- [ ] **CubeMX Configuration**
  - [ ] Project created for STM32F411CEU6
  - [ ] System clock set to 84 MHz
  - [ ] HSE (25 MHz crystal) enabled
  - [ ] All peripherals added to device tree
  - [ ] Pin assignments are correct
  - [ ] No pin conflicts reported

- [ ] **Timer Configuration**
  - [ ] TIM2 selected as timer instance
  - [ ] Internal clock source selected
  - [ ] Prescaler set to 15999
  - [ ] Counter period set to 51
  - [ ] Trigger event = Update Event
  - [ ] Master output trigger = TRGO

- [ ] **ADC Configuration**
  - [ ] ADC1 selected
  - [ ] Clock prescaler = PCLK2/DIV4
  - [ ] Resolution = 12-bit
  - [ ] Scan mode disabled
  - [ ] Continuous mode disabled
  - [ ] External trigger = TIM2_TRGO
  - [ ] Trigger edge = Rising edge
  - [ ] Data alignment = Right
  - [ ] DMA continuous requests = ENABLED
  - [ ] PA0 configured as ADC1_IN0
  - [ ] Sampling time = 3 cycles

- [ ] **DMA Configuration**
  - [ ] DMA2 selected
  - [ ] Stream 0 selected
  - [ ] Channel 0 selected
  - [ ] Direction = Peripheral to Memory
  - [ ] Mode = Circular
  - [ ] Data width = Half Word (16-bit)
  - [ ] Interrupt enabled
  - [ ] Priority = High

- [ ] **UART Configuration**
  - [ ] USART1 selected
  - [ ] Mode = Asynchronous
  - [ ] Baud rate = 115200
  - [ ] Word length = 8 bits
  - [ ] Parity = None
  - [ ] Stop bits = 1
  - [ ] Flow control = None
  - [ ] PA9 configured as TX
  - [ ] PA10 configured as RX

## Build Checklist

- [ ] **Compilation**
  - [ ] Click "Generate Code" in CubeMX
  - [ ] No errors during generation
  - [ ] Project → Build Project
  - [ ] Build Finished: 0 errors
  - [ ] 0 warnings (or acceptable warnings)
  - [ ] Binary file created in Debug folder

- [ ] **Code Validation**
  - [ ] All HAL function calls present
  - [ ] SystemClock_Config() called
  - [ ] All MX_*_Init() functions called
  - [ ] adc_timer_dma_init() called
  - [ ] uart_send_string() function defined
  - [ ] Callback functions implemented
  - [ ] Error_Handler() defined

## Hardware Setup Checklist

- [ ] **ST-Link V2 Connection**
  - [ ] ST-Link powered (LED on)
  - [ ] SWDIO connected to PA13
  - [ ] SWCLK connected to PA14
  - [ ] GND connected to GND
  - [ ] 3.3V connected to 3.3V
  - [ ] No bent pins
  - [ ] Connections are firm and secure

- [ ] **USB-UART Adapter Connection**
  - [ ] Adapter identified in Device Manager
  - [ ] COM port number noted (e.g., COM3)
  - [ ] TX connected to PA10 (RXD)
  - [ ] RX connected to PA9 (TXD)
  - [ ] GND connected to GND
  - [ ] VCC connected to 3.3V
  - [ ] Adapter powered

- [ ] **Blackpill Board**
  - [ ] Board powered (LED lit if present)
  - [ ] No visible damage
  - [ ] No cold solder joints
  - [ ] All headers seated properly
  - [ ] Jumpers set to correct positions

- [ ] **Optional: Potentiometer**
  - [ ] Potentiometer resistance ~10kΩ
  - [ ] One end to 3.3V
  - [ ] Other end to GND
  - [ ] Wiper to PA0
  - [ ] No shorts detected with multimeter

## Upload & Flash Checklist

- [ ] **Device Recognition**
  - [ ] ST-Link detected by IDE
  - [ ] Device appears in Debug configuration
  - [ ] ST-Link driver installed
  - [ ] No "unknown device" in Device Manager

- [ ] **Project Configuration**
  - [ ] Target board selected correctly
  - [ ] Debug configuration set to ST-Link
  - [ ] Binary file located at correct path
  - [ ] Memory layout correct (256KB Flash, 64KB RAM)

- [ ] **Upload Process**
  - [ ] Click Run → Run As → STM32 C/C++ Application
  - [ ] Progress window shows download
  - [ ] Message: "Downloaded and Verified" appears
  - [ ] Blackpill LED status (if present)
  - [ ] No timeout errors

## Testing Checklist

- [ ] **Serial Terminal Setup**
  - [ ] Putty installed
  - [ ] COM port correct in Device Manager
  - [ ] Speed set to 115200 baud
  - [ ] Data bits: 8
  - [ ] Stop bits: 1
  - [ ] Parity: None
  - [ ] Flow control: None
  - [ ] Session opened successfully

- [ ] **Terminal Output**
  - [ ] Startup message appears within 5 seconds:
    ```
    ========================================
    STM32 Blackpill - Timer + ADC + DMA + UART
    Sampling Frequency: 100 Hz (10ms)
    ADC Resolution: 12-bit (0-4095)
    ========================================
    ```
  - [ ] ADC readings appear every ~10ms
  - [ ] Readings are formatted correctly
  - [ ] No garbage characters
  - [ ] No missing lines

- [ ] **ADC Value Testing**
  - [ ] Connect PA0 to GND: reads ~0
  - [ ] Connect PA0 to 3.3V: reads ~4095
  - [ ] Connect PA0 to 1.65V divider: reads ~2048
  - [ ] Values update in real-time

- [ ] **Frequency Verification**
  - [ ] Count readings in 1 second
  - [ ] Should have exactly 100 readings (±2)
  - [ ] Use timestamp in terminal if available
  - [ ] Check for consistent spacing

- [ ] **Potentiometer Test (if applicable)**
  - [ ] Connect potentiometer to PA0
  - [ ] Turn knob slowly clockwise
  - [ ] ADC value increases smoothly
  - [ ] No sudden jumps
  - [ ] Full range 0-4095 accessible
  - [ ] Turn knob counterclockwise
  - [ ] Values decrease smoothly
  - [ ] No stuck values

## Data Quality Checklist

- [ ] **Signal Quality**
  - [ ] No bit errors in transmission
  - [ ] All decimal points correct
  - [ ] No missing digits
  - [ ] Consistent digit count
  - [ ] Line endings correct (\r\n)

- [ ] **Timing**
  - [ ] First reading within 100ms startup
  - [ ] Subsequent readings every 10ms
  - [ ] No missed readings
  - [ ] No duplicate readings
  - [ ] Consistent timing maintained

- [ ] **Value Range**
  - [ ] Minimum value: 0
  - [ ] Maximum value: 4095
  - [ ] No overflow values
  - [ ] No negative values
  - [ ] Smooth transitions between values

## Performance Checklist

- [ ] **CPU & Memory**
  - [ ] MCU doesn't overheat (check board temperature)
  - [ ] No system resets observed
  - [ ] Program runs continuously for >1 minute
  - [ ] No watchdog timeout

- [ ] **Power Consumption**
  - [ ] Current draw reasonable (~50-100mA)
  - [ ] No brownout resets
  - [ ] USB adapter not overheating
  - [ ] ST-Link not overheating

- [ ] **Reliability**
  - [ ] Run for 1 minute: count total readings
  - [ ] Should have 6000 ± 20 readings
  - [ ] No skipped readings
  - [ ] No duplicate readings
  - [ ] No communication errors

## Error Recovery Checklist

If issues occur:

- [ ] **No Output Test**
  - [ ] Check USB cable connection
  - [ ] Try different USB port
  - [ ] Verify COM port in Device Manager
  - [ ] Try different terminal software
  - [ ] Press Blackpill RST button
  - [ ] Check ST-Link connection
  - [ ] Reconnect all power supplies

- [ ] **Garbled Output Test**
  - [ ] Change baud rate to 9600 temporarily
  - [ ] Check for loose connections
  - [ ] Verify USB-UART adapter is genuine
  - [ ] Change terminal software
  - [ ] Try shorter USB cable
  - [ ] Check for EMI (move away from other devices)

- [ ] **Incorrect ADC Values Test**
  - [ ] Verify PA0 is not shorted
  - [ ] Check voltage at PA0 with multimeter
  - [ ] Regenerate code from CubeMX
  - [ ] Verify external trigger configuration
  - [ ] Check DMA settings in CubeMX
  - [ ] Rebuild and re-upload

## Documentation Checklist

- [ ] **Code Documentation**
  - [ ] Function comments present
  - [ ] Parameter descriptions included
  - [ ] Configuration values documented
  - [ ] Callback functions commented
  - [ ] Version number in code

- [ ] **Project Documentation**
  - [ ] README.md complete
  - [ ] Configuration guide present
  - [ ] Testing guide complete
  - [ ] Quick reference available
  - [ ] Troubleshooting guide written

- [ ] **GitHub Upload**
  - [ ] .gitignore file present
  - [ ] Unnecessary files excluded
  - [ ] README.md visible
  - [ ] Documentation folder included
  - [ ] Source code properly organized
  - [ ] Commit message descriptive

## Final Verification Checklist

- [ ] **Functional Test**
  - [ ] Timer working (100Hz confirmed)
  - [ ] ADC reading values (0-4095 range)
  - [ ] DMA transferring data (callback firing)
  - [ ] UART transmitting (output visible)
  - [ ] Complete system integration verified

- [ ] **Stability Test**
  - [ ] Run for 5 minutes continuously
  - [ ] Monitor for any errors
  - [ ] Check memory usage stays stable
  - [ ] No unexpected resets
  - [ ] Consistent output format

- [ ] **Code Quality**
  - [ ] No compilation warnings
  - [ ] All variables initialized
  - [ ] Buffer overflows prevented
  - [ ] Error handling present
  - [ ] Code follows best practices

## Deployment Readiness

- [ ] All checklist items completed
- [ ] No critical issues remaining
- [ ] Documentation complete
- [ ] Code tested and working
- [ ] Ready for production use or sharing

---

## Sign-Off

- **Project Name**: STM32 Blackpill - Timer + ADC + DMA + UART
- **Date**: _____________
- **Tested By**: _____________
- **Status**: ☐ Ready for Deployment ☐ Needs Fixes

**Issues Found** (if any):
1. ________________________________
2. ________________________________
3. ________________________________

**Notes**:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

---

**Checklist Completion**: ___% (Count completed items / total items × 100)

**Recommendation**: ☐ APPROVE ☐ APPROVE WITH CONDITIONS ☐ REJECT
