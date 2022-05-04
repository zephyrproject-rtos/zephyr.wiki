This document details the ARM architecture CI test strategy:

* ARMv6
    * M
        * Cortex-M0: [qemu_cortex_m0](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/qemu_cortex_m0)
        * Cortex-M0+: None
        * Cortex-M1: None

* ARMv7
    * A
        * Cortex-A9: [qemu_cortex_a9](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/qemu_cortex_a9)
    * R
        * Cortex-R4(F): None
        * Cortex-R5(F): [qemu_cortex_r5](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/qemu_cortex_r5)
        * Cortex-R7(F): None
        * Cortex-R8(F): None
    * M
        * Cortex-M3: [qemu_cortex_m3](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/qemu_cortex_m3), [mps2_an385](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/mps2_an385)
        * Cortex-M4(F): None
        * Cortex-M7(F): None

* ARMv8
    * A
        * Cortex-A53(F): None
    * R
        * Cortex-R52(F): None
        * Cortex-R82(F): None
    * M
        * Cortex-M33(F): [mps2_an521](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/mps2_an521)
        * Cortex-M55(F): [mps3_an547](https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/arm/mps3_an547)