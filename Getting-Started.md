# How to make the lights blink
## Summary:
 1. Build a bitstream
 1. Put the bitstream on the pi
 1. Load the bitstream onto the Arty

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



 2031  scp -P 10222 /home/carl/src/fpga/f4pga-examples/xc7/counter_test/build/arty_35/top.bit pi@ps1.fpgas.mithis.com:



 1. Load the bitstream onto the Arty

