# Password Manager embedded device based on STM32


## A fully functional project for showing how to create a password manager using the Blue Pill 

This project is an example that was build along with a short video showing how to create a 
custom password manager usb device in embedded C. Every part of this project covers the 
building process and shows how to do the following:

* Solder the Blue Pill board
* Setup the hardware circuitry
* Connect the ST-Link programmer
* Create a project on STM32CubeIDE
* Configure the STM32 as HID class device
* Wrtie USB/HID descriptors for a keyboard 
* Design a password manager application in embedded C

## Watch the whole video
<a href="https://drive.google.com/file/d/1cpBd7ajFFVRGUEs2ryNLiwliv_CihefO/view?usp=sharing" target="_blank">
  <img src="https://drive.google.com/thumbnail?id=1M2OeHo-BPBXBZYD1fLLosnjxwRKX-NwY&sz=w800" 
    alt="Watch the video" border="10" />
</a>

## Motivation:
It is struggling to remember every single password wherever you go. This device stores 
all your passwords within a single unit. It is portable and convenient providing the following features:

* Stores up to 4 passwords at a time.
* Low power consumption.
* Cross platform compatible (Win, Linux, and MacOS).
* Easily recognized by various software.

## Tools:

### Software:
* STM32CubeIDE
### Hardware:
* Soldering Iron
* Soldering Wire
* Soldering flux
* Soldering stand
* Micro-USB cable
* ST-Link Programmer

## Components:
* 1x STM32 Blue Pill board
* 2x Male pin headers
* 4x Big push buttons
* 4x Big push buttons’ caps
* 1x Long breadboard
* 9x Jumper wires male-to-male
* 4x Jumper wires female-to-female

## Methodology:

### Solder the Blue Pill
1. Fix the Blue Pill board to the soldering stand with proper orientation.
2. Put the pin header on the bottom side of the Blue Pill for soldering.
3. Turn on the soldering iron and set temperature to 350°C.
4. Put the tip of the soldering iron in the flux for a few seconds
5. Touch the soldering wire with the tip of the soldering iron until make a small blob.
6. Put the tip of the soldering iron on the end of the pin header and add soldering wire as you go.
7. After soldering both ends of the pin header, solder the rest of the pins
8. Repeat the same steps from step (2) for the other pin header

### Build up the circuit
1. Put the Blue Pill and the buttons on the breadboard.
2. Connect the GND pin of the Blue Pill to the blue rail on the breadboard using the jumper wires.
3. Connect one side of each button to the blue rail using jumper wires.
4. Connect the other side of the button to a separate pin on the Blue Pill—I use pins PA0, PA1, PA2, and PA3.
5. Finally, put the caps on top of the buttons.

### Connect the programmer
1. Use the female-to-female jumper wires to connect the SW pins of the Blue Pill to those of the ST-Link programmer.
2. Connect the GND, SWIO, SWCLK, and 3.3V pins of the Blue Pill to their corresponding pins on the ST-Link programmer.
3. Plug the micro-USB cable into the Blue Pill and your PC.

### Setup the project
1. Open STM32CubeIDE
2. If it is the first time to use STM32CubeIDE click Browse and choose a folder to place your workspace.
3. After choosing a workspace click Launch.
4. From the File menu choose File-->New-->STM32 project.
5. Inspect the number written on the STM32 chip that is mounted on the Blue Pill board.
6. Write that number in the Commercial Part Number field and choose the specified chip from the MCU list then click Next.
7. Enter a project name then click Finish.

### Configure the HID device
1. From the Project Explorer click Your_Project_Name-->Your_Project_Name.ioc, the Pin & Configuration will open.
2. From System Core-->RCC set High Speed Clock(HSE) to Crystal/Ceramic Resonator
3. From System Core-->SYS set Debug to Serial Wire
4. From Connectivity-->USB check Device(FS) check box.
5. From Middleware and Software Packs-->USB_DEVICE set Class For FS IP to Human Interface Device Class (HID)
6. Open the Clock Configuration tab and click Resolve Clock Issues.
7. After finishing all configurations press Ctrl+S to save current configurations and click Yes to generate code.


### Modify the HID descriptor
1. From the Project Explorer open  Your_Project_Name-->Your_Project_Name.ioc
2. 
