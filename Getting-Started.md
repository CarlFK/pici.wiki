# How to make the lights blink
## Summary:
 1. Build a bitstream
 1. Put the bitstream on the pi
 1. Load the bitstream onto the Arty
 1. Watch the lights blink!

## Details:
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
Use scp to copy the file from your local box to the pi.  Find the port that is forwarded to the Pi's ssh, example: 10222
`scp -P 10222  xc7/counter_test/build/arty_35/top.bit pi@ps1.fpgas.mithis.com:`

 1. Load the bitstream onto the Arty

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
Click the 'play' button on the video player.  You should see the LEDs on the Arty board flashing.  The camera's field of view isn't the best, so you may only see some flicker off to the side.