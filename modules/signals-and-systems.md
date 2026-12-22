# Signals, communication, and control

[Back to the course](../README.md) · [Choose a capstone](../capstone.md)

## 6. Signals and digital signal processing (DSP)

**Roadmap**

1. Describe a waveform by its amplitude, frequency, and phase. Plot a sine wave in Python.
2. Sample the waveform. Change the sample rate and observe how high-frequency content can appear at a lower frequency through aliasing.
3. Use a fast Fourier transform (FFT) to look at frequency content. Build a moving-average filter and compare the before and after plots.
4. Study convolution and frequency response. Then try windowing or filtering a short audio recording.

| Resource | Start with |
| --- | --- |
| Learn | [Think DSP](https://greenteapress.com/wp/think-dsp/) · Start with sounds, spectra, and sampling. [MIT Signals and Systems](https://ocw.mit.edu/courses/res-6-007-signals-and-systems-spring-2011/) develops the math. |
| YouTube | [3Blue1Brown](https://www.youtube.com/@3blue1brown) · Start with the [Fourier transform visual introduction](https://www.youtube.com/watch?v=spUNpyF58BY). |
| Projects | [Think DSP on GitHub](https://github.com/AllenDowney/ThinkDSP) · Adapt one of the notebooks to a short recording or synthetic signal. |
| Simulate | [Course notebook](../labs/signals-comms-control.ipynb) · Download it and upload it to [Colab](https://colab.research.google.com/) or open it locally in Jupyter with NumPy and Matplotlib. |

**First lab · Find the missing tone (30–45 min).** Run the sampling section of the notebook. With a sample rate of 1,000 Hz, find peaks at 50 Hz and 180 Hz. At 250 Hz, locate the 180 Hz tone's alias at 70 Hz. Explain why the 50 Hz peak stays put and verify one more sample rate of your choice.

**Try next.** Add high-frequency noise, filter it with a moving average, and compare the peak heights before and after.

## 7. Communication systems and radio

**Roadmap**

1. Follow the signal from source to transmitter, channel, and receiver. Learn how noise affects the receiver's decisions.
2. Compare amplitude, frequency, and phase modulation. Start with binary phase-shift keying (BPSK), using two symbol values to carry bits in a baseband model.
3. Add noise, decide which symbol was sent, and measure bit error rate (BER). Then move to quadrature phase-shift keying (QPSK) and read a constellation plot.
4. Explore bandwidth, sampling, antennas and link budgets, then synchronization or software-defined radio (SDR). Start with synthetic or recorded samples while you learn the toolchain.

| Resource | Start with |
| --- | --- |
| Learn | [PySDR](https://pysdr.org/) · Read the digital modulation chapter and try its BPSK and QPSK examples. |
| YouTube | [Iain Explains](https://www.youtube.com/@iain_explains) · Search within the channel for constellation diagrams, BPSK, and QPSK. |
| Projects | [GNU Radio constellation encoder and decoder](https://github.com/gnuradio/gnuradio/blob/main/gr-digital/examples/demod/constellation_encode_decode.grc) · Open the example flowgraph in GNU Radio Companion and trace how symbols are encoded and decoded. |
| Simulate | [Course notebook](../labs/signals-comms-control.ipynb) for a browser lab via Colab. [GNU Radio](https://www.gnuradio.org/) for a desktop flowgraph with a simulated source and channel. |

**First lab · Send bits through noise (30–45 min).** Run the BPSK section. At zero channel noise, confirm that all 10,000 bits arrive correctly. Increase the noise and make a three-row table of noise settings and observed BER. Inspect a plot of received symbol values and explain why crossing zero leads to a bit error.

**Try next.** Replace the two real-valued symbols with four complex-valued QPSK symbols. Plot the four clusters before and after adding noise.

## 8. Control systems

**Roadmap**

1. Compare open-loop and closed-loop behavior for motor speed or temperature. Draw the setpoint, controller, plant, sensor, and feedback path.
2. Simulate a step response and measure rise time, steady-state error, and overshoot where present.
3. Add proportional control and see what changes. Add integral action to remove steady-state error for a constant setpoint in a stable loop.
4. Learn what derivative action contributes and what measurement noise does to it. Then explore stability, actuator saturation, and tuning with a more realistic plant model.

| Resource | Start with |
| --- | --- |
| Learn | [Python Control Systems Library examples](https://python-control.readthedocs.io/en/latest/examples.html) · Compare step responses before exploring more advanced feedback design. |
| YouTube | [Brian Douglas](https://www.youtube.com/@BrianBDouglas) · Start with feedback and PID control. |
| Projects | [Python Control Systems Library on GitHub](https://github.com/python-control/python-control) · Browse the `examples` folder and adapt a model to a motor, heater, or camera mount. |
| Simulate | [Course notebook](../labs/signals-comms-control.ipynb) · Run the first-order motor model in Colab or Jupyter. |

**First lab · Hold a target speed (30–45 min).** Run the motor-speed section. Compare proportional (P) control with proportional-integral (PI) control for a target speed of 1 in normalized units. Both traces face a load step halfway through the test. Record how far each controller is below the target at the end and how long the PI controller takes to recover after the load change.

**Try next.** Increase the integral gain and check whether it reduces recovery time, produces overshoot, or both.
