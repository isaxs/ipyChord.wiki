The example here we show is run in the Linux Mint 20. 

read the raw tif or cbf file collected with a pilatus detector.
* Go to your working directory and open the terminal
* Type the ipython3 and enter the working environment of ipython. 
* Type the command -- from ssrf_16b import *
* from sf_show import sf_show
* cbf = scbfread(cbfn,dist=2028.4) # unit of distance from sample to detector is mm.
* sf_show(cbf,log=1)
