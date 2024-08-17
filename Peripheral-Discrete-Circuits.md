## Variable Voltage 3-Stage Charge Pump

An example of a circuit that generates a high voltage for HV control. The generated voltage is output to HVOUT.

This example uses the TCA0 PWM output and AC0 analog comparator built into the AVR MCU.

<img width="900" src="https://github.com/user-attachments/assets/95f4026e-40d0-44b9-811f-0284e022e6b0">

This circuit uses three control pins on the AVR MCU:

- HVCP: Wave-Out output of the TCA0 peripheral providing a 2MHz to 5MHz PWM signal.
- HVFB: Positive input of the AC0 peripheral that is compared with the internally generated voltage DACREF.
- HVSW: Output signal of the AC0 peripheral that turns the HVOUT output on/off.

The net number of components planned in this diagram is 8, because a 3-element encapsulated BAT54TW is used for the Schottky barrier diode, and a 2-element encapsulated BSS84DWQ is used for the Pch-MOSFET.

Use a 100nF ceramic capacitor of 16V grade.

The resistors used for the feedback should be 0.1% or 1% grade, otherwise the desired voltage will not be obtained consistently.

The BSS84 is rated for 20V and cannot be replaced by the IRLML6402 or any other device rated for 12V.

At first glance, the Pch-MOSFET on the right side may seem unnecessary. It is there to keep HVOUT in Hi-Z state when the circuit is off. Otherwise, the voltage divider resistor will act as a pull-down and discharge HVOUT, which will defeat the purpose of HV control.

The OUT drive delay time for the AC0 peripheral is expected to be 4 clocks. Therefore, the PWM frequency for the TCA0 peripheral will also be 4 clock periods. If you are running your MCU at 20MHz, you can make it 5MHz. A 100nF ceramic capacitor should be able to saturate at this frequency. The output current needed for HV control is less than 1mA, so it does not need to be any larger.

After setting the DACREF and starting the circuit, you can check if the desired voltage has been reached by checking the CMPIF bit in AC0_STATUS.

This circuit can select two states for HVOUT when TCA0_WO and AC0 are stopped.

- When HVSW is kept LOW and HVCP is kept HIGH, HVOUT is discharged.
- If HVSW is held HIGH, HVOUT goes to Hi-Z after discharging.
