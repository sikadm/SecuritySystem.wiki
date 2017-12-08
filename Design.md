
## Security System
The Security System block is our top-level design.
![SSBlock](https://github.com/sikadm/SecuritySystem/blob/master/sKqwP9rDmqktySMQwRr7Giw.png)

![SSFSM](https://github.com/sikadm/SecuritySystem/blob/master/securitysystemFSM.png)

## Passcode
![PasscodeBlock](https://github.com/sikadm/SecuritySystem/blob/master/passcodeblock1.png)

![PasscodeFSM](https://github.com/sikadm/SecuritySystem/blob/master/passcodefsm1.png)

## Seven Segment Display
![7segblock](https://github.com/sikadm/SecuritySystem/blob/master/sevsegdisplayblock.png)

## VGA
The first part of the functioning VGA is a PPL. This converts the internal clock to the appropriate frequency for the display.
![PPL](https://github.com/sikadm/SecuritySystem/blob/master/PPLblock.png)

The next section of the VGA is the controller. This in the core of the VGA, driving reading and writing to the screen. The functions are driven by the pixel clock.
![VGAcontrollerblock](https://github.com/sikadm/SecuritySystem/blob/master/VGAcontrollerblock.png)

The last part of the VGA controls what it written on the screen. For this program, it writes "armed" in green when the system is armed or in the alarmed state and "disarmed" in red when the system is disarmed. 
![VGAdisplayblock](https://github.com/sikadm/SecuritySystem/blob/master/VGAdisplayblock.png) 
 
