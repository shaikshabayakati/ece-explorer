# Build a small capstone

[Back to the course](README.md)

Pick one project. Budget about three hours in Week 6 by starting from a lab you've already run. Use a screenshot, short recording, simulation link, or notebook plot to show a working result.

| Pick | Build | Show that it works |
| --- | --- | --- |
| Connected room monitor | An ESP32 reads a simulated DHT22 sensor and sends JSON readings to a subscriber over MQTT. | Compare two simulated inputs with the values the subscriber receives. Stop the publisher and show how the subscriber flags stale data. |
| Obstacle-avoiding rover | A Webots rover moves forward, turns away from obstacles, and stops when it can't find a clear path. | Run two different obstacle layouts. Save the controller and show its behavior in both layouts. |
| Digital interval timer | A Verilog counter advances only when enabled and raises a one-clock pulse every `N` enabled cycles. | Test reset, an enable pause, two intervals, and pulse width. Use `N = 4` in the testbench so the waveform is easy to read. |
| A link through noise | A notebook sends a known bit sequence with BPSK and estimates BER under three noise settings. | Recover every bit with noise disabled. Plot the BER at two nonzero settings and explain the observed trend. |
| An LED breakout board | A KiCad project routes a powered LED plus its resistor and a two-pin connector. | Inspect polarity, record ERC and DRC results, and include the board preview and Gerbers. |

## Document your result

- **Goal** — Describe in one sentence what the design should do.
- **Design** — Draw or describe the signal path, components, and assumptions.
- **Run** — Give the simulator, project file or link, and the steps another learner needs to repeat the run.
- **Results** — Include one normal case, one edge or failure case, and the expected and observed result for each.
- **Next iteration** — Name one improvement and explain what you would measure to check it.
