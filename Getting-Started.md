# How to make the lights blink
Or, a walk though of the system so you know first hand what is is and how you can use it.

### What it is
Access to a real FPGA for you to experiment with.  
This page guides you though a few examples.

**NOTE**: You will bounce back and forth between this page and the well written f4pga-examples pages which assume you have an FPGA dev board connected locally. 
You will use your local machine for most of the work, then move the needed files to the pi to load onto the Arty. 

### What is available
<details>
<summary>(You can skip this, but everyone wants to know what is "in the box")</summary>

1. FPGA board Arty A7-35T which has a Xilinx Artix-7  https://www.mouser.com/new/digilent/digilent-arty-a7-100t-board/
1. Raspberry Pi running https://downloads.raspberrypi.org/raspios_lite_armhf/ 
1. Handy packages like openFPGALoader - complete list https://github.com/CarlFK/pici/blob/main/ansible/roles/onpi/tasks/apt.yml#L20
1. A camera pointed at the Arty's LEDs
1. Web interface:  
 * Reset button to power cycle the Pi (which also power cycles the Arty) 
 * pi status message window - power on or off, boot messages. 
 * Shell access to the Pi - Web SSH for easy one click access. (using a local ssh client is also supported)
 * Live camera video feed - So you can watch the lights blink.

The Pi OS boots from a Read Only file server. 
Pi file system updates are stored in the pi's ram, which means whatever you do, (including break it) all gets reset when it is power cycled.
</details>

### Build a bitstream
Do this locally (your computer that you are likely using to read this wiki page.)  (Donw't try it on the pi, it will faile because there isn't enough ram or local storage.)

   1. Install the F4PGA tools: 

https://f4pga-examples.readthedocs.io/en/latest/getting.html

For `Select your target FPGA family:` select `Artix-7`

   2. Run these 4 commands explained on https://f4pga-examples.readthedocs.io/en/latest/building-examples.html      
```
export F4PGA_INSTALL_DIR=~/opt/f4pga
export FPGA_FAM="xc7"
source "$F4PGA_INSTALL_DIR/$FPGA_FAM/conda/etc/profile.d/conda.sh"
conda activate $FPGA_FAM
```
   3. Build the Counter test:

 https://f4pga-examples.readthedocs.io/en/latest/xc7/counter_test.html

The upload instructions expect you have a board plugged in locally, so only do the build step:

 `TARGET="arty_35" make -C counter_test`

which will end with: 
```
Module `bitstream-generic` has finished its work!
Target bitstream -> .../f4pga-examples/xc7/counter_test/build/arty_35/top.bit
f4pga: DONE
```

### Put the bitstream on the pi

Go to https://ps1.fpgas.online

Pick a Pi, click its "[Use this FPGA](https://ps1.fpgas.online/fpgas/pi3.html)", hit its Reset 
<img width="357" height="49" alt="image" src="https://github.com/user-attachments/assets/ef773ba5-7872-4a71-8700-ebc1dc804de0" />
 button to reboot the pi (which will power cycle the Arty board too.)  Watch the boot messages in the status window.  When it says "piview ssh" that means the ssh server on the Pi is ready for connections.  

Use the Upload button in the upper right hand corner to upload `counter_test/build/arty_35/top.bit`  (the scp command under `Accessing directly` works too.)
  
### Load the bitstream onto the Arty

ssh to the pi.  Either the wssh client, or use your favorite ssh client.  (I suggest adding your public key with `ssh-copy-id gh:CarlFK`)

Load top.bit into the Arty's flash:

`openFPGALoader -b arty Uploads/top.bit`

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
You should see the LEDs on the Arty board flashing.  

Sadly there is a good 30-60 seconds of latency between the camera and the video player.  When openFPGALoader is done, look at the prompt hour:min:sec , and wait for that time stamp to show up on the video feed.  Someday this will be better: https://github.com/CarlFK/pici/issues/15

The camera's field of view isn't always the best, so you may only see some flicker off to the side.  

If you want a few more things to try:
https://github.com/CarlFK/pici/wiki/A-few-more-canned-examples