Description of the hardware setup - software setup is [[Install]]

![network plan](https://github.com/CarlFK/pici/raw/main/doc/img/picinet.png)

(currently PIs can talk to each other.  vlans maybe someday.)

The Access Server hosts all the files.  Pi's have no local storage (no sd card, no usb stick, no ssd.)  

## Server Requirements 
 - 2 network ports
   1. Internet 
   1. local PoE switch.
 - Debian if you want the automated install.  You are welcome to do everything by hand on whatever you want.
 - It does not run fpga tools, so no cpu or arch requirements.

## PoE Switch
 - 100mbs is fine.  
 - SNMP control over the PoE of each port.
 - currently using: 
   * https://www.netgear.com/business/wired/switches/smart/s3300-28x/
   * http://kbserver.netgear.com/products/FS728TPv2.asp
   * https://support.hpe.com/hpesc/public/docDisplay?docId=c02596727
