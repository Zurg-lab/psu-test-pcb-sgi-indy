# psu-test-pcb-sgi-indy
PSU_test_PCB: quick test board for the Sony PSU from the Silicon Graphics Indy APS-81.


Description:
PSU_test_PCB: quick test board for the Sony PSU from the Silicon Graphics Indy APS-81.

Background:
The Silicon Graphics Indy uses a Sony switching power supply (APS-81 family). These supplies are now 30 years old, and many have failed capacitors/tansistors/resitors, burned primary sides ... etc. 
I was repairing one and wanted to test it without an Indy motherboard. Doing that with loose wires and a multimeter is slow and risky, so I made this board. 
No need to disassembly the PSU at all, just connect the cables. PSU pinouts were provided by user Elf at [https://forums.sgi.sh/](https://forums.sgi.sh/index.php?threads/indy-power-supply-information.14/).

What the board does:
Plugs straight into the PSU's output connector (U1, Molex 39301200). There are no wires to attach.
Power ON/OFF: a slide switch (SW2) turns the PSU on and off, so it starts without a motherboard.
Voltage display: four 0-30 V digital voltmeter modules show the main rails live. In my build they read 3.3 V, 5 V and two 12 V rails (+12V/-12V).
Status LEDs: four LEDs (with 120 Ω resistors) show the state of the controll buttons.
Push buttons: three buttons to test FAN/RED LED/ GREEN LED.
Test points and terminals: four test points and five output terminals, so an oscilloscope or an electronic load can be connected on each rail.
AUX connector: a 20-pin 2.54 mm header (U2).
Onboard regulators: AMS1117-3.3 and UA78L05 supply the logic part of the board for FAN test and power the voltage meters.

Design notes:
2-layer PCB, 1 oz copper, made by JLCPCB.
Designed in EasyEDA Pro.
Wide traces on the high-current rails, intended for loads.
All parts are available from LCSC. Only the voltmeter modules, buttons and slide switch are not listed with a supplier.

How to use:
Plug the PSU into the board.
Connect mains to the PSU only after checking everything is seated.
Switch the PSU on with SW2.
Read the rail voltages on the displays and check the LEDs/FAN/press buttons on PSU.
Optional: connect an electronic load to the terminals and increase the current in steps.

Status:
Built and tested on PSU. No issues.

Warning:
The PSU has dangerous mains voltage inside. Only use the board if you know how to work safely with mains.
![Board photo](3d.jpg)
![Board photo](pic.jpg)
