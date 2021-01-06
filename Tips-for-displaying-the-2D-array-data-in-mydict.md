In our package, we use the sf_show to display the 2D array. The default colormap is defined by the sf_readclut.py. The user-defined colormap can refer to the sf_show.py cm='colorname'. We use the matplotlib package. Any feature of matplotlib can be introduced into the display. The display can run like, sf_show(img,log=1). If the user wants to display in the logarithmic scale, the keyword "log=1" must be offered. More features can refer to description in sf_show. 

Another quick way to display the SAXS pattern is to use the FabIO module. 
* Open the terminal 
* fabio_viewer
* The user can open the file 