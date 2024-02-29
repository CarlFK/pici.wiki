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
   2. Build the counter test:
      https://f4pga-examples.readthedocs.io/en/latest/xc7/counter_test.html



 git clone https://github.com/chipsalliance/f4pga-examples
 cd f4pga-examples
 wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O conda_installer.sh
 
 2006  export F4PGA_INSTALL_DIR=~/opt/f4pga
 2007  mkdir -p ~/opt/f4pga
 2008  export FPGA_FAM=xc7
 2009  export F4PGA_PACKAGES='install-xc7 xc7a50t_test xc7a100t_test xc7a200t_test xc7z010_test'
 2010  mkdir -p $F4PGA_INSTALL_DIR/$FPGA_FAM
 2011  F4PGA_TIMESTAMP='20220920-124259'
 2012  F4PGA_HASH='007d1c1'
 2013  for PKG in $F4PGA_PACKAGES; do   wget -qO- https://storage.googleapis.com/symbiflow-arch-defs/artifacts/prod/foss-fpga-tools/symbiflow-arch-defs/continuous/install/${F4PGA_TIMESTAMP}/symbiflow-arch-defs-${PKG}-${F4PGA_HASH}.tar.xz | tar -xJC $F4PGA_INSTALL_DIR/${FPGA_FAM}; done
 2014  clear
 2015  bash conda_installer.sh -u -b -p $F4PGA_INSTALL_DIR/$FPGA_FAM/conda;
 2016  source "$F4PGA_INSTALL_DIR/$FPGA_FAM/conda/etc/profile.d/conda.sh";
 2017  conda env create -f $FPGA_FAM/environment.yml
 2018  export F4PGA_PACKAGES='install-xc7 xc7a50t_test xc7a100t_test xc7a200t_test xc7z010_test'
 2019  conda activate xc7
 2020  export F4PGA_INSTALL_DIR=~/opt/f4pga
 2021  export FPGA_FAM="xc7"
 2022  source "$F4PGA_INSTALL_DIR/$FPGA_FAM/conda/etc/profile.d/conda.sh"
 2023  conda activate xc7
 2024  conda activate $FPGA_FAM
 2025  cd xc7
 2026  TARGET="arty_35" make -C counter_test
 2027  scp -p 10222 /home/carl/src/fpga/f4pga-examples/xc7/counter_test/build/arty_35/top.bit pi@ps1.fpgas.mithis.com:
 2028  man scp
 2029  scp -P 10222 /home/carl/src/fpga/f4pga-examples/xc7/counter_test/build/arty_35/top.bit pi@ps1.fpgas.mithis.com:
 2030  rmkh.py 796
 2031  scp -P 10222 /home/carl/src/fpga/f4pga-examples/xc7/counter_test/build/arty_35/top.bit pi@ps1.fpgas.mithis.com:
 2032  history 
carl@x1:~/src/fpga/f4pga-examples/xc7$ 



 1. Put the bitstream on the pi
 1. Load the bitstream onto the Arty

