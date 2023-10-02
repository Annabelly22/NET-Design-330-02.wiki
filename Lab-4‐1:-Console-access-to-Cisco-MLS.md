
<h1>Lab 4-1: Console to Cisco Multi-Layer Switch</h1><br>

## Console into Catalyst Switch using Putty<br>
* Plug the serial console cable (light blue) into a USB port on the workstation.<br>
* Open Device Manager to find the COM port the cable is using.<br>

## Connect cable to console port on switch

* Physically connect the cable to the console port on the switch.
* Power on switch
* If the switch is not already running, plug it in to power it on.

## Open Putty on Workstation

* Launch Putty on your workstation.<br>
* Configure Serial Settings in Putty:<br>

Under "Connection," go to "Serial."<br>
Set the following parameters:<br>
Serial Line to Connect: COM port from Step 2<br>Bits per sec: 9600<br>Data bits: 8<br>Parity: none<br>Stop bits: 1<br>Flow control: none<br>

## Open the Serial Connection

* Under "Session," select "Serial" and change the COM port to the one from Step 2.<br>
* Click "Open," hit Enter, and you should now have access to the switch's console.<br>

## Clear Current Configuration

* Say "no" if prompted to run the setup wizard.
* Enter privileged mode.
* Erase the Configuration
* Enter the command write erase, which erases the NVRAM file system and removes all files.
* At the prompt, confirm that you want to erase all files.

## Reload the Switch

* Enter the command reload and enter "no" when prompted whether to save the configuration (to prevent reloading the current running configuration).
* Confirm that you want to reload the switch, and your switch configuration will be almost clean.
* Upon Reboot
* Say "no" if prompted to run the setup wizard again.

## Show Configuration


* After the switch reloads, go to privileged mode and run the command show run.
* Review the default configuration for the switch.
* Modify the Hostname

* Enter configuration mode using configure terminal.
* Use the hostname command to set the hostname to include both of your names.
* Verify the Hostname

* Run show configuration again to see the added hostname.



Optional: Resetting Switch Password/Configuration
If your switch has a configuration or password, follow these steps to reset it:<br>
Hold the "mode" button and power on the switch.<br>
After about 15 seconds, you should enter recovery mode.<br>
Type flash_init to initialize the flash file system.<br>
Use dir flash: to see the contents of flash.<br>
Delete the configuration and vlan database using the commands:<br>
del flash:config.text<br>
del flash:vlan.dat<br>
Note: This will cause the switch to boot with a factory-fresh default configuration.<br>
Type boot and select "N" when prompted to enter setup.