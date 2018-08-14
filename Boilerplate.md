The most important things about **boilerplate.asm**

## At the first: Header
 
This section is optional, but it depends on your IDE. In MPLAB, for example, these lines are very important:

    list			p=16f628a
    #include		<p16f628a.inc>
	__config		_XT_OSC & _WDT_OFF & _PWRTE_ON & _MCLRE_ON & _BOREN_OFF & _LVP_OFF & _CPD_OFF & _CP_OFF

The *__config* statement influences the rest of the code, this mnemonic configuration contained in *[p16f628a.inc](https://github.com/acmlira/pic16f628a/blob/master/p16f628a.inc)* disables R7, R6, and R5:
- R7 e R6: input of Crystal
- R5: input of MCLR (Reset)

## Working with memory

Creates mnemonics to switch between banks (Change To Bank X):

       #define		ctb0	bcf		STATUS, RP0
       #define		ctb1	bsf		STATUS, RP0

Only 2 banks need to be used the other 2 are just mirrors for this hardware

![alt text][1.1]

[1.1]: https://i.imgur.com/dgXCaJz.png

 Memory allocation for variables:

     cblock	H'000C'
	   
       W_TEMP
       STATUS_TEMP
       
     endc

## Vectors

Basically we point unconditional deviation addresses for interrupts or reset. Next we use the context saving routines available in the component *datasheet*

    org                 H'0000'
    goto                Start
    
    org                 H'0004'												
    movwf               W_TEMP 
    swapf               STATUS,W 
    ctb0
    movwf               STATUS_TEMP
    
	  ... Routines ...		
	    				
    swapf               STATUS_TEMP, W
    movwf               STATUS
    swapf               W_TEMP, F
    swapf               W_TEMP, W
    
    retfie	

We use SWAPF to avoid having an undesirable Z flag

![alt text][1.2]

[1.2]:https://i.imgur.com/xolJ4AK.png

## That's it
All images have been taken from the datasheet. That way any other project should follow what was exposed. Go back to [Home](https://github.com/acmlira/pic16f628a/wiki/Home)
