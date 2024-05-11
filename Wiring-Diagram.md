(this page needs work, currently a collection of stuff that isn't well organized.) 

Wire harness and pictures of the setup:
* https://docs.google.com/document/d/1H3x34bdztWy-uN8EYe-FxJL2YojIjd-0feL9d8BMtN4/edit#heading=h.d8vkktb69rj3


<table>
<tr><th>Arty Pmod</th><th>Pi Pmod</th></tr>
<tr><td>JA</td><td>JA</td></tr>
<tr><td>JB</td><td>JB</td></tr>
<tr><td>JC</td><td>JC</td></tr>
<tr><td>JD</td><td>(nothing is plugged into it, yet.)</td></tr>
</table>

Pi Pmod hat routes pmod pins to pi gpio pins described here: 
https://digilent.com/reference/add-ons/pmod-hat/reference-manual?redirect=1#pmod_pinout_table

Two pins are used for Test #1:  t1.v and t1.py  
<table>
<tr><th>Arty Pmod</th><th>Pi Pmod</th><th>Pi GPIO</th><th>pi gpio desc</th></tr>
<tr><td>JA-1</td><td>JA-1</td><td>24</td><td>SPI0_CE0/GPIO08 </td></tr>
<tr><td>JA-2</td><td>JA-2</td><td>19</td><td>SPI0_MOSI/GPIO10 </td></tr>
</table>
