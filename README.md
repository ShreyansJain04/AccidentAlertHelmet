# Accident alert helmet

A helmet that raises the alarm when its rider falls. An Arduino reads an **MPU-6050** accelerometer/gyroscope over I²C, integrates pitch and roll, and sounds a buzzer when the combined tilt goes past **75°**. A piezo sensor on an analog pin adds a second, impact-based trigger, so a hard knock sets it off even without a large tilt.

| File | |
|---|---|
| [`FallAlertHelmet.ino`](FallAlertHelmet.ino) | Arduino sketch: sensor reading, tilt estimation, thresholds and buzzer |
| [`Accident_alert.pptx`](Accident_alert.pptx) | Presentation explaining the design |

**Hardware:** Arduino (Uno or similar), MPU-6050, piezo sensor on `A0`, buzzer. Tune `buzzerThreshold` in the sketch to change the tilt trigger.

---

<sub>More projects at <a href="https://shreyansjain04.github.io">shreyansjain04.github.io</a>.</sub>
