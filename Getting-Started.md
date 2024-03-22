# How to make the lights blink
## Summary:
 1. What is available. 
 1. Build a bitstream
 1. Put the bitstream on the pi
 1. Load the bitstream onto the Arty
 1. Watch the lights blink!

## Details:
### What is available
1. Arty A7-35T  https://digilent.com/reference/programmable-logic/arty-a7/
1. Raspberry Pi running https://downloads.raspberrypi.org/raspios_lite_armhf/ 
1. Handy packages like openFPGALoader - complete list https://github.com/CarlFK/pici/blob/main/ansible/roles/onpi/tasks/apt.yml#L20
1. A camera pointed at the Arty
1. A web interface:  
 * Reset button to power cycle the Pi (which also power cycles the Arty) 
 * pi status message window - power on or off, boot messages. 
 * shell access to the Pi - Web SSH for easy one click access. (using a local ssh client is also supported)
 * live camera video feed - So you can watch the lights blink.

The Pi OS boots from a Read Only file server. 
Pi file system updates are stored in the pi's ram, which means whatever you do, (including break it) all gets reset when it is power cycled.

### Build a bitstream
Do this locally (your computer that you are likely using to read this wiki page.)  You might be able to do it all on the pi, you are welcome to try, but it's a bit lengthy and the pi probably doesn't have enough local storage. 

   1. Install the F4PGA tools:

      https://f4pga-examples.readthedocs.io/en/latest/#index--page-root

 When you get to this step:

`Select your target FPGA family: Artix-7`

   2. Build the counter test:
      https://f4pga-examples.readthedocs.io/en/latest/xc7/counter_test.html

For this step, you only need this one line

 `TARGET="arty_35" make -C counter_test`

which will end with: 
```
Module `bitstream-generic` has finished its work!
Target bitstream -> .../f4pga-examples/xc7/counter_test/build/arty_35/top.bit
f4pga: DONE
```
### Put the bitstream on the pi

Go to https://ps1.fpgas.mithis.com

Pick a Pi, hit its Reset button.  Watch the boot messages in the status window.  When it says "ssh" that means the ssh server is ready for connections. 

Use scp to copy the file from your local box to the pi.  
Find the port that is forwarded to the Pi's ssh, example: 10222

`scp -P 10222  xc7/counter_test/build/arty_35/top.bit pi@ps1.fpgas.mithis.com:`

### Load the bitstream onto the Arty

ssh into the pi.  Either click the ssh link in the browser to use the wssh client, or use your favorite ssh client. 

do this:

`openFPGALoader -b arty top.bit`

see:
```
Jtag frequency : requested 10.00MHz  -> real 10.00MHz 
Open file DONE
Parse file DONE
load program
Flash SRAM: [==================================================] 100.00%
Done
```
### Watch the lights blink:
Click the 'play' button on the video player.  You should see the LEDs on the Arty board flashing.  

Sadly there is a good 30-60 seconds of latency between the camera and the video player.  When openFPGALoader is done, look at the prompt h:min:sec , and wait for that time stamp to show up on the video feed. VLC is slightly better, but only by about 5 seconds, so not really.  https://github.com/CarlFK/pici/issues/15

The camera's field of view isn't always the best, so you may only see some flicker off to the side.  

Next, try more demos!
It doesn't make much sense to try the ones that require touching the switches on the board.  
* picosoc_demo
* LiteX - `tio /dev/ttyUSB1` is a handy Terminal IO client.  ^Tq to quit. 
* Linux LiteX - except it errors: https://github.com/chipsalliance/f4pga-examples/issues/381