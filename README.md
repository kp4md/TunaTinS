# Arduino Nano Si5351 VFO Sketch TunaTinS_v2.3.2 with 10 MHz Calibration and Keyer (26 NOV 2026)

## [TunaTinS_v2.3.2](https://github.com/kp4md/TunaTinS/releases/tag/v2.3.2) is an incremental release of the Tuna Tin S VFO/Low Power (QRP) HF transmitter Arduino Nano sketch incorporating the following changes since v2.3.1:

1. **Corrects a bug** introduced in v2.3.0 that failed to apply and store the calculated ppb frequency calibration correction factor to non-volatile EEPROM memory upon exiting from the calibration routine;
2. Restores the prior frequency calibration correction factor and the OLED displays a new **"Calibration Aborted!"** message if exiting the calibration routine without storing a new value. Previously, the calibration correction factor and its EEPROM value were left at zero ppb upon exiting the calibration routine that way;
3. The OLED display explicitly shows a corresponding **"Saved Calibration!"** or a **"Saved Default Freq!"** message to confirm either of those operations;
4. The sketch is further optimized to increase the size of free SRAM and Flash memory to facilitate future development.

## Arduino IDE Compiler Report for the Arduino Nano:
Sketch uses 28238 bytes (91%) of program storage space. Maximum is 30720 bytes.
Global variables use 660 bytes (32%) of dynamic memory, leaving 1388 bytes for local variables. Maximum is 2048 bytes.

**Full Changelog: [v2.3.0...v2.3.2](https://github.com/kp4md/TunaTinS/compare/v2.3.0...v2.3.2)**

## [Download TunaTinS_v2.3.2 Arduino Nano Sketch](https://github.com/kp4md/TunaTinS/releases/tag/v2.3.2)
## [Click here for the Full User Instruction Manual in the Wiki](https://github.com/kp4md/TunaTinS/wiki)

## Required Libraries 
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) in the Arduino IDE before compiling this sketch. The Upload Procedure for the libraries and sketch is posted [in the Wiki](https://github.com/kp4md/TunaTinS/wiki/Arduino-Upload-Procedure)

## Arduino Nano sketch for for Si5351 VFO and Bob Fontana AK3Y's Tuna Tin S QRPp CW Transmitter 

This Arduino Nano Si5351 VFO code designed for the Tuna Tin S, a low power amateur radio radiotelegraphy (CW) transmitter designed by Bob Fontana, AK3Y, can also be used for a general purpose variable frequency oscillator.
The full circuit description and construction details are published in December 2020 QST Journal with an update in the September 2022 issue https://www.arrl.org/qst . 

The Tuna Tin S transmitter is comprised of two circuits: [See Hardware Diagrams](https://github.com/kp4md/TunaTinS/wiki/Hardware-Diagrams)
1. an Arduino Nano microcontroller, an EC11 (KY-040) rotary encoder with push-button, an Si5351 frequency synthesizer module, a 128x64 pixel OLED digital frequency readout; and,
2. an IRF510 MOSFET RF power amplifier with a 7 MHz Class E output filter network.  The typical power output is 0.5 watts.  A distinct output filter is required for operation on each frequency band. 
The NMØS Class E filter design tool is available at [Class E Design Spreadsheet](https://4sqrp.com/resource/classie/classie.html) or [this spreadsheet](https://docs.google.com/spreadsheets/d/1SyXx_rcVZvYHGLNGJtvW9o1FNvxYuF-3/).

## Original Arduino Nano Sketch
The original Arduino sketch code set up the Si5351 module for operation within one frequency band. 
An encoder switch allowed selection of frequency and tuning steps within that one band. 
The author's original Arduino sketch codes are accessible to ARRL members in the https://www.arrl.org/qst-in-depth archive for the December 2020 issue of the QST journal. 
This updated Arduino sketch is based on Fontana's original code with and incorporates the enhancements from previous versions.

# Arduino Nano Si5351 VFO Sketch TunaTinS_v2.3.1 with 10 MHz Calibration and Keyer (15 DEC 2025)

This updated Arduino sketch is based on Fontana's original code with the enhancements enumerated below.
The original sketch required installation of the Adafruit SSD1306 (Adafruit_SSD1306.h) and the Adafruit Si5351 (Adafruit_SI5351.h) Libraries into the Arduino IDE for compilation. 

## Required Libraries 
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) before compiling this sketch. The Upload Procedure for the libraries and sketch is posted [in the Wiki](https://github.com/kp4md/TunaTinS/wiki/Arduino-Upload-Procedure)

## TunaTinS_v2.3.1 Update Features:

**TunaTinS v2.3.1 is a significantly innovative update for Arduino Nano VFO sketches.**

Variations in the Si5351's quartz crystal tolerance can typically cause an output frequency error of up to 1 or 2 kHz at HF frequencies. Other published Arduino VFO sketches describe a frequency calibration procedure that requires measuring the difference of the Si5351 quartz crystal or output frequency and its programmed frequency and [manually calculating the correction factor](https://lloydm.net/Demos/Si5351.html); 

> **_Correction Factor (PPB) = (Measured Frequency - Programmed Frequency)/Programmed Frequency x 1,000,000,000_**

or uploading [a separate Si5351 calibration sketch](https://github.com/etherkit/Si5351Arduino/tree/master/examples/si5351_calibration) that determines the correction factor using keyboard input to tune the Si5351 until its output matches a reference frequency.  In either case, the procedure usually requires the inconvenience of loading another sketch into the Arduino IDE, manually editing the correction factor, recompiling, and uploading the VFO code into the Arduino, all of which can introduce errors.   

The better practice described here eliminates those extra tasks and increases user convenience by incorporating the frequency calibration calculations and storage into the main VFO sketch with the addition of: a few variables; several lines of code; and storing the ppb correction factor in non-volatile EEPROM memory.  The user can now calibrate the Si5351 frequency to 0.1 ppm using the rotary encoder and a receiver tuned to WWV or other accurate 10 MHz frequency standard or a frequency counter and save it to non-volatile memory with a button push. This code update is deeply optimized for memory size and execution speed and is significantly improved.

After calibration, your Si5351 VFO frequency will be accurate to within 0.1 ppm, e.g., within 1 Hz at 10 MHz, and can also serve as a secondary frequency standard over its entire 4 kHz to 255 MHz range.  Variations in ambient temperature can also cause [a frequency drift of about 1-2 Hz](https://www.qsl.net/zl1bpu/DOCS/The%20Denwood%20Matchbox%20Oven%203.pdf) at HF frequencies.

## Overview:

The Tuna Tin S v2.3.1 is a compact, Arduino-based QRP telegraphy transmitter with:
1. Si5351 frequency synthesizer.
2. OLED display (128×64, SSD1306).
3. EC11 (KY-040) rotary encoder with push-button.
4. TR switch input for transmit mode.
5. Straight key or iambic keyer adjustable from 8 wpm to 40 wpm.
6. 700 Hz sidetone available from Arduino Nano pin D9.
7. In addition to controlling the Tuna Tin S transmitter frequencies, the software allows the Si5351 to serve as a low-level signal source (VFO) continuously variable from 4 kHz through 225 MHz.
8. The software incorporates a frequency calibration mode that can achieve 0.1 ppm accuracy over that frequency range. The calibration factor is stored in non-volatile EEPROM memory.
9. Starting with version 2.3.1 the 60 meter band can be accessed as either discrete channels or the WRC-15 5351.5 - 5366.5 kHz band.
10. Each of the 15 amateur radio frequency bands defaults to its QRP CW calling frequency upon power up.
11. Each frequency band retains its last used frequency in memory while powered up.
12. The user may define and store a default startup frequency in non-volatile memory.
13. The frequency calibration factor (ppb) and the user-defined default startup frequency are stored in EEPROM memory that retains the data even when the power is off.

## Notes

1. NT7S’s Etherkit Si5351 library replaces the Adafruit Si5351 library in the original sketch.  This Etherkit Si5351 library automates the PLL setup and offers continuous RF spectrum coverage from 4 kHz through 225 MHz.
2. The Si5351 synthesizer covers all 15 amateur radio frequency bands with presets for QRP calling frequencies from 137 kHz (2200m) through 222 MHz (1.25m).  
3. The encoder serves multiple functions:  **Rotation** → adjusts a frequency digit or step size.  **A quick tap (<0.5s)** → alternates the encoder between digit select and digit adjust modes.  **A medium press (0.5-1.5s)** → toggles between straight key and iambic keyer modes.  **Press, hold and rotate** → adjusts Keyer speed between 8 and 40 words per minute (only in Iambic Keyer Mode).  **A long press (1.5-3s)** → toggles between normal operating mode and calibration mode.  **A very long press (>3s)** → saves the displayed frequency as a new user-defined startup frequency (in normal mode) or saves the displayed ppb crystal correction factor (in calibration node) into non-volatile EEPROM.
4. The tuning steps are now: Band change, 1 MHz, 100 kHz, 10 kHz, 1 kHz, 100 Hz, 10 Hz and 1 Hz, in either direction.  The 60m band tuning steps through the USA's five discrete 5 MHz channels.
5. The integrated frequency calibration function permits setting the crystal correction factor to 0.1 ppm and saves it into non-volatile EEPROM.

# v2.3.1 Normal Frequency Digit Adjust Encoder Mode Display
![IMG_6380](https://github.com/kp4md/TunaTinS/blob/main/IMG_6420.JPG)

# v2.3.1 60m Channel Mode Display
![IMG_6381](https://github.com/kp4md/TunaTinS/blob/main/IMG_6417.JPG)

# v2.3.0 Calibration Mode Display
![IMG_6385](https://github.com/user-attachments/assets/850a116f-f182-494f-a300-6aad101853b3)

## Video Demonstration of Arduino Nano Sketch v2.3.0
[![Tuna Tin S Arduino Sketch v2.3.0 Demo](https://img.youtube.com/vi/lrAfUIrIkaY/0.jpg)](https://www.youtube.com/watch?v=lrAfUIrIkaY)

Please contact our team via https://groups.io/g/DIYRadio or mailto://contact@n6na.org if you wish to:
1. Report a bug
2. Discuss the current state of the code
3. Submit a fix
4. Propose new features

Thank you!
