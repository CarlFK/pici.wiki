Things are still being built, very much Work in Progress right now. The machines may not be on/up/etc.
This page will someday be replaced with a nice UI to manage all this. 
Until then:
```
There are 2 locations. 
fpga-gw.mithis.com - location 1
fpga-gw-ps1.mithis.com location 2

ssh -p ssh_port fpga-gw.mithis.com
vlc tcp/h264://fpga-gw.mithis.com:cam_port

where ssh and cam ports are:
fpga-gw.mithis.com - location 1
14322 14344
16222 16244
22622 22644

fpga-gw-ps1.mithis.com location 2

24722 24744
```
`ssh -p 14322 p@fpga-gw.mithis.com`
`ssh -p 23622 pi@fpga-gw-ps1.mithis.com`

`ssh -p 11322 pi@fpga-gw-ps1.mithis.com`


