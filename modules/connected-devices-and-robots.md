# Embedded systems, robotics, and IoT

[Back to the course](../README.md) · [Choose a capstone](../capstone.md)

## 2. Embedded systems

**Roadmap**

1. Start with an Arduino Uno sketch. Learn `setup()`, `loop()`, and how digital pins read or set a logic level.
2. Read a button and a potentiometer. Use an analog-to-digital converter (ADC) for the potentiometer and pulse-width modulation (PWM) to dim an LED.
3. Replace blocking delays with `millis()`. Use the serial monitor to observe state changes and debug them.
4. Add an I²C sensor or display. Compare I²C with SPI and UART, then try interrupts after you can explain how polling works.

| Resource | Start with |
| --- | --- |
| Learn | [Arduino built-in examples](https://docs.arduino.cc/built-in-examples/) · Blink, InputPullupSerial, Debounce, and Blink Without Delay. |
| YouTube | [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop) · Search within the channel for Arduino timers and I²C. |
| Projects | [Arduino Project Hub](https://projecthub.arduino.cc/) · Look for a timer, plant monitor, or mini weather station. |
| Simulate | [Wokwi Arduino Uno](https://wokwi.com/projects/new/arduino-uno) · Browser, with an onboard LED and serial monitor. |

**First lab · Button-controlled LED (45–60 min).** Wire a simulated button between pin 2 and ground and configure `INPUT_PULLUP`. Pressed reads `LOW`. Adapt the Debounce example to toggle `LED_BUILTIN` only on a stable transition to `LOW`. Test a normal tap, a long press, and two taps separated by more than the debounce interval. Each press should toggle the LED once. Log observed transitions over serial.

**Try next.** Replace the button with a light sensor and use two thresholds so the light doesn't flicker when the reading hovers near the cutoff.

## 3. Robotics

**Roadmap**

1. Learn what motor drivers, wheel encoders, and distance sensors do. Start with a two-wheel differential-drive robot.
2. Map wheel speeds to motion. Equal speeds drive straight and a speed difference turns the robot.
3. Use sensor feedback to avoid an obstacle. Separate forward, turning, and stop behavior in a small state machine.
4. Explore odometry and proportional control. Once that works, use Robot Operating System 2 (ROS 2) topics to pass sensor readings and velocity commands between programs.

| Resource | Start with |
| --- | --- |
| Learn | [Articulated Robotics](https://articulatedrobotics.xyz/) for mobile robot tutorials. [Modern Robotics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) for kinematics once you're comfortable with vectors. |
| YouTube | [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics) · Start with the mobile robot series. |
| Projects | [Webots on GitHub](https://github.com/cyberbotics/webots) · Browse `projects` for sample worlds and robot controllers. |
| Simulate | [Webots first simulation tutorial](https://github.com/cyberbotics/webots/blob/master/docs/guide/tutorial-1-your-first-simulation-in-webots.md) · Install Webots and work through the tutorials up to [More about Controllers](https://github.com/cyberbotics/webots/blob/master/docs/guide/tutorial-4-more-about-controllers.md). |

**First lab · Obstacle avoidance (60–90 min after setup).** Follow the e-puck controller examples in Webots. Drive forward while the front sensors read clear. When they detect an obstacle, turn away until the path clears. Run the same controller from two starting poses. Save a clip that shows the robot avoid the obstacle in both runs. Try a corner next and record whether it gets stuck.

**Try next.** Add a rule that stops the wheels if sensor readings are unavailable.

## 4. Internet of Things (IoT)

**Roadmap**

1. Read temperature and humidity from a simulated ESP32 sensor. Print a timestamp and check the values locally first.
2. Learn Wi-Fi basics and the MQTT publish/subscribe model. Practice sending a sample reading from a publisher to a subscriber through a broker.
3. Deliver readings to a subscriber or a small Node-RED flow. Include units in the payload and show stale readings as stale.
4. Test reconnects and timeouts. For a deployed device, use authentication and TLS and keep credentials out of source control.

| Resource | Start with |
| --- | --- |
| Learn | [HiveMQ MQTT Essentials](https://www.hivemq.com/mqtt/) · Focus on the broker, topics, publish/subscribe, and quality of service. |
| YouTube | [Andreas Spiess](https://www.youtube.com/channel/UCu7_D0o48KbfhpEohoP7YSQ) · Look for ESP32 and MQTT walkthroughs. |
| Projects | [Random Nerd Tutorials ESP32 projects](https://randomnerdtutorials.com/projects-esp32/) and the [Node-RED Flow Library](https://flows.nodered.org/) · Look for environmental monitors and dashboards. |
| Simulate | [ESP32 and DHT22 starter](https://wokwi.com/projects/322410731508073042) and the [Wokwi ESP32 guide](https://docs.wokwi.com/guides/esp32) · Start with serial output, then try simulated Wi-Fi for MQTT. |

**First lab · Room telemetry (45–90 min).** Open the ESP32 starter. Change the simulated temperature and verify that the next serial reading follows it. Format one reading as JSON, such as `{"temperature_c": 24.5, "humidity_pct": 50}`. To practice MQTT without firmware changes, open the [HiveMQ browser client](https://www.hivemq.com/demos/websocket-client/) in two tabs. Subscribe in one tab and publish the sample JSON from the other on a shared topic unique to your lab. The [public test broker](https://www.hivemq.com/mqtt/public-mqtt-broker/) is shared with other users, so use synthetic readings. Then use the ESP32 as the publisher and check that readings arrive in the subscriber.

**Try next.** Plot the last 20 readings, then unplug the simulated data source and document how long it takes for the display to show a stale reading.
