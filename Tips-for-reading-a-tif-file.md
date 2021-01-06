The example here we show is run in the Linux Mint 20. 
# read the raw tif or cbf file collected with a pilatus detector.
* Go to your working directory and open the terminal
*  
>>> import fabio
>>> obj = fabio.edfimage.EdfImage("mydata0000.tif")
>>> obj.data.shape
(2048, 2048)
>>> obj.header["Omega"]
23.5