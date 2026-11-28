# Computing 101
- All roads lead to the CPU then the logic gates
    - Programs/RAM/IO -> CPU -> Logic Gates

## Assembly
- Is assembled into binary code
- Is as close as one can get to speaking to the computer
- **Tells the CPU what to do**
    - In terms of English,
        - Sentence -> an "instruction" in assembly
        - Verb -> the action; "operation" in assembly
        - Noun -> the action reciever; "operand" in asssembly -> data: provided data, data in use (stored in registers), data stored
- The language is as simple as can be
- Assembly language depends on the CPU architecture (different CPU architecture == different assembly *dialects*)
    - Regardless, an instruction will always be a operation + operands
    - For x86 there are two syntaxes: Intel & AT&T

- Registers -> stored directly in the CPU for easy/quick access
    - Typically the same size as the word width of the architecture
        - On 64-bit architecture, most registers will hold 64 bits
    - Can be accessed partially (syntax does reflect the history of the registers)
    - Operations:
        - > Note: data directly mentioned in an instruction is known as the immediate value
        - mov -> move data into a register (mov rax, 1)
            - Caveat: setting a 32bit partial (and 32bit partial **only**) will zero out the register because of performance reasons
            - Caveat 2: mov doesn't *mov*e data it copies it
        - movsx -> preserves the sign from a lower partial register to a higher register (movsx rax, eax)
            - mov eax, -1 // now eax == 4294967295 and -1
            - // mov rax, eax // now rax == 4294967295 **only**
            - // movsx rax, eax // now rax == 4294967295 and -1
        - add -> add rax, rdx == rax += rdx
        - sub -> sub rax, rdx == rax -= rdx
        - imul -> imul rax, rdx == rax \*= rdx (does truncate to the width of the registers)
        - inc -> inc rax == rax += 1
        - dec -> dec rax == rax -= 1
        - neg -> neg rax == rax = 0 - rax
        - not -> negates each bit in the register
        - and -> bitwise and
        - or -> bitwise or
        - xor -> bitwise xor
        - shl -> shl rax, 10 (shift the rax register 10 bits to the left)
        - shr -> shr rax, 10 (shift the rax register 10 bits to the right)
        - sar -> sar rax, 10 (shift the rax register 10 bits to the right while also preserving the sign)
        - ror -> ror rax, 10 (rax register loops by shifting right 10)
        - rol -> rol rax, 10 (rax register loops by shifting left 10)
    - rip register -> contains the address of the next instruction (not directly read/writable)
    - rsp register -> contains the address of the stack (a region which stores temporary data)
    - > Many registers exist. Like ones for the OS, ones for floating-point numbers computation, or ones for processing large data fast

- Building executable:
```
#!/bin/bash

FILE=$1 # .s file
OUT=$2

as -o $FILE.o $FILE # Assembler
ld -o $OUT $FILE.o # Linker

rm $FILE.o
```

- .s file:
```
.intel_syntax noprefix ; tells the assembler what syntax to use (here is intel)
.global _start ; tells the assembler to make _start visible at the linker level
_start: ; tells the linker where program execution should begin (else execution starts at the top of the file)
mov rax, 1
```

## Memory
- Registers are expensive ): -> we need a place to store lots of data fairly fast
- Is used for everything & there is too much to name it all so we address them linearly
    - Note: each address is to 1 byte in memory
    - From 0x10000 (for security reasons) -to> 0x7fffffffffff (for architecture/OS purposes)
- The process' memory is initially partially filled by the OS
    - Contains:
        1. Program Binary Code
        2. Dynamically Allocated Memory (managed by libraries)
        3. Library Code
        4. The Stack
        5. OS Helper Region
        - The proccess can request more memory (known as the Dynamic Mapped Memory)

- The Stack
    - Registers and immediates can be **push**ed onto the stack or **pop**ped off the stack
        - push 0x1
        - pop rax ; rax = 0x1
    - Each stack entry is the bit width of the architecture
        - Note: even on 64-bit CPUs we can only push 32-bit immediates
    - Follows First In Last Out (FILO)
    - Is placed randomly, but typically at a higher address (because it...)
    - Grows backwards: push -> substracts 8 from rsp, pop -> adds 8 from rsp
- push rcx:
```
sub rsp, 8
mov [rsp], rcx
```
- pop rcx:
```
mov rcx, [rsp]
add rsp, 8
``` 
- [address or register-storing-address] -> references the value at the address
    - mov rax, [0x111] -> rax => value @ 0x111
    - mov [0x111], rax -> value @ 0x111 => rax
    - addresses can be calculated directly within the bracket some sort of base address + offset 
        - mov rbx, [rsp+rax\*8]
    - lea -> lea rbx, [rsp+rax\*8+5] ; rbx now contains the calculated address
    - Limited to: reg+reg\*(2 or 4 or 8)+value

- Fewer bits can be loaded by simply using partials
    - In this case storing 32bit partials **doesn't** zero out the register

- Memories stores items in little-endian (aka backwards)
    - little-endian -> LSB -to> MSB (memory)
    - big-endian -> MSB -to> LSB (register)
    - Note: only bytes are affected, not individual bits

- RIP-Relative Addressing
    - lea can directly access the rip register
    - we are able to read/write to the location the rip register is pointing towards
        - mov rax, [rip]
        - mov [rip], rax

- Writing immediate values to memory requires specifying a size
    - mov DWORD ptr [rax], 0x1111

## Bits, text, and numbers
- Binary (base 2): 0, 1
- Computers speak binary because of logic gates
- We can use a base `2^x` to represent x digits at once
    - Ex) Base 8 ($2^3$) - commonly prefixed with 0
        - Can represent 101 as a single character
    - Ex) Base 16 ($2^4$) - commonly prefixed with 0x
        - Can represent 1101 (nibble) as a single character
- Bits can be used to express text with encoding formats...
    - ASCII (American Standard Code for Internet Exchange)
    - UTF-8 (ASCII successor, 98% of the web)
- Nibble: half a byte (4bits)
- Byte: a grouping of bits
    - Historically bytes are of different bit length
    - Modern day bytes are typically just 8-bits
- Word: a grouping of bytes
    - The architecture defines the word *width*
    - Half Word "word": 2 bytes (16bits)
    - Double Word "dword": 4 bytes (32bits)
    - Quad Word "qword": 8 bytes (64bits)
- A 64-bit machine can reason up to 64 bits at a time
    - In practice, there can be more
    - 64bits can express a minimum of 0 and a maximum of $2^64 - 1$
    - Integers overflow/wraps around if overflow or underflow
        - Overflow/underflow bits do get placed in a special place
- Negative numbers: two's complement
    - Negative numbers are represented as the large positive numbers
        - Ex) -1 == 255
        - Ex) -2 == 254
    - Arithmetic operations don't have to care about the sign
    - Note: In 8bits the smallest signed number is -128 and largest is 127 as opposed to non-signed 0, 255
- Anatomy of a Word
    - MSB (Most Significant Bits/Bytes)
        - Leftmost bits/bytes
        - Changes affect the number the most
    - LSB (Least Significant Bits/Bytes)
        - Rightmost bits/bytes
        - Changes affect the number the last

## Software Introspection
- `objdump` - tool for disassembling a given binary
    - `objdump -d -M intel` - disassemble into intel syntax
    - `objdump` displays the raw bytes of each instruction along side human-readable ones
    - With this we're able to see items we wouldn't have seen otherwise by running the binary
- `strace` - traces the syscalls called & their parameters w/ the functionality of the Linux OS
- GDB (GNU Debugger) - enables the close monitoring and introspection of another process
    - Quit gdb w/ `quit` or `q`
    - `starti` starts the program at the first instructions and pauses there
    - `disassemble` `disas` - to disassemble to currently running code into asm
    - `stepi` `si` - to only execute a single line of instruction
    - Read values of registers by `print $<reg>` (e.g `print $rax`)
    - Set values to registers by `set $<reg>` (e.g `set $rax = 5`)
    - `x` - to examine memory (change format by appending `/<format>`)
        - `x $rsp` - examines the memory @ $rsp
        - `/a` - tells `x` to display the value as a memory address
            - One is able to offset the address simply by adding to the address (e.g `x/a $rsp+8`)
            - Like `/x` but 8 bytes instead of 1
        - `/s` - tells `x` to display the value as a string
        - `/d` - tells `x` to display the value as a decimal
    - `int3` in an assembly binary pauses the program (known as the *breakpoint*)
    - `run` `r` - runs the program, accepts arguments to be passed to the program, and allows redirection

## IO
- System Calls
    - An instruction which performs *calls* to the OS
    - `syscall` triggers the system call specified by the value in rax
    - Linux has over 300 system calls ([cheatsheet](https://im0use.github.io/2022/06/14/syscall-cheatsheeti))
        - Manpages are a good source of documentation for such syscalls (man(2))
        - Syscalls return values in the `rax` register 
- Strings: a contiguous list of bytes in memory followed by a 0 byte
- Arguments [cheatsheet](https://ggbaker.ca/295/x86.html) 
- RIP Relative Addressing
    - Assembly provides a directive `.asciz` which emits the bytes of a string along with the 0 byte at the end
        - Use a label (e.g `path:`) to mark where those bytes start
    - Historically, programs would be loaded into the same areas in memory which means that the address can be hardcoded and one would be able simply do `mov rdi, path`, but today programs need to be compiled to even be loaded into memory which means that the assembler won't know the correct value at the time of assembling
    - To fix the problem we use `rip` register (contains the address of the next instruction) and offset it by the location of the label to get the correct address
        - Ex) `lea rax, [rip+path]
        - Note: [rip+path] adds the delta of rip & path to rip
## Control Flow : How to make decisions?
- Binary code lives in memory
- Instructions = Data (in assembly)
- x86 is called a "variable width instruction set architecture" (i.e based on instruction, there will be different amount of bytes that will encode it)
- ARM is fixed width
- The CPU knowns which instruction to run because RIP points at where to execute
- Instructions can be skipped with `jmp` which jumps to a label to continue execution
    - Note: the label isn't assembled; it's just used as a helper
- Instructons can be conditionally jumped (search the list up) which jumps based **rflags**
- rflags can be updated with instruction `cmp` or `test`
    - `cmp` performs sub & disards result
    - `test` performs bitwise and & discards result
    - Main conditional flags:
        - Carry Flag - was there an extra bit?
        - Zero Flag - was the result 0?
        - Overflow Flag - did results wrap around?
        - Signed Flag - was the result negative/signed?
- Functions in assembly utilize `call` and `ret`
    - `call` pushes the `rip` register and jumps to specified location
    - `ret` pops the `rip` register off and jumps to it
- Calling Conventions
    1. Callee and caller functions must agree on argument passing (i.e which registers will be used for arguments?)
        - Linux x86: push arguments (in reverse order), then call, finally return values in eax
        - Linux amd64: rdi, rsi, rdx, rcx, r8, r9, return values in rax
        - Linux arm: r0, r1, r2, r3, return values in r0
    2. Certain registers should be protected (i.e calling a function promises that certain registers will be returned in same state found)
        - Linux amd64: rbx, rbp, r12, r13, r14, r15

