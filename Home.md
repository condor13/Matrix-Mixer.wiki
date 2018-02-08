Welcome to the Matrix-Mixer wiki!
Matrix mixer is a device that routes multiple input audio signals to multiple outputs. It employs level controls to determine how much of each input is going to each output. The number of individual controls is the number of inputs 
witch is six multiplied by the number of outputs witch is six so (complex math) 36 controls.
It outputs mono, converts synth level signals to pro line level (+4dBu).
LED`s for input clipping.

![](https://raw.githubusercontent.com/condor13/Matrix-Mixer/master/PCB-MATRIX%20MIXER/GRB.png_Combined_Top.png)
![](https://raw.githubusercontent.com/condor13/Matrix-Mixer/master/PCB-MATRIX%20MIXER/GRB.png_Combined_Bottom.png)

        – Current needs: +12V: N/A mA, -12V: N/A mA
        – Width: - HP
        – Depth: - mm (inc power connector)
        – MDF wood, BLACK

BOM

**Resistors:**
# `R1-R6---------------------------------------------------2k2`
`R7,R9-45, R48, R52, R55, R58----------------------------5.6k`
`R8, R46, R47,R49 R50 R51 R53 R54 R56 R57 R59 R60--------47k`

**Caps:**
C1, C2--------------------------------------------------22u
C9 – C14, C21 – C26-------------------------------------100n
C15 – C20, C33 – C38------------------------------------10u
C27 – C32-----------------------------------------------18p

**IC`s:**
IC4 - IC6 ----------------------------------------------TL 072 
Q1-Q6---------------------------------------------------MBT3904

**Diodes:**
D1, D2--------------------------------------------------1N5819HW

**Hardware:**
VR1 – VR36----------------------------------------------10kB Vertical POTS
Thonkicon Jacks
5x2 Power connector
