A mask file a must in harmonizing the SAXS pattern. Actually, masking the SAXS pattern is a bit difficult. The detailed mask can refer to the description in the thesis https://www.springer.com/gp/book/9783642354120. 
The masking functions are listing here.
* sf_circlenew.py #draw a circle on the image
* sf_curvbox.py #draw a box on the curve
* sf_dotset.py #collect a set of points
*sf_fillcircleout.py #fill the specified value at the outside of circle
* sf_imgrot.py #rotate the image
* sf_imgrotandmove.py #image rot and move
* sf_killbar.py #set the value inside the bar as 0
* sf_killbarout.py #set the value outside the bar as 0
* sf_killbox.py #set the value inside the box as 0
* sf_killboxout.py #set the value outside the box as 0
* sf_killcircle.py #set the value inside the circle as 0
* sf_killcircleout.py #set the value outside the circle as 0
* sf_maskdiag.py #mask the oblique beamstop holder

The user also can resort to the pyFAI. In pyFAI, the user can mask the invalid region and export the mask file. 