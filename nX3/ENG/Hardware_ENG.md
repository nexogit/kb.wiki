## Connections


![collegamenti](nX3/img/top_small.png)



|*Simbolo*	 		|*Funzione* 							|*Alternativa*	|
|:-----------:		|:-------------: 						|:-:			|
|**+**		     	| power supply +24VDC        			|				|
|**-**	         	| power supply 0VDC          			|				|
|**PE**		     	| power supply ground connection		|				|
|**&#8595; &#8595;**| watchdog relè output					|   			|				
|**ETH0**			| ethernet for realtime					|       		|				
|**ETH1**		    | ethernet 								|       		|				
|**CAN H**		    | CAN High (in CODESYS CAN0)			|      			|				
|**CAN L**		    | CAN low  (in CODESYS CAN0)			|     			|				
|**1**				| CAN High  (in CODESYS CAN1)			| RS485 +      	|
|**2**		     	| CAN Low (in CODESYS CAN0)				| RS485 -   	|
| **°**				| jumper for CAN termination resistor 	|				|


For the setting of the CAN1 interface (1-2) refer to the section [nX3 parameters](https://github.com/nexogit/kb/wiki/Software_ENG#nx3-parameters)


## Front LED

The multicolor front LED is positioned to the right of the microSD card and takes on a different color depending on the states of the controller. In the table below the possible states of the controller and related signaling.

![led](nX3/img/led.png)



|*colore del led*	|*significato*								|
|:--------------	|------------:								|
|**bianco**			| booting OS								|
|**arancio**		| CODESYS application in stop mode or absent				|
|**verde**			| CODESYS application in run mode				|
|**rosso**			| CODESYS application in exception			|
|**spento**			| power supply below 19 VDC					|


## Retentive memory

nX3 automatically stores the variables declared as retentive within the CODESYS application, the maximum retentive memory that can be used is 128kbyte.

Here is an example of a retentive variable declaration in a POU

```python
VAR RETAIN
	iRem1 : INT;
END_VAR
```

Here is an example of a global retentive variable declaration in GVL

```python
VAR_GLOBAL RETAIN
	gvarRem1 : INT;
END_VAR
```

When the power is turned off and the supply voltage drops below 19VDC, the nX3 integrated micro UPS starts working and the retentive variables are automatically saved. In this phase, the front LED is turned off to save power and ensure enough time for saving.