NAME:JAGADISH V,
REG NO:212225060094

# Design-and-Implementation-of-an-Automatic-Street-Lighting-System-Using-STM32

## Aim

To design and implement an **Automatic Street Lighting System using STM32 Nucleo-L031K6** that senses the surrounding light intensity and automatically switches the streetlight **ON during dark conditions** and **OFF during bright conditions**.

---

## Components Required

- STM32 Nucleo-L031K6
- Potentiometer to simulate an LDR/light sensor
- LED to represent the streetlight
- 220 Ω resistor
- Wokwi Simulator
- Connecting wires
- Serial Monitor

---

## Algorithm

1. Start the program.
2. Initialize the STM32 HAL library.
3. Configure the system clock.
4. Configure **PA0** as an analog input.
5. Configure **PB3** as a digital output.
6. Initialize the ADC peripheral.
7. Initialize USART2 for serial communication.
8. Read the analog value from the light sensor.
9. Convert the ADC value into a darkness percentage.
10. Compare the ADC value with the predefined threshold values.
11. If the ADC value is **2800 or greater**, switch the streetlight **ON**.
12. If the ADC value is **2200 or lower**, switch the streetlight **OFF**.
13. If the ADC value is between **2201 and 2799**, maintain the previous streetlight state.
14. Display the ADC value, darkness percentage, and streetlight status on the Serial Monitor.
15. Wait for one second.
16. Repeat the process continuously.


---

## Circuit Diagram

~~~text
             Potentiometer
            (LDR Simulation)

          +---------------+
3.3V -----| VCC           |
GND  -----| GND           |
          | SIG           |
          +------+--------+
                 |
                 |
                PA0
                 |
                 v
       +-------------------------+
       | STM32 Nucleo-L031K6     |
       |                         |
       | PA0  -> ADC Input       |
       |                         |
       | PB3  -> LED Output      |
       |                         |
       | PA2  -> USART2 TX       |
       | PA15 -> USART2 RX       |
       +-----------+-------------+
                   |
                  PB3
                   |
                 220 Ω
                   |
                   v
                  LED
                   |
                  GND

       STM32 USART2
             |
             v
      Wokwi Serial Monitor
---



##OUTPUT
<img width="960" height="1280" alt="WhatsApp Image 2026-12-04 at 9 52 48 AM" src="https://github.com/user-attachments/assets/869ef3ff-b43a-473b-9ef5-71529c714ead" />


## Result

Thus, the **Automatic Street Lighting System using STM32 Nucleo-L031K6** was designed and implemented successfully. The streetlight automatically switches **ON during dark conditions** and **OFF during bright conditions** based on the simulated light-sensor input.
