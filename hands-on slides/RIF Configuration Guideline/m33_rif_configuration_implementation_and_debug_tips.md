# How to configure RIF for M33 firmware and RIF from STM32CubeMX project and STM32CubeMP2 package

*(stm32cubemp2-v1-3-1)*

Currently, some integration is needed on the customer side, depending on the customer configuration, to enable the peripheral kernel clock and peripheral bus clock.

Please find below some tips to implement and debug M33 firmware configuration.
ADC example is from the STM32MCubeFW_MP2 repository and is referred in the below slide set and below sections. 

Read carefully:

* [How to configure system resources on STM32MP2](https://wiki.st.com/stm32mpu/wiki/How_to_configure_system_resources_on_STM32MP2)
* [INTRODUCING_THE_RIF_ARCHITECTURE_V3.pdf — slide 47](https://github.com/stm32-hotspot/STM32MPUsGettingStarted/tree/main/hands-on%20slides/RIF%20Configuration%20Guideline/INTRODUCING_THE_RIF_ARCHITECTURE_V3.pdf)

## Step 1 — Enable the peripheral kernel clock

#### Example 1: ADC3  
### Kernel clock source is NOT using a FlexGen clock


Bus clock enabled directly via RIFSC inheritance.

*In the ADC3 example from STM32CubeMP2, the kernel source was modified to __`ck_icn_ls_mcu`__.*  
  
__HAL_RCC_ADC3KERCLK_SETSOURCE ( __RCC_ADC3KERCLKSOURCE_CK_ICN_LS_MCU__ );


Reference manual:

* Section `20.4.9 Peripheral clock distribution`
* Table 135. ADC kernel clock source selection

No need to call `scmi_enable`.

#### Example 2: I2C1  
### Kernel clock is using FlexGen Clock

*(Slide 43)*


FlexGen kernel clock via SCMI (A35-TD flavor) or PSA clock service (M33-TD flavor).

Need to integrate `scmi_enable` from the SCMI demo:

__STM32CubeMP2
stm32cubemp2-v1-3-1/STM32Cube_FW_MP2_V1.3.0/Projects/STM32MP215F-DK/Applications/SCMI/SCMI_Demo__


Add the `scmi_enable` implementation to the M33 firmware:
```c
scmi_enable
```
* Modify `.project` to add `scmi` and `scmi_clock.c`.
* Call `scmi_enable` to activate the kernel clock. Depending on FlexGen, this can only be done from OP-TEE.  
see __STM32CubeMP2: `Utilities/dt-stm32mp/stm32mp2/m33-td/tfm/stm32mp257f-ev1-cm33tdcid-ostl-scmi.dtsi`__  
and  debug tips below in this document to find the __FlexGen channel number__   
__Peripheral RIF RCC resource in the reference manual.__  
__Peripheral resource in the `rcc` node.__   
  
If the kernel clock is already started, this will increase a counter, which avoids the trusted domain stopping the clock if it is still needed on the M33 side.  
If the kernel clock is not started, this will ask the A35 to start the kernel clock and increase the counter.  
The clock may already be started from the RCC OP-TEE device tree:
__`stm32mp257f-ev1-ca35tdcid-ostl-rcc.dtsi` — see `FLEXGEN_CFG`__ in the DTSI file.

## Step 2 — Check permission access and request a semaphore for a shared resource

```c
ResMgr_Request
ResMgr_Release
```

These functions do not modify access permission, but check that access is non-secure.  
See debug tips: peripheral resource in the RIFSC node.
In RIF OP-TEE, the peripheral must have the parameters `RIF_NSEC`, `RIF_PRIV`, `RIF_CID2` *(slide 47)*.

These functions also take/release a semaphore if the resource is shared with A35.  
Thanks to the semaphore, SoC hardware does not disable the clock on M33 when A35 is in low power. *(Slide 44.)*  

If the peripheral is assigned only to CID2, the function returns OK and does nothing.  
If the peripheral is assigned to CID1 and CID2, and the semaphore is enabled, the function takes/releases the semaphore.  
If the peripheral is assigned only to CID1, it raises an error. This can help indicate that there is an issue.  


There are also some functions for GPIOs:

```c
ResMgr_GPIO_Request
ResMgr_GPIO_Release
```


## Step 3 — Enable the peripheral bus clock

Call:

```c
__HAL_RCC_xxx_CLK_DISABLE/ENABLE
```

The RCC register inherits the security domain from the security domain of the peripheral. *(Slide 46.)*  
If peripheral access is not allowed, an IAC error occurs.  

### One exception: GPIOs  
This is not needed for GPIOs. 
#### Example 3: GPIOF  
No action from M33; the clock is pre-enabled by the Secure world.  
GPIO clocks are pre-enabled during platform initialization.  

## Integration/testing on customer side

* Test that the bus clock is enabled with `devmem`and read RCC_xxx_CFGR register.
* Test that the peripheral is working from A35 and with low-power modes.

On the ST side, we will look if we can plan to deliver more code in code generated from STM32CubeMX in a next release,   
but it is still under discussion.

# Rif debug tips

### STM32MP257F reference manual useful  

#### RIF implementation and clock configuration

* Reference manual section 9.3, RIFSC implementation,
see table for RIF-aware peripherals to know the RCC RIF resource number of a given  peripheral 
* Section 20.4.7, Root clocks
* Section 20.4.9, Peripheral clock distribution
* Table 135. ADC kernel clock source selection
* Table 38. Indexes for non-RIF-aware peripherals (RISUP)

#### Peripheral RIF RCC resource (reference manual)

* Table 183. RCC register allocation to RIF resource and access conditions  
* Column: RCC RIF resource number  
* For FlexGen clocks:  
  * Table 133. Kernel clock distribution overview  
  * ===__Column 5: FlexClkGen channel number__===  

### Understanding IAC error

See [How to analyze IAC \& SERC errors](https://wiki.st.com/stm32mpu/wiki/How_to_analyze_IAC_&_SERC_errors)


### Device tree parameters

The RIF OP-TEE device tree file should be configured from STM32CubeMX, but to debug, you can do some checks in the file.

In the OP-TEE RIF device tree file, check the RIF parameters in the OP-TEE RIF device tree file generated from STM32CubeMX.

### `Peripheral assignment in rifsc node tips`

```dts
&rifsc {
    /* rifsc configuration - status: Checked and changed */
RIFPROT(STM32MP25_RIFSC_...., ....)
```

In RIF OP-TEE, the peripheral must have the parameters `RIF_NSEC`, `RIF_PRIV`, `RIF_CID2` *(slide 47)*.

### `RCC Rif resource of a peripheral in rcc node tips`

See also the debug tips for the peripheral RIF RCC resource in the reference manual.

```dts
&rcc {
    RIFPROT(RIF_RCC_RESOURCE ..../* Feature = ...*/
```

All clock control is done by OP-TEE in A35TDCID; all are CID1. **Do not change manually to CID2.** *(Slide 29.)*

### Clock configuration Debug

* [Clock overview](https://wiki.st.com/stm32mpu/wiki/Clock_overview)  

  cat /sys/kernel/debug/clk/clk_summary  
  cat /sys/kernel/debug/clk/stm32_clk_summary

* [Debugfs](https://wiki.st.com/stm32mpu/wiki/Debugfs)  
* [How to read or write peripheral registers](https://wiki.st.com/stm32mpu/wiki/How_to_read_or_write_peripheral_registers)  
You can check whether the clock is enabled with `devmem` by reading `RCC_xxx_CFGR`register  
* [STM32MP2 clock tree](https://wiki.st.com/stm32mpu/wiki/STM32MP2_clock_tree)  
* [Clock device tree configuration](https://wiki.st.com/stm32mpu/wiki/Clock_device_tree_configuration)  

