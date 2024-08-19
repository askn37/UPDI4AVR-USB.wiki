## Variable Voltage 3-Stage Charge Pump

An example of a circuit that generates a high voltage for HV control. The generated voltage is output to HVOUT.

This example uses the TCA0 PWM output and AC0 analog comparator built into the AVR MCU.

<img width="900" src="https://github.com/user-attachments/assets/5d9b1202-701f-47db-b64c-713a82e3d2b3">


This circuit uses three control pins on the AVR MCU:

- HVCP: Wave-Out output of the TCA0 peripheral providing a 2MHz to 5MHz PWM signal.
- HVFB: Positive input of the AC0 peripheral that is compared with the internally generated voltage DACREF.
- HVSW: Output signal of the AC0 peripheral that turns the HVOUT output on/off.

The net number of components planned in this diagram is 10, because a 3-element encapsulated BAT54TW is used for the Schottky barrier diode, and a 2-element encapsulated BSS84DWQ is used for the Pch-MOSFET.

Use a 100nF ceramic capacitor of 16V grade.

The resistors used for the feedback should be 0.1% or 1% grade, otherwise the desired voltage will not be obtained consistently.

The BSS84 is rated for 20V and cannot be replaced by the IRLML6402 or any other device rated for 12V.

At first glance, the Pch-MOSFET on the right side may seem unnecessary. It is there to keep HVOUT in Hi-Z state when the circuit is off. Otherwise, the voltage divider resistor will act as a pull-down and discharge HVOUT, which will defeat the purpose of HV control.

The OUT drive delay time for the AC0 peripheral is expected to be 4 clocks. Therefore, the PWM frequency for the TCA0 peripheral will also be 4 clock periods. If you are running your MCU at 20MHz, you can make it 5MHz. A 100nF ceramic capacitor should be able to saturate at this frequency. The output current needed for HV control is less than 1mA, so it does not need to be any larger.

After setting the DACREF and starting the circuit, you can check if the desired voltage has been reached by checking the CMPIF bit in AC0_STATUS.

This circuit can select two states for HVOUT when TCA0_WO and AC0 are stopped.

- When HVSW is kept HIGH and HVCP is kept HIGH, HVOUT is discharged.
- If HVSW is held LOW, HVOUT goes to Hi-Z after discharging.

> [!NOTE]
> The one NOT gate used cannot be of Schmitt trigger type, i.e. 74LVC1G04 cannot be replaced by 74LVC1G57. However, if you have extra GPIOs, you can increase the number of HVCPs to two, make one of them an inverted output, and remove the NOT element.

## HV-Control

In this circuit, only TDAT or TRST can have high voltage applied. When not in use, HVOUT should be Hi-Z.

<img width="800" src="https://github.com/user-attachments/assets/44073bf5-a706-419a-906a-b3803c916b98">

Both TDAT and TRST, which connect the MCU to the ICSP connector, are open-drain circuits, but TDAT must be able to communicate bidirectionally at least at 225kHz. The requirements for TRST are lower, but the circuit design is the same.

If the MCU has enough GPIO to split the HVSL control into two, the logic on the right is not required. It can drive the BSS138 directly separately.

Otherwise, control the HV voltage application by logic synthesis with HVSW. The 74LVC1G57 can be replaced with a single AND, and the 74LVC1G58 with NOT+AND.

Using a high-voltage IC reduces the number of parts, but since TDAT is open-drain bidirectional, an analog switch IC is required. However, due to its high on-resistance, it is not as fast as a discrete configuration.

To alleviate this difficulty, the MCU can provide an XDIR signal that works in conjunction with TDAT to switch a pair of 3-state buffer drivers similar to RS485. If the XDIR signal is available, the TDAT can be changed to 2-wire push-pull like a normal UART, allowing speeds of 2MHz or higher. dWire and OCD are only practical if such circuitry is actually available.

## V-Target Switch

A target power switch is useful to ensure reliable Power-On-Reset before and after HV control and when manipulating a locked device.

<img width="400" src="https://github.com/user-attachments/assets/7bf233e1-713f-46f2-bd29-62e8601baa62">

When this circuit holds the HVPW signal LOW, it stops powering the target device and uses a discharge circuit to quickly bring the voltage down to near GND.

Another role is that when a negative voltage is applied to the VTG, the high-side switch presents a high resistance and reduces the short-circuit current.

> [!NOTE]
> 74LVC1G04 can be replaced with 74LVC1G57. For low volume production, a smaller variety of parts is cheaper than fewer parts. Before that, if you invert the output logic of the HVPW, you can reduce the number of components.

## VBUS-Detect

There are a few things to consider when detecting if power is being provided by the USB cable:

- When running under self-power, such as while debugging firmware.
- To allow enough time for the USB circuitry to reset in the event of a brief brownout, such as a momentary power outage.

<img width="450" src="https://github.com/user-attachments/assets/e4b8f25b-4cb0-4499-980a-2a7bc6da578c">

When operating under self-power, it must be able to block reverse current from VOUT to VBUS. To do this, it is best to use a 1A class ideal diode element. It is better than other circuits because it does not have a body diode like a MOSFET and has a small voltage drop under normal conditions.

A reset IC is used to obtain a sufficient delay time until the VBUS voltage rises. There are countless combinations of preset monitoring voltages and off-delay times, so the part number to be used must be carefully selected. However, since the purpose can be achieved with one chip, it is superior in many ways to the 555 or the combination of a comparator and a capacitor charge/discharge circuit.

> [!NOTE]
> Typically, nRESET on AVR MCUs does not require a reset IC, enabling BOD can address this issue, and in the AVR-DU family, nRESET is under HV control, so connecting any external components other than a physical switch should be avoided.