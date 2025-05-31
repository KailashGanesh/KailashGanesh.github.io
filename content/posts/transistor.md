---
title: "What's a Transistor anyway?"
date: 2025-05-28T12:17:38Z
draft: true
---

## What is a Transistor?
A Transistor is a solid-state switch or amplifier, it's also one of the basic building blocks of modern electronics.

| ![picture of bunch of transistors](./images/transistors.png) | ![schematic symbol of transistor](./images/transistor-symbol.png)<br>schematic symbol of a transistor |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
<small>Transistors in different configurations from <a href="https://en.wikipedia.org/wiki/Transistor" > Transistor wikipedia</a></small>


## How does it work? 
A transistor is made of a semiconductor material, which depending on the conditions, it can be a conductor (like copper) or an insulator (like rubber).

A transistor typically has 3 terminals, You can apply a small charge to one of the terminals (usually called Base/Gate) to control the conditions

**As a switch:** So, we control the conditions to make it a condition to turn on the switch; Make it an insulator when we want to turn off the switch

**As an Amplifier**: since we can apply a small voltage to the Base/Gate to "turn on" the transistor, we can supply a bigger voltage at the collector so that the emitter will output a higher voltage

Simple enough, right? Let's look at the chemistry real quick


- n-type, p-type
- Mention _semiconductors_ and how they allow control of current flow.
- Introduce the three terminals: **Base/Gate, Collector/Drain, Emitter/Source** (depending on type).
What's special about transistors? 
	transistors vs vacuum tubes
	transistors vs relays
What are the different kinds of transistors?
- **Bipolar Junction Transistor (BJT)**
- **Field Effect Transistor (FET)**
    - **MOSFET** (used in CPUs)    
- Include _IGBT_, _JFET_, if you want broader coverage.
What are non-computer uses of transistors?
	Mention hearing aids, audio amplifiers, radios, medical devices, etc.

Haow does it make a computer?

Logic gates
	Built from transistors, represent binary logic (AND, OR, NOT).
ALU
	It’s a prt of the CPU that performs arithmetic and logic.
Adder
	Half Adder
	Full Adder
CPU layout
	They are made in a FAB, and they are usually really tiny.
SOCs and what they are
- Combine CPU, GPU, RAM, and more on a single chip.
- Used in smartphones, IoT, etc.
How small can they get?
	current size
	Moore's law
	Introduce quantum tunnelling as a barrier.
	How smaller transistors lead to lower power consumption.

What is an FPGA? 
How can you upload code and change its security?
	- FPGAs sound useful, we are using them to learn -- what is the actual use for them in industry?
		Aerospace, automotive, high-frequency trading, and prototyping.
	- If you can make a "RAM" in FPGA, then is all memory just transistors?
		- Talk about **SRAM** and **DRAM**, how they differ in structure, but still use transistors.


	
Can Transistors act like neurons?
- Memristors and neuromorphic computing.
- A paper that showed a modified transistor can mimic neuron behaviour (you can cite the _leaky integrate-and-fire_ model).


## References

