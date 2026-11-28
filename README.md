# NIOS II 

<img width="816" height="585" alt="NiosTOP" src="https://github.com/user-attachments/assets/ba7b2117-5f99-4a92-8527-9bb2696a8aab" />

## FLOW STATUS
### EP4CE10E22C8  
```
Quartus Prime Version	18.1.0 Build 625 09/12/2018 SJ Lite Edition
Revision Name	NiosTOP
Top-level Entity Name	NiosTOP
Family	Cyclone IV E
Device	EP4CE10E22C8
Timing Models	Final
Total logic elements	1,991 / 10,320 ( 19 % )
Total registers	1128
Total pins	10 / 92 ( 11 % )
Total virtual pins	0
Total memory bits	207,872 / 423,936 ( 49 % )
Embedded Multiplier 9-bit elements	0 / 46 ( 0 % )
Total PLLs	1 / 2 ( 50 % )
```
### EP4CE6E22C8  
```
Quartus Prime Version	18.1.0 Build 625 09/12/2018 SJ Lite Edition
Revision Name	NiosTOP
Top-level Entity Name	NiosTOP
Family	Cyclone IV E
Device	EP4CE6E22C8
Timing Models	Final
Total logic elements	2,141 / 6,272 ( 34 % )
Total registers	1131
Total pins	10 / 92 ( 11 % )
Total virtual pins	0
Total memory bits	207,872 / 276,480 ( 75 % )
Embedded Multiplier 9-bit elements	0 / 30 ( 0 % )
Total PLLs	1 / 2 ( 50 % )
```
EP4CE10E22C8 output file works fine on EP4CE6E22C8. The resource within limits.

## PLATFORM DESIGNER

```
CLK_50
altpll_0
sysid
nios2
onchip_RAM
jtag_uart
pio_LEDs
```

onchip_RAM = **24576**  

Restore the Quartus II project "**LED8**  

Create a project using Nios II software tool for Eclipse project  

Nios II application and BSP from template  

create dummy hello world project  

Copy and paste "hello_led.c"  

Change LED_PIO_BASE to **PIO_LEDS_BASE**  

The LEDs changes the pattern depends on connected to VCC or GND  

ADD **~** if necessary. 

```
    IOWR_ALTERA_AVALON_PIO_DATA(LED_PIO_BASE, led);
```
```
    IOWR_ALTERA_AVALON_PIO_DATA(PIO_LEDS_BASE, ~led);
```

PIN 1 onboard RED LED lit indicates PLL LOCKED condition  
### PIN ASSIGNMENT

```
set_location_assignment PIN_24 -to clk_50
set_location_assignment PIN_34 -to pio_LEDs[0]
set_location_assignment PIN_32 -to pio_LEDs[1]
set_location_assignment PIN_30 -to pio_LEDs[2]
set_location_assignment PIN_76 -to pio_LEDs[3]
set_location_assignment PIN_77 -to pio_LEDs[4]
set_location_assignment PIN_85 -to pio_LEDs[5]
set_location_assignment PIN_98 -to pio_LEDs[6]
set_location_assignment PIN_100 -to pio_LEDs[7]
set_location_assignment PIN_1 -to Locked
```

After the application works properly, the Nios II Quartus file output **NiosTOP.SOF** can be converted into JIC file for writing it on **EPCS4** flash.
After writing the JIC file into EPCS4, the system configures the NIOS II system along with the application running while we apply the power every time.
