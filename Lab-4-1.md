Console access to Cisco MLS: 
Using a console cable plug it into the console on the switch then the RS 232 port on the workstation. If the switch is not running ensure that it is. Open PuTTY on the workstation/endpoint and under connection enter the following (If this is not default already): 
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Ensure that the serial line is the same as the COM port that the console cable is plugged into. Hit enter, then open. You should be greeted with console access now. 

Clear configuration from Cisco Catalyst: 
Under privileged mode (router# or switch#) run the command: "write erase" this command will erase the file system completely and set the system back to base configurations. There will be a prompt that populates on the screen, confirm that you want to do this. Enter the command "reload" so the changes you just made apply to the system. You will be asked: "Would you like to save the configuration?" respond with no. Confirm the reload and once the reboot finishes and asks to run the set up wizard say no. 