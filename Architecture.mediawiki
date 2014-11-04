== Architecture ==

Computer has Harvard architecture. Program is stored in memory with 16-bit data bus. Data is stored in memory with 8-bit data bus.

CPU has the following registers:

* A,B,C,D - 8-bit general purpose registers
* M - 12-bit register for memory access
* LR - 12-bit register for subroutines return address and memory access
* PC - 12-bit program counter

Parts of M and LR registers can be also used as 8 bit registers. They have the following notations:

* Mh and LRh for 4 most significant bits. They are zero-extended, when accessed
* Ml and LRl for 8 least significant bits

C and D registers can also be joined into single 16-bit register, which 12 LSB can be transferred to/from other 12-bit registers.

CPU has 3 flags:

* CY - carry
* Z - zero
* S - sign

== Instruction set ==

The computer has the following instructions' classes:

* HALT
* MOV-8
* MOV-12
* MOV-Imm8
* MOV-Imm12
* LOAD
* STORE
* ALU operation
* CALL
* JUMP

All instructions have the same width of 16 bits.

Instruction execution consists of the following phases:

* Fetch. During this phase instruction code is loaded from memory, and INC register is loaded with current PC value plus one.
* Update PC/LR. INC value to PC or LR depending of current instruction.
* Exec. Execute the instrucion and save the result to the destination.

ALU operations also performs loading of source values into it's internal registers during the second phase of execution.

Instructions can have the following parameters:

* G - one of eight 8-bit registers (A, B, C, D, Mh, Ml, LRh, LRl)
* W - one of four 12-bit registers (CD, M, LR, PC)
* P - one of two 12-bit pointers (M, LR)
* Imm - immediate value (8 or 12 bits depending on instruction)

=== HALT ===

This class consists of a single instruction, which stops the clock and thus stops the execution of a program.

Intruction code:

    00000000 0-------

## MOV-8 ##

These instructions perform copying of one 8-bit register to another.

Format:

    MOV Gd, Gs

Instruction code:

    00000ddd 10sss---

* d - code of Gd register
* s - code of Gs register

Semantics:

    Gd := Gs

The result of assignment register to itself is undefined.

=== MOV-12 ===

These instructions perform copying of one 12-bit address register to another.

Format:

    MOV Wd, Ws

Instruction code:

    00000-dd 11-ss---

* d - code of Wd register
* s - code of Ws register

Semantics:

    Wd := Ws

When PC is read, then address of next instruction is read.
The result of assignment register to itself is undefined.

Simplified mnemonics:

* RET - MOV PC, LR

=== MOV-Imm8 ===

This instruction loads 8-bit immediate value into 8-bit register.

Format:

    MOV Gd, Imm8

Instruction code:

    00001ddd iiiiiiii

* d - code of Gd register
* i - immediate value Imm8

Semantics:

    Gd := Imm8

=== MOV-Imm12 ===

This instruction loads 12-bit immediate address into 12-bit M or LR register.

Format:

    MOV Pd, Imm12

Instruction code:

    011diiii iiiiiiii

* d - code of Pd register
* i - immediate value Imm12

Semantics:

    Pd := Imm12

=== LOAD ===

Loads 8-bit register from memory pointed by 12-bit pointer.

Format:

    LOAD G, P

Instruction code:

    010a0ddd --------

* a - code of address register P
* d - code of destination register G

Semantics:

    G := Mem[P]

Result of reading of Mh/Ml through M or LRh/LRl through LR is undefined.

=== STORE ===

Stores 8-bit register into memory at the address stored in 12-bit pointer.

Format:

    STORE G, P

Instruction code:

    010a1sss --------

* a - code of address register P
* s - code of source register G

Semantics:

    Mem[P] := G

=== CALL ===

Calls subroutine specified with it's address.

Format:

    CALL Imm

Instruction code:

    1aaaa111 aaaaaaaa

* a - immediate value of subroutine address

Semantics:

    LR := PC + 1
    PC := Imm

=== JUMP ===

Performs conditional or unconditional jump to the specified address.

Format:

    JMP Cond, Imm

There are the following possible conditions:

* A - jump always
* Z - jump if zero (Z=1)
* NZ - jump if not zero (Z=0)
* C - jump if carry (C=1)
* NC - jump if not carry (C=0)
* S - jump if negative (S=1)
* NS - jump if positive (S=0)

Instruction code:

    1aaaaccc aaaaaaaa

* c - code of jump condition
* a - immediate address

Semantics:

    IF (cond) PC := Imm

Simplified mnemonic:

* JMP Imm - JMP A, Imm

=== Binary ALU operations ===

ALU can perform binary operations on any pair of 8-bit registers.
The result of operation can be stored in eny 8-bit register.

Format:

    OP Gd, Gs1, Gs2

* OP - operation to calculate
* Gd - destination register
* Gs1 - first operand
* Gs2 - second operand

Instruction code:

    0001bddd bbxxxyyy

* b - code of operation
* d - code of destination register
* x - code of the first operand
* y - code of the second operand

ALU supports the following binary operations that are encoded by 'a' field of the instruction code:

* ADD - calculates sum of operands
* ADC - calculates sum of operands and carry
* // SUB - subtracts second operand from the first one
* // SBC - subtracts second operand and carry from the first one
* AND - calculates bitwise AND
* OR - calculates bitwise OR
* XOR - calculates bitwise XOR
* Unary - performs unary operation instead of binary. See the next section for details

Semantics of the operations:

    ADD (code 001):
        Gd = (Gs1 + Gs2) & 0xff
        CY = (Gs1 + Gs2) >> 8
        Z = Gd == 0
        S = Gd >> 7
    ADC (code 000):
        Gd = (Gs1 + Gs2 + CY) & 0xff
        CY = (Gs1 + Gs2 + CY) >> 8
        Z = Gd == 0
        S = Gd >> 7
    AND (code 100):
        Gd = Gs1 & Gs2
        CY = 0
        Z = Gd == 0
        S = Gd >> 7
    OR (code 101):
        Gd = Gs1 | Gs2
        CY = 0
        Z = Gd == 0
        S = Gd >> 7
    XOR (code 110):
        Gd = Gs1 ^ Gs2
        CY = 0
        Z = Gd == 0
        S = Gd >> 7
    SUB (code 011):
    SBC (code 010):

=== Unary ALU operations ===

Unary operations can be performed on any of 8-bit registers.
The result of operation can be stored in eny 8-bit register.

Format:

    OP Gd, Gs

* OP - operation to calculate
* Gd - destination register
* Gs - operand (source) register

Instruction code:

    00011ddd 11sssuu0

* d - destination register code
* s - source register code
* u - code of operation to perform

Unary operations are the following:

* NOT - bitwise not
* SHR - shift to right
* ROR - rotate to right
* RCR - rotate through CY to right

There are no shift left operations, because they can be simulated with ADD/ADC instructions.

Semantics of the operations:

    NOT (code 00):
        Gd = ~Gs
        CY = 0
        Z = Gd == 0
        S = Gd >> 7
    ROR (code 01):
        Gd[0:6] = Gs[1:7]
        Gd[7] = Gs[0]
        CY = 0
        Z = Gd == 0
        S = Gd >> 7
    SHR (code 10):
        Gd[0:6] = Gs[1:7]
        Gd[7] = 0
        CY = Gs[0]
        Z = Gd == 0
        S = 0
    RCR (code 11):
        Gd[0:6] = Gs[1:7]
        Gd[7] = CY
        CY = Gs[0]
        Z = Gd == 0
        S = Gd >> 7
