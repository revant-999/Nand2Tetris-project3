# Project 3: Sequential Logic (Memory)

## Overview
Project 3 of the Nand2Tetris course focuses on building **sequential logic circuits** - components that have memory and can maintain state over time. Unlike combinational logic (Projects 1-2), sequential chips depend on both current inputs and past history.

## Learning Objectives
- Understand the concept of **time** and **state** in digital circuits
- Build memory elements from basic flip-flops
- Create registers and RAM units
- Implement a Program Counter (PC)
- Learn how clocked sequential logic enables computation

## Background: What is Sequential Logic?

**Combinational Logic** (Projects 1-2):
- Output depends ONLY on current inputs
- No memory, no state
- Examples: AND, OR, Mux, ALU

**Sequential Logic** (Project 3):
- Output depends on current inputs AND previous state
- Has memory, maintains state over time
- Uses a **clock** to synchronize state changes
- Examples: Registers, RAM, Program Counter

### The Clock
All sequential chips in this project use a clock signal that oscillates between 0 and 1. State changes happen at the **rising edge** of the clock (when it goes from 0 to 1).

## Project Structure

### Part A: Elementary Memory Units
Build the fundamental memory components:

1. **Bit** - 1-bit register
   - Stores a single bit
   - Foundation for all memory

2. **Register** - 16-bit register
   - Stores a 16-bit value
   - Built from 16 Bit chips

3. **RAM8** - 8-register RAM
   - 8 registers with address selection
   - Your first addressable memory

4. **RAM64** - 64-register RAM
   - Built from 8 RAM8 chips
   - Learn hierarchical memory design

5. **PC** - Program Counter
   - Special 16-bit register with inc/load/reset
   - Critical for instruction sequencing

### Part B: Larger Memory Units
Scale up your memory:

6. **RAM512** - 512-register RAM
   - Built from 8 RAM64 chips

7. **RAM4K** - 4096-register RAM
   - Built from 8 RAM512 chips

8. **RAM16K** - 16384-register RAM
   - Built from 4 RAM4K chips
   - Complete computer memory!

## Key Concepts

### The DFF (Data Flip-Flop)
- **Built-in primitive** - you don't implement this
- Outputs the input from the *previous* clock cycle
- Creates the fundamental "memory" capability
- Notation: `out(t) = in(t-1)`

### Load Control
Most memory chips have a **load** bit:
- `load=1`: Store the input value
- `load=0`: Keep the current value (ignore input)

This lets you decide WHEN to update memory.

### Address Decoding
RAM chips use addresses to select which register to access:
- **RAM8**: 3-bit address (selects 1 of 8 registers)
- **RAM64**: 6-bit address (selects 1 of 64 registers)
- **RAM512**: 9-bit address (selects 1 of 512 registers)

You'll use **DMux** to route inputs and **Mux** to select outputs.

## Design Patterns

### Pattern 1: Building a Register
```
Input → [Mux] → [DFF] → Output
         ↑        ↓
       load      feedback loop
```
The Mux chooses between:
- New input (if load=1)
- Current output (if load=0)

### Pattern 2: Building RAM from Smaller RAM
```
Address bits split into:
- High bits: select which sub-RAM
- Low bits: address within that sub-RAM

Use DMux8Way to route input to correct sub-RAM
Use Mux8Way16 to select output from correct sub-RAM
```

### Pattern 3: Program Counter Priority
```
reset (highest priority)
  ↓
load
  ↓
inc
  ↓
hold (default)
```

## Implementation Tips

### For Registers
1. Start with the Bit chip - understand the DFF feedback loop
2. A Register is just 16 Bits in parallel
3. Remember: all bits share the same load signal

### For RAM
1. **Decode the address**: Use DMux to select which register/sub-RAM to write to
2. **Broadcast the input**: Send input data to all registers (only selected one will load)
3. **Multiplex the output**: Use Mux to select output from the addressed register
4. **Hierarchical design**: RAM64 is made of RAM8, RAM512 is made of RAM64, etc.

### For the Program Counter
1. Implement the priority chain using cascading Mux16
2. Don't forget: you need to load the register whenever ANY control signal is active
3. Use `Or` gates to combine control signals for the load input


## Testing Your Chips

Each chip comes with:
- `.hdl` file - your implementation
- `.tst` file - test script
- `.cmp` file - expected output

Run tests using the Hardware Simulator:
```bash
HardwareSimulator.sh ChipName.tst
```

### Test-Driven Development
1. Read the chip specification carefully
2. Understand the test file expectations
3. Implement your chip
4. Run the test
5. Debug any differences between your output and the .cmp file

## Deliverables

You should complete these HDL files:

**Part A (projects/3/a/)**
- Bit.hdl
- Register.hdl
- RAM8.hdl
- RAM64.hdl
- PC.hdl

**Part B (projects/3/b/)**
- RAM512.hdl
- RAM4K.hdl
- RAM16K.hdl

## Resources

- **Textbook**: Chapter 3 - Sequential Logic
- **Course Website**: www.nand2tetris.org
- **Hardware Simulator**: Use to test and debug your chips
- **Appendix A**: HDL syntax reference

## Time Estimate
- Part A: 3-5 hours
- Part B: 1-2 hours
- Total: 4-7 hours

Part B is faster because you're applying the same patterns you learned in Part A!

