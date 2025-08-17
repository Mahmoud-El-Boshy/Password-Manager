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
1. From the Project Explorer click Your_Project_Name > Your_Project_Name.ioc, the Pin & Configuration will open.
2. From System Core --> RCC set High Speed Clock(HSE) to Crystal/Ceramic Resonator
3. From System Core --> SYS set Debug to Serial Wire
4. From Connectivity --> USB check Device(FS) check box.
5. From Middleware and Software Packs --> USB_DEVICE set Class For FS IP to Human Interface Device Class (HID)
6. Open the Clock Configuration tab and click Resolve Clock Issues.
7. After finishing all configurations press Ctrl+S to save current configurations and click Yes to generate code.


### Modify the HID descriptor
1. From the Project Explorer go to the location: Your_Project_Name > Middlewares > ST > STM32_USB_Device_Library > Class > HID > Src > usbd_hid.c
2. Open the file and find the array of "USB HID device FS Configuration Descriptor", in that you will find one parameter that is nInterfaceProtocol
3. Default value of the parameter is 0x02 which is for mouse, you have to replace it with 0x01 for keyboard.
4. Find the array HID_MOUSE_ReportDesc. This array contains the descriptor for a mouse, therefore we have to change its value with a Keyboard Report Descriptor as shown below.

        {
          0x05, 0x01,                    // USAGE_PAGE (Generic Desktop)
          0x09, 0x06,                    // USAGE (Keyboard)
          0xa1, 0x01,                    // COLLECTION (Application)
          0x05, 0x07,                    //   USAGE_PAGE (Keyboard)
          0x19, 0xe0,                    //   USAGE_MINIMUM (Keyboard LeftControl)
          0x29, 0xe7,                    //   USAGE_MAXIMUM (Keyboard Right GUI)
          0x15, 0x00,                    //   LOGICAL_MINIMUM (0)
          0x25, 0x01,                    //   LOGICAL_MAXIMUM (1)
          0x75, 0x01,                    //   REPORT_SIZE (1)
          0x95, 0x08,                    //   REPORT_COUNT (8)
          0x81, 0x02,                    //   INPUT (Data,Var,Abs)
          0x95, 0x01,                    //   REPORT_COUNT (1)
          0x75, 0x08,                    //   REPORT_SIZE (8)
          0x81, 0x03,                    //   INPUT (Cnst,Var,Abs)
          0x95, 0x05,                    //   REPORT_COUNT (5)
          0x75, 0x01,                    //   REPORT_SIZE (1)
          0x05, 0x08,                    //   USAGE_PAGE (LEDs)
          0x19, 0x01,                    //   USAGE_MINIMUM (Num Lock)
          0x29, 0x05,                    //   USAGE_MAXIMUM (Kana)
          0x91, 0x02,                    //   OUTPUT (Data,Var,Abs)
          0x95, 0x01,                    //   REPORT_COUNT (1)
          0x75, 0x03,                    //   REPORT_SIZE (3)
          0x91, 0x03,                    //   OUTPUT (Cnst,Var,Abs)
          0x95, 0x06,                    //   REPORT_COUNT (6)
          0x75, 0x08,                    //   REPORT_SIZE (8)
          0x15, 0x00,                    //   LOGICAL_MINIMUM (0)
          0x25, 0x65,                    //   LOGICAL_MAXIMUM (101)
          0x05, 0x07,                    //   USAGE_PAGE (Keyboard)
          0x19, 0x00,                    //   USAGE_MINIMUM (Reserved (no event indicated))
          0x29, 0x65,                    //   USAGE_MAXIMUM (Keyboard Application)
          0x81, 0x00,                    //   INPUT (Data,Ary,Abs)
          0xc0                           // END_COLLECTION
        };
5. From the Project Explorer go to the location: Your_Project_Name > Middlewares > ST > STM32_USB_Device_Library > Class > HID > Inc > usbd_hid.h
6. Find HID_MOUSE_REPORT_DESC_SIZE. It will be 74U. Change it to 63U

        #define HID_MOUSE_REPORT_DESC_SIZE    74U

### The application
1. Go to the location: Your_Project_Name > Core > Inc
2. Download and add the file usb_hid_keys.h
3. Go to the location: Your_Project_Name > Core > Src
4. Open the main.c file
5. Add the following includes at the top of the file
   
        #include "usbd_hid.h"
        #include "usb_hid_keys.h"
6. Add the pin definitions for the buttons (Hint: You can change those definitions if you have connected the buttons to different pins)

        #define BUTTON_PORT		GPIOA
        #define BUTTON_0_PIN	GPIO_PIN_0
        #define BUTTON_1_PIN	GPIO_PIN_1
        #define BUTTON_2_PIN	GPIO_PIN_2
        #define BUTTON_3_PIN	GPIO_PIN_3
7. Add the code custom variables I have made for the project

        extern USBD_HandleTypeDef hUsbDeviceFS;

        typedef struct
        {
        	uint8_t MODIFIER;
        	uint8_t RESERVED;
        	uint8_t KEYCODE1;
        	uint8_t KEYCODE2;
        	uint8_t KEYCODE3;
        	uint8_t KEYCODE4;
        	uint8_t KEYCODE5;
        	uint8_t KEYCODE6;
        }subKeyBoard;
        
        subKeyBoard keyBoardHIDsub = {0,0,0,0,0,0,0,0};
8. Add the custom functions in the main.c
Function to initialize the buttons

        void HAL_BUTTON_Init()
        {
        	GPIO_InitTypeDef GPIO_InitStruct = {0};
        
        	GPIO_InitStruct.Pin = BUTTON_0_PIN | BUTTON_1_PIN | BUTTON_2_PIN | BUTTON_3_PIN;
        	GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
        	GPIO_InitStruct.Pull = GPIO_PULLUP;
        
        	HAL_GPIO_Init(BUTTON_PORT, &GPIO_InitStruct);
        }
Function to check wheither the a button is pressed (button is the index of the button)

        uint8_t HAL_BUTTON_IsPressed(uint8_t button)
        {
        	uint8_t returnValue = 0;
        	switch (button)
        	{
        	case 0:
        		returnValue = (HAL_GPIO_ReadPin(BUTTON_PORT, BUTTON_0_PIN) == GPIO_PIN_RESET);
        		break;
        
        	case 1:
        		returnValue = (HAL_GPIO_ReadPin(BUTTON_PORT, BUTTON_1_PIN) == GPIO_PIN_RESET);
        		break;
        
        	case 2:
        		returnValue = (HAL_GPIO_ReadPin(BUTTON_PORT, BUTTON_2_PIN) == GPIO_PIN_RESET);
        		break;
        
        	case 3:
        		returnValue = (HAL_GPIO_ReadPin(BUTTON_PORT, BUTTON_3_PIN) == GPIO_PIN_RESET);
        		break;
        
        	}
        	return returnValue;
        }
Function to convert ascii codes to keyboard keycodes (c is the ascii character)

        void ascii_to_keycode(char c, uint8_t *keycode, uint8_t *modifier) {
            *keycode = KEY_NONE;
            *modifier = KEY_NONE;
        
            // Place your logic here and use *keycode, *modifier
            if (c >= 'A' && c <= 'Z') {
        		*keycode = KEY_A + (c - 'A');
        		*modifier = KEY_MOD_LSHIFT;
        	}
        	else if (c >= 'a' && c <= 'z') {
        		*keycode = KEY_A + (c - 'a');
        	}
        	else if (c >= '1' && c <= '9') {
        		*keycode = KEY_1 + (c - '1');
        	}
        	else {
        		switch(c) {
        		case '0': *keycode = KEY_0; break;
        
        		case ' ': *keycode = KEY_SPACE; break;
        		case '-': *keycode = KEY_MINUS; break;
        		case '=': *keycode = KEY_EQUAL; break;
        		case '`': *keycode = KEY_GRAVE; break;
        		case '[': *keycode = KEY_LEFTBRACE; break;
        		case ']': *keycode = KEY_RIGHTBRACE; break;
        		case '\\':*keycode = KEY_BACKSLASH; break;
        		case ';': *keycode = KEY_SEMICOLON; break;
        		case '\'':*keycode = KEY_APOSTROPHE; break;
        		case ',': *keycode = KEY_COMMA; break;
        		case '.': *keycode = KEY_DOT; break;
        		case '/': *keycode = KEY_SLASH; break;
        
        		case '\n': *keycode = KEY_ENTER; break;
        		case '\t': *keycode = KEY_TAB; break;
        
        		// Shifted symbols
        		case '!': *keycode = KEY_1; *modifier = KEY_MOD_LSHIFT; break;
        		case '@': *keycode = KEY_2; *modifier = KEY_MOD_LSHIFT; break;
        		case '#': *keycode = KEY_3; *modifier = KEY_MOD_LSHIFT; break;
        		case '$': *keycode = KEY_4; *modifier = KEY_MOD_LSHIFT; break;
        		case '%': *keycode = KEY_5; *modifier = KEY_MOD_LSHIFT; break;
        		case '^': *keycode = KEY_6; *modifier = KEY_MOD_LSHIFT; break;
        		case '&': *keycode = KEY_7; *modifier = KEY_MOD_LSHIFT; break;
        		case '*': *keycode = KEY_8; *modifier = KEY_MOD_LSHIFT; break;
        		case '(': *keycode = KEY_9; *modifier = KEY_MOD_LSHIFT; break;
        		case ')': *keycode = KEY_0; *modifier = KEY_MOD_LSHIFT; break;
        
        		case '_': *keycode = KEY_MINUS; *modifier = KEY_MOD_LSHIFT; break;
        		case '+': *keycode = KEY_EQUAL; *modifier = KEY_MOD_LSHIFT; break;
        		case '~': *keycode = KEY_GRAVE; *modifier = KEY_MOD_LSHIFT; break;
        		case '{': *keycode = KEY_LEFTBRACE; *modifier = KEY_MOD_LSHIFT; break;
        		case '}': *keycode = KEY_RIGHTBRACE; *modifier = KEY_MOD_LSHIFT; break;
        		case '|': *keycode = KEY_BACKSLASH; *modifier = KEY_MOD_LSHIFT; break;
        		case ':': *keycode = KEY_SEMICOLON; *modifier = KEY_MOD_LSHIFT; break;
        		case '\"':*keycode = KEY_APOSTROPHE; *modifier = KEY_MOD_LSHIFT; break;
        		case '<': *keycode = KEY_COMMA; *modifier = KEY_MOD_LSHIFT; break;
        		case '>': *keycode = KEY_DOT; *modifier = KEY_MOD_LSHIFT; break;
        		case '?': *keycode = KEY_SLASH; *modifier = KEY_MOD_LSHIFT; break;
        
        		default: *keycode = KEY_NONE; break;
        		}
        	}
        }
Function to type a string on keyboard

        void typeOnKeyboard(char cmd[]){
        
        	for(int i = 0; i < strlen(cmd); i++) {
        		char charToType = cmd[i];
        		uint8_t KEYCODE = KEY_NONE;
        		uint8_t MODIFIER = KEY_NONE;
        
        		ascii_to_keycode(charToType, &KEYCODE, &MODIFIER);
        
        		keyBoardHIDsub.MODIFIER = MODIFIER;  // To press shift key
        		keyBoardHIDsub.KEYCODE1 = KEYCODE;
        
        		USBD_HID_SendReport(&hUsbDeviceFS, &keyBoardHIDsub, sizeof(keyBoardHIDsub));
        		HAL_Delay(25);
        
        		keyBoardHIDsub.MODIFIER = KEY_NONE;
        		keyBoardHIDsub.KEYCODE1 = KEY_NONE;
        
        		USBD_HID_SendReport(&hUsbDeviceFS, &keyBoardHIDsub, sizeof(keyBoardHIDsub));
        		HAL_Delay(25);
        	}
        
        }
Function to press and relase a key, for shortcuts.

        void keyPressRelease(uint8_t MODIFIER, uint8_t KEYCODE){
             keyBoardHIDsub.MODIFIER = MODIFIER;  // To press shift key
        	 keyBoardHIDsub.KEYCODE1 = KEYCODE;
        
        	 USBD_HID_SendReport(&hUsbDeviceFS, &keyBoardHIDsub, sizeof(keyBoardHIDsub));
        	 HAL_Delay(25);
        
        	 keyBoardHIDsub.MODIFIER = KEY_NONE;
        	 keyBoardHIDsub.KEYCODE1 = KEY_NONE;
        
        	 USBD_HID_SendReport(&hUsbDeviceFS, &keyBoardHIDsub, sizeof(keyBoardHIDsub));
        	 HAL_Delay(25);
        }
10. Add the code of the application to the main function

        HAL_BUTTON_Init();
      
        GPIO_InitTypeDef GPIO_InitStruct = {0};
      
        GPIO_InitStruct.Pin = GPIO_PIN_13;
        GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
        GPIO_InitStruct.Pull = GPIO_NOPULL;
   
        /* Configure the LED pin as output */
        HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);
      
        HAL_Delay(2000);
        /* Turn on the LED */
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
      
        while (1)
        {
      	  if (HAL_BUTTON_IsPressed(0))
      	  {
      		  typeOnKeyboard("My Password 1");
      		  keyPressRelease(KEY_NONE, KEY_ENTER);
      		  HAL_Delay(100);
      	  }
      	  else if (HAL_BUTTON_IsPressed(1))
      	  {
      		  typeOnKeyboard("My Password 2");
      		  keyPressRelease(KEY_NONE, KEY_ENTER);
      		  HAL_Delay(100);
      	  }
      	  else if (HAL_BUTTON_IsPressed(2))
      	  {
      		  typeOnKeyboard("My Password 3");
      		  keyPressRelease(KEY_NONE, KEY_ENTER);
      		  HAL_Delay(100);
      	  }
      	  else if (HAL_BUTTON_IsPressed(3))
      	  {
      		  typeOnKeyboard("My Password 4");
      		  keyPressRelease(KEY_NONE, KEY_ENTER);
      		  HAL_Delay(100);
      	  }
        }
