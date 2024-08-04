Welcome to the ExoMy_Software wiki!

Install Xbox One controller
first install linux driver
sudo apt install xboxdrv

Click the bluetooth icon on the raspberry pi and "Add Device"

Then on the xbox controller hold the Xbox logo to switch on. Then hold the wireless button with the 3 curves, the xbox logo should flash quickly

The pi should find the "Xbox Wireless Controller"

Click pair. 

That's it!!

-- Testing and configuring controller
run docker in dev mode with -d

Ensure docker can find the controller with 
ls /dev/input
Should find something like jsX with X being a number. In my case it was 0

next use jstest to ensure all buttons are recongnised by the controller
sudo jstest /dev/input/js0

Test all buttons to ensure working
Ctrl+C to quit

