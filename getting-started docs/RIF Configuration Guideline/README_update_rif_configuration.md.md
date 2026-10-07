OP-TEE RIF configuration


By default, the OP-TEE RIF ...-rif.dtsi file should be configured from STM32CubeMx



###### Draft example to modify RIF configuration for test purpose of the TIM7.



Modification is done by a scripts  the ...-rif.dtsi file
that use LinuxMachine-SDK-Setup install script [Update\_rif\_configuration](https://github.com/stm32-hotspot/STM32MPUs-LinuxMachine-SDK-Setup/tree/main/update_rif_configuration)

But notice, this can be done manually without the script.


Update :

\-configure device tree name and path in script

\-configure\_custom\_device\_tree\_param\_for\_RIF\_configuration.sh



\-and RIF cid configuration (set one configuration)



RIF\_OPEN\_CONFIGURATION (no cid filtering) (parameters to be confirmed)

RIF\_CID1\_ONLY

RIF\_CID2\_ONLY

RIF\_CID1\_AND\_CID2 (with semaphore)



Here draft example of RIF modification for TIM7 ID

can be modified in update\_device\_tree\_RIF\_configuration.sh



Modified RIF parameters in OP-TEE...rif.dtsi



\-the peripheral assignemnt in RIFsc node

\&RIFsc {	/\* RIFsc configuration - status: Checked and changed \*/

RIFPROT(STM32MP25\_RIFSC\_...., ....)



\-the peripheral resource in rcc node

\&rcc {

RIFPROT(RIF\_RCC\_RESOURCE ..../\* Feature = ...\*/

Table 183. RCC register allocation to RIF resource and access conditions

column RCC RIF resource number

and for flexgen clocks

Table 133. Kernel clock distribution overview

column 5 (flexclkgen channel number )



###### Implementation and debug tips :



INTRODUCING\_THE\_RIF\_ARCHITECTURE\_V3.pdf

m33\_RIF\_configuration\_implementation\_and\_debug\_tips.pdf

