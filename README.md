# ECE Explorer

A six-week introduction to electronics and communication engineering. Build a circuit, program a microcontroller, and sample the paths from robotics and IoT to chips and wireless systems. The core course takes about **four hours per week**. You can complete it without buying hardware.

## Start here

1. Open the [CircuitJS simulator](https://www.falstad.com/circuit/index.html) and choose **Circuits → Basics → Voltage Divider**. Use the two-resistor divider on the left. With the resistors equal, measure the output between the junction and ground, then predict what happens when you double the resistor connected to ground.
2. Save a screenshot and write down the input voltage, your prediction, and your measurement. Use the same predict → test → record routine for each lab.
3. Follow the weekly plan. Use the roadmaps to go deeper into the subjects you enjoy. If you're new to programming, spend 30 minutes on variables, conditions, loops, and functions in the [Python tutorial](https://www.w3schools.com/python/) before Week 2. The Arduino examples use C++, with each example small enough to read on its own.

## Six-week plan

| Week | What to do | What to save |
| --- | --- | --- |
| 1 · Circuits | Complete the voltage-divider lab, then explore the RC charging example in [Circuits and hardware](modules/circuits-and-hardware.md#1-circuit-basics-and-analog-electronics). | Two voltage measurements and the capacitor charging time. |
| 2 · Embedded systems | Run the [Wokwi button and LED lab](modules/connected-devices-and-robots.md#2-embedded-systems). Change the debounce timing and test a held press. | A simulation link and a three-case test table. |
| 3 · Robotics or IoT | Choose the [robot obstacle lab](modules/connected-devices-and-robots.md#3-robotics) or the [IoT room monitor](modules/connected-devices-and-robots.md#4-internet-of-things-iot). Skim the other roadmap. | A short demo and a note about a failure case. |
| 4 · Digital design and VLSI | Work through the first HDLBits exercises, then simulate a resettable counter in the [digital design lab](modules/circuits-and-hardware.md#5-digital-design-fpgas-and-vlsi). | A waveform showing reset, increment, and wraparound. |
| 5 · Signals and communication | Run the first two sections of the [signal labs notebook](labs/signals-comms-control.ipynb). Change the sampling rate and the communication channel noise. | An FFT plot and a table of bit error rates. |
| 6 · Explore and build | Try one short exercise in [control](modules/signals-and-systems.md#8-control-systems), [PCB design](modules/circuits-and-hardware.md#9-pcb-design), or [power electronics](modules/circuits-and-hardware.md#10-power-electronics). Spend the rest of the week on a small [capstone](capstone.md). | A demo or result plot and a short project README. |

Try every lab that interests you at your own pace. The core schedule samples the field. Going through an entire linked textbook, video series, or toolchain takes longer.

## Find your roadmap

| If you want to… | Start with |
| --- | --- |
| Understand voltage, current, filters, and sensors | [1. Circuits and analog electronics](modules/circuits-and-hardware.md#1-circuit-basics-and-analog-electronics) |
| Write code that reads sensors and controls hardware | [2. Embedded systems](modules/connected-devices-and-robots.md#2-embedded-systems) |
| Make a machine move and respond to its surroundings | [3. Robotics](modules/connected-devices-and-robots.md#3-robotics) |
| Send measurements from a device to an application | [4. Internet of Things](modules/connected-devices-and-robots.md#4-internet-of-things-iot) |
| Design digital logic, program an FPGA, or explore chip design | [5. Digital design, FPGAs, and VLSI](modules/circuits-and-hardware.md#5-digital-design-fpgas-and-vlsi) |
| Pull information out of audio or sensor data | [6. Signals and digital signal processing](modules/signals-and-systems.md#6-signals-and-digital-signal-processing-dsp) |
| Understand radios and how they send bits | [7. Communication systems and radio](modules/signals-and-systems.md#7-communication-systems-and-radio) |
| Make motors and other systems reliably follow a target | [8. Control systems](modules/signals-and-systems.md#8-control-systems) |
| Turn a schematic into a printed circuit board | [9. PCB design](modules/circuits-and-hardware.md#9-pcb-design) |
| Understand voltage conversion and power supplies | [10. Power electronics](modules/circuits-and-hardware.md#10-power-electronics) |

CircuitJS, Wokwi, and HDLBits run in a browser. Colab runs the notebook after upload and may require sign-in. Webots, KiCad, and LTspice are desktop tools. Each roadmap points to a tool and says what to measure or check so you can tell whether your first lab worked.
