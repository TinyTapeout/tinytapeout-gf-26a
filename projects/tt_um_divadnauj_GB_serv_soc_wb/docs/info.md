<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->


# RISC-V SoC based on the SERV core

## How it works

This is a RISC-V SoC based on the SERV and SERVILE cores from [https://github.com/olofk/serv.git](https://github.com/olofk/serv.git). The SERV core has been adapted to support the RV32E specifications. The register file was implemented via an DFF-based SRAM of 19x32 bit, 15 General Purpose Registers (GPR) and 4 CSR. 

The SoC is composed of a [SERV](https://github.com/olofk/serv.git) core, a [GPIO](https://github.com/open-design/riscv-soc-cores/tree/master/cores/gpio), an [UART](https://github.com/olofk/uart16550) a 64-bit timer and a [QSPI](https://github.com/by17s/RISCV-KianV-BareMetalStyle/blob/main/src/qqspi.v) controller. All components connected via a wishbone bus interconect. The QSPI controller allows the SoC to access an external QSPI FLASH and RAM memories using the [QSPI Pmod](https://github.com/mole99/qspi-pmod/tree/main) board. 

The following diagram ilustrates the main system interconection. 

![alt text](./serv-e-wb-soc.svg)


### Memory Map

|||
|-|-|
|Peripheral| Address|
|QSPI-FLASH| 0x00000000 - 0x00FFFFFF|
|QSPI-RAM1 | 0x01000000 - 0x017FFFFF|
|QSPI-RAM2 | 0x01800000 - 0x01FFFFFF|
|UART-16550| 0x90000000 - 0x90000007|
|GPIO      | 0x91000000 - 0x9100001F|
|MTIMEL    | 0xFFFFFFF0 - 0xFFFFFFF3|
|MTIMEH    | 0xFFFFFFF4 - 0xFFFFFFF7|
|MTIMECMPL | 0xFFFFFFF8 - 0xFFFFFFFB|
|MTIMECMPH | 0xFFFFFFFC - 0xFFFFFFFF|

> **NOTE:** The whole system works maximum at 25Mhz on gf180mcu and 50MHz on sky130A. 

It is worth mentioning that the SoC can execute code from both FLASH and SRAM memories, the execution from SRAM is posible thanks to an small bootloader loaded into the FLASH that receives the program from the UART and dumps it into the SRAM. 

### Pinout interface

The following is the pinout on the tiny tapeout chip: 

The gpio_o can be connected to any type of output, LEDs, LCDs, etc and the gpio_i can be connected to any kind of input, buttons, sensors etc.

The uart must be connected to your laptop via an usb-serial converter (e.g., rs232rl or similar).

|||||
|-|-|-|-|
|#|Input (ui)|Output (uo) |Bidirectional (uio)|
|0|gpio_i[0] | gpio_o[0] | cs_flash |
|1|gpio_i[1] | gpio_o[1] | sio0 |
|2|gpio_i[2] | gpio_o[2] | sio1 |
|3|gpio_i[3] | gpio_o[3] | sck |
|4|gpio_i[4] | gpio_o[4] | sio2 |
|5|gpio_i[5] | gpio_o[5] | sio3 |
|6|gpio_i[6] | gpio_o[6] | cs_ram0 |
|7|uart0_rx  | uart0_tx  | cs_ram1 |

## How to test

### Install the RISC-V toolchain with RV32E support (Ubuntu)

#### Prerequisites

```bash
#using bash
sudo apt-get install autoconf automake autotools-dev curl python3 python3-pip python3-tomli libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev ninja-build git cmake libglib2.0-dev libslirp-dev libncurses-dev
```

#### Configure and compile the crosscompiler for RV32E:
```bash
git clone --recursive https://github.com/riscv/riscv-gnu-toolchain.git
cd riscv-gnu-toolchain
sudo mkdir -p /opt/riscv32e # you can pickup any location in your system, this examples is for ubuntu 
./configure --prefix=/opt/riscv32e --with-arch=rv32e --with-abi=ilp32e
sudo make -j$(nproc)
# Make the instalation directory available and accesible ( you need to run this every time you open a new terminal session)
export PATH=/opt/riscv32e/bin:$PATH 
# This command will permanently add the toolchain directory to your user environment; In this way the toolchain will be available everytime you open a terminal session.
echo 'export PATH=/opt/riscv32e/bin:$PATH' >> ~/.bashrc 
```

### Install the RISC-V toolchain with RV32E support (MacOS - Apple Silicon)

#### Prerequisites

```bash
# using homebrew
brew install python3 gawk gnu-sed make gmp mpfr libmpc isl zlib expat texinfo flock libslirp ncurses ninja bison m4 wget
```

#### Configure and compile the crosscompiler for RV32E:
```bash
git clone --recursive https://github.com/riscv/riscv-gnu-toolchain.git
cd riscv-gnu-toolchain
sudo mkdir -p /opt/riscv32e # you can pickup any location in your system, this examples is for ubuntu 
source macos.zsh #set up the MacOS paths
./configure --prefix=/opt/riscv32e --with-arch=rv32e --with-abi=ilp32e --disable-gdb
sudo make -j$(sysctl -n hw.logicalcpu)
# Make the instalation directory available and accesible ( you need to run this every time you open a new terminal session)
export PATH=/opt/riscv32e/bin:$PATH 
# This command will permanently add the toolchain directory to your user environment; In this way the toolchain will be available everytime you open a terminal session.
echo 'export PATH=/opt/riscv32e/bin:$PATH' >> ~/.zshrc 
```



### Install Python tools
Create a python environment and install the requirements (sugested miniconda, but any other environment should also work)

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
bash miniconda.sh -b -p $HOME/miniconda  
conda create -n ttgf26a-soc python=3.11
conda activate ttgf26a-soc
pip install -r requirements.txt
```

## Run Examples

> The following sugested schematic should be implemented to try out the proposed examples. The SoC requires external Flash and SRAM memories under the SPI or QSPI protocols; you can either use the [QSPI Pmod](https://github.com/mole99/qspi-pmod/tree/main) board or individual memories W25Q128 and APS6404L as depicted in the schematic. The clock must be established to run at 25MHz, which is the maximum achievable SoC frequency. It is worth noting that any lower clk frequency can be used, in that case you need to modify the bootloader frequency accordingly. 

> The examples require to connect switches to the **gpio_i[\*]** ports and LEDs to the **gpio_o[\*]** ports. However, if you want to try your own programs, you can use these ports to connect any peripheral of your preference.

> Finally, an USB to Serial converter is required to evaluate and interact with most of the examples. Furthermore, programming the SoC is also possible via the UART. 

> ![alt text](./schematic.svg)

This is an example using the TTGF26a Demo boar
> ![alt text](./TTGF26a-serv.jpeg)

## Run prebuild examples

1. Program the flash memory using the [tinytapeout-flasher](https://tinytapeout.github.io/tinytapeout-flasher/). 
2. Select custom Firmware and select the [nmon_25MHz.bin](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/0-riscv-nmon/nmon_25MHz.bin) file, it is located in `sw/0-riscv-nmon/nmon_25MHz.bin` 
3. Click on the FLASH button and wait. (This proccess will take some minutes)

![alt text](./TTFlasher.png)

4. Disconect the board from the flasher and connect it to the [Commander](https://commander.tinytapeout.com/) app. Be sure you select the projet 135. 

![alt text](./TTComander.png)

5. On a terminal (or any other app e.g., putty, teraterm, screen) open the serial port connected to the project via the usb-serial device. 

    ```bash
    screen /dev/ttyUSB0 115200 #be sure you use the correct device name in your computer
    ```

    Once connected you will get this prompt from the project. This is the bootloader app executed by default at the address 0x00000000

    ```bash
    nmon commands:
    q - quit
    d <addr> - read 32-bit word from <addr>
    w <addr> <val> - write 32-bit word to <addr>
    g <addr> - jump to <addr>
    use <ESC> key to interrupt current command

    nmon> 
    ```

6. In the terminal you can run `g000004000` and after a couple of seconds you will se a MicroPython prompt. You can interact with the app using python syntax. 

    ```bash
    nmon> g 00000400
    MicroPython v1.28.0 on 2026-07-18; ttgf26a-serv-soc-wb with SERV-E
    Type "help()" for more information.
    >>> 
    ```

7. If you want to run any other example, simply press the reset button on the board and you will get the bootloader prompt. select the address of the application according to the following table (e.g, g001c3400 will run simple app using FreeRTOS). This applications are also available under the `/sw` directory where further details on each of them are provided. 

    |||
    |-|-|
    |Test App| Address |
    |[riscv-nmon](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/0-riscv-nmon/)   |00000000|
    |[MicroPython](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/10-uPython-basic/)                      |00000400|
    |[blink led](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/1-blink_led/)                        |00065400|
    |[gpio echo](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/2-gpio_echo/)                        |00097400|
    |[uart stub 1](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/3-uart_stub_1/)                      |000c9400|
    |[uart stub 2](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/4-uart_stub_2/)                      |000fb400|
    |[uart puts](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/5-uart_puts/)                        |0012d400|
    |[uart getc](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/6-uart_getc/)                        |0015f400|
    |[systmr irq](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/7-systmr-irq/)                       |00191400|
    |[FreeRTOS demo1](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/8-FreeRTOS-demo1/)                   |001c3400|
    |||


## Compile and load individual programms into the SoC
1. Change directory to any of the available projects, or create a new project using any of the examples as reference.
2. Compile the program as follows
    ```bash
    conda activate ttgf26a-soc #make sure you are using the correct python environment
    cd ./sw/1-blink_led
    make PATCH=1 clean build
    ```
    > why do we need to pass a PATCH flag? Well, I dicovered a bug while reading/storing 16 bits on memory. Luckily I found a way to solve it. See more details in [Troubleshoting-16-bit-data-types](#troubleshoting-16bit-data-types)

3. Load the application into the SoC. (This uses `nmon` bootloader to load the program into RAM)

    ```bash
    cd ./sw/1-blink_led
    python ../0-riscv-nmon/bootloader.py <SerialPort> application.elf
    ```

    After running the command you will get a similar outpus as the following: 
    ```log
    [INFO] ELF: application.elf
    [INFO] Words to load: 2101
    [INFO] Waiting for nmon prompt...
    [INFO] Connected
    [INFO] Loading your program: application.elf
    100%|███████████████████| 2101/2101 [00:33<00:00, 62.61words/s]
    [SUCCESS] Program loaded and started!
    [INFO] Open a serial terminal to see the output (115200 8N1)
    ```

4. This programming method might become slow when trying to load large programs, in that case you can simply compile, generate the binary file and flash it direcly using the [tinytapeout-flasher](https://tinytapeout.github.io/tinytapeout-flasher/). In that case, the compilation process is the following: 
    ```bash
    conda activate ttgf26a-soc #make sure you are using the correct python environment
    cd ./sw/1-blink_led
    make LINKERSCRIPT=SERVE-wb-soc-brom PATCH=1 clean build
    ```
    > the generated *.bin file is then loaded into the flash memoery via the [tinytapeout-flasher](https://tinytapeout.github.io/tinytapeout-flasher/) app.


The following is the complete set of basic examples provided along the SERV-E SoC. Every example has details about how to compile and program on the SERV-E SoC.

[0-ricv-nmon](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/0-riscv-nmon/): This is a basic bootloader living in the flash memory, it can be used to dump a program into de SRAM comming from the uart port.

[1-blink_led](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/1-blink_led/): Basic blink led.

[2-gpio_echo](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/2-gpio_echo/): Simple GPIO echo, copies inputs and put it to the outputs.

[3-uart_stub_1](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/3-uart_stub_1/): Uses the nmon uart function to access the uart.

[4-uart_stub_2](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/4-uart_stub_2/): Uses the nmon uart function to access the uart.

[5-uart_puts](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/5-uart_puts/): Explicit uart driver implementation, just transmision from SoC to PC.

[6-uart_getc](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/6-uart_getc/): Explicit uart driver implementation RX/TX.

[7-systmr-irq](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/7-systmr-irq/): Timer IRQ implementation example.

[8-FreeRTOS-demo1](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/8-FreeRTOS-demo1/): Simple FreeRTOS port for the SoC.

[9-FreeRTOS-demo2](https://github.com/divadnauj-GB/tt_um_divadnauj-GB_serv_soc_wb/tree/main/sw/9-FreeRTOS-demo2/): Simple FreeRTOS port for the SoC.


## External hardware

This project requires an external SPI Flash/Ram memory. The project has been proven using [QPMOD](https://github.com/mole99/qspi-pmod/tree/main). You also need to connect an USB to Serial conversor to interact with the system. 

## FPGA proven design
This design has been proved on an FPGA device via the DE10-nano board and the FPGA Development Kit from Tiny Tapeout.  

## Contact
Connect with me on [LinkedIn](https://www.linkedin.com/in/juan-david-guerrero-balaguera/).

## Troubleshoting 16bit data types
Recently I discovered that the SoC might fail when using 16bit data types. It was a rookie mistake, After countless hours of debugging, I found out that the SH intruction (Store half word) uses big endian instead of little endian. The problem was in the qspi memory controller when handling 16bit stores. I already patched the RTL so when using FPGAs the problem is solved, Unfortunatelly on the ASIC submitted to the **ttgf26a** shuttle already has the issue. Therefore, we need to avoid using SH intructions direclty on the hardware. There might be sophisticated solutions to patch the ASIC problem such as modifying the compiler or creating an specific SDK for the SERV-SoC. However, the problem might be just for that ASIC so I'm not fully convinced that it worth it to make such an effort. you can simply avoid using 16bit datatypes. Therefore, I just decided to write a simple python script able to patch the final ELF file using some trampolin instructions. It is not an elegant solution, but it does its job, at least for small programs. 

## how to patch SH intructions?

1. Setup your linker script to create a memory section (e.g., .patch) between the .text and .data sections.
2. At the begining of your main file create a constant variable linked to the section we just created in the linker script. Here some example. 
    ```c
    __attribute__((section(".patch")))
    const unsigned char patch_area[4] = {0};
    ```
3. Compile your application as usual. 
4. On the final ELF file generated by the crosscompiler, execute the following command:

    ```bash
    # you need a python environment that inlcudes the following packages pyelftools, and capstone. 
    python ./sw/0-riscv-nmon/elf_sh_patcher.py <yourELFfile.elf> -c riscv32-unknown-elf-
    ```
After that you can take the final ELF and flash or program you SoC via the bootloader.



