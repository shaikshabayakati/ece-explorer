# Circuits and hardware design

[Back to the course](../README.md) · [Choose a capstone](../capstone.md)

## 1. Circuit basics and analog electronics

**Roadmap**

1. Learn voltage, current, resistance, power, Ohm's law, and series versus parallel connections.
2. Use Kirchhoff's laws to predict node voltages and branch currents. Practice on a voltage divider and an LED with a series resistor.
3. Add a capacitor to study charging, discharging, and low-pass filtering. Compare the measured response with the time constant `R × C`.
4. Move on to diode behavior, transistor switches, and op-amp buffers and amplifiers.

| Resource | Start with |
| --- | --- |
| Learn | [All About Circuits textbook](https://www.allaboutcircuits.com/textbook/) · Start in Volume I with basic concepts, Ohm's law, and series/parallel circuits. [MIT Circuits and Electronics](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/) goes deeper. |
| YouTube | [Afrotechmods](https://www.youtube.com/@Afrotechmods) · Find the videos on voltage dividers, capacitors, and practical op-amps. |
| Projects | [All About Circuits projects](https://www.allaboutcircuits.com/projects/) · Browse sensor circuits, audio amplifiers, and LED projects. |
| Simulate | [CircuitJS](https://www.falstad.com/circuit/index.html) · Browser simulator with example circuits and graphs. |

**First lab · Predict and measure (45–60 min).** In **Circuits → Basics → Voltage Divider**, edit the source to 5 V and use the divider with two 10 kΩ resistors. Measure 2.5 V at the midpoint. Increase the lower resistor to 20 kΩ and look for about 3.33 V without a load. Then open **Circuits → Basics → Capacitor**. Set `R = 10 kΩ` and `C = 100 µF`, then move the switch to connect the 5 V source. A capacitor charging from zero should reach about 3.16 V after one second. Use the simulator's time plot to compare.

**Try next.** Put a third resistor from the divider output to ground and explain why the output voltage changes.

## 5. Digital design, FPGAs, and VLSI

**Roadmap**

1. Learn binary numbers and truth tables. Build gates, a multiplexer, and an adder.
2. Add memory and time. Study flip-flops, clocks, resets, counters, and finite-state machines.
3. Describe a design in Verilog and write a testbench that exercises it. Read waveforms before trying to synthesize the design.
4. Compare mapping logic onto a field-programmable gate array (FPGA) with building an application-specific chip (ASIC). For the latter, trace how register-transfer level (RTL) logic moves through synthesis, placement, routing, and timing checks in a very-large-scale integration (VLSI) flow.

| Resource | Start with |
| --- | --- |
| Learn | [HDLBits problem sets](https://hdlbits.01xz.net/wiki/Problem_sets) · Begin with the wire, inverter, gates, and D flip-flop exercises. [Tiny Tapeout HDL guide](https://tinytapeout.com/hdl/) shows a route from code to an ASIC project. |
| YouTube | [Nandland](https://www.youtube.com/@Nandland) · Start with FPGA basics, counters, and testbenches. |
| Projects | [Tiny Tapeout chip gallery](https://tinytapeout.com/chips/) · Look for counters, display drivers, or small games and open their design repositories. |
| Simulate | [HDLBits](https://hdlbits.01xz.net/wiki/Problem_sets) checks exercises in the browser. [EDA Playground](https://www.edaplayground.com/) lets you run your own design and testbench with an account. |

**First lab · A 4-bit counter (60–90 min).** Write a counter that clears to zero on the rising clock edge when reset is high and increments otherwise. In your testbench, assert reset, release it, and keep the clock running long enough for the counter to pass 15. Save a waveform showing `0 → 1 → 2` and `15 → 0`. Assert reset again while the count is nonzero and check that it clears on the next rising edge.

**Try next.** Add an enable input and verify that the count holds when enable is low. Browse a Tiny Tapeout design and find its RTL, tests, and interface pins.

## 9. PCB design

**Roadmap**

1. Read a component datasheet and distinguish the schematic symbol, physical footprint, and pin numbering.
2. Draw a schematic and run the electrical rules check (ERC). Assign footprints and verify connector orientation.
3. Define a board outline, place components, route traces, and run the design rules check (DRC).
4. Look at the 3D view and exported Gerbers to check the physical layout. Review the schematic and part list before ordering anything.

| Resource | Start with |
| --- | --- |
| Learn | [KiCad documentation](https://docs.kicad.org/) · Open the **Getting Started** guide for your installed version and follow the example project. |
| YouTube | [Phil's Lab](https://www.youtube.com/@PhilsLab) · Look for an introductory KiCad schematic-to-layout walkthrough. |
| Projects | [Adafruit Feather M4 Express PCB files](https://github.com/adafruit/Adafruit-Feather-M4-Express-PCB) · Look at how connectors, power, and the microcontroller are arranged in a shipped product. |
| Simulate and inspect | [CircuitJS](https://www.falstad.com/circuit/index.html) for functional circuit checks. Use KiCad's 3D viewer, DRC, and Gerber viewer to inspect the physical design. |

**First lab · An LED breakout (60–90 min after setup).** Sketch a two-pin power connector, series resistor, and LED. Simulate the circuit at 5 V with a 330 Ω resistor. In KiCad, assign footprints, place the connector at the board edge, route the board, and run ERC and DRC. Check LED polarity against its footprint markings. Save an image and export Gerbers for inspection.

**Try next.** Design a breakout for a single sensor, with labeled connector pins and a decoupling capacitor close to the sensor supply pin.

## 10. Power electronics

**Roadmap**

1. Calculate input and output power. Compare the heat dissipated by a linear regulator with the losses of a switching regulator.
2. Learn what inductors, capacitors, diodes, and switches do in buck and boost converters.
3. Simulate a buck converter. Compare the average output, ripple, and response to load changes. Inspect inductor current to see when continuous conduction is a reasonable assumption.
4. Explore feedback regulation, efficiency measurements, and layout. Trace the path of the switching current in a reference design.

| Resource | Start with |
| --- | --- |
| Learn | [TI's basic buck converter calculations](https://www.ti.com/lit/an/slva477b/slva477b.pdf) for a guided calculation. [MIT Power Electronics](https://ocw.mit.edu/courses/6-334-power-electronics-spring-2007/) for a deeper course. |
| YouTube | [Sam Ben-Yaakov](https://www.youtube.com/channel/UCvblt729tnRzoQqhAinlx8A) · Start with a buck converter overview and watch how inductor current changes over a switching period. |
| Projects | [TI Reference Designs](https://www.ti.com/reference-designs/index.html) · Look for low-voltage buck designs with a schematic and measured efficiency plots. |
| Simulate | [CircuitJS](https://www.falstad.com/circuit/index.html) · Choose **Circuits → Power Converters → Buck Converter**. [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) is a desktop option for detailed SPICE simulations. |

**First lab · Voltage conversion (45–60 min).** Examine an open-loop buck converter in simulation. At steady state with an ideal converter in continuous conduction, average output is approximately input voltage times duty cycle. Compare two duty cycles, such as 25% and 50%, with the same input and load. Record the average output and peak-to-peak ripple. Check whether inductor current reaches zero before using the ideal approximation to explain your results.

**Try next.** Change the output capacitance and check how it affects ripple with the input voltage, load, and duty cycle held fixed.
