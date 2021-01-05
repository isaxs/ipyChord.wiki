Here, we also present the modules of calculating the interface distribution function. You can see the details in IDF.py. 

The procedures to calculate the IDF.
* Read the SAXS curve with the command -- a = curread('saxs_curv.dat').
* Analyze the curve with I*s^n vs s with command -- fa,fl=porod_get(a).
* Multiply by fa and subtract fl --  b=forward(a,factor=fa,fl=fl)
* Extrapolate the data into beamstop and the region of large s (with Porod asymptote) -- c=stretch(b,Ap=Pa)
* Smooth the curve if somewhere is not good --  d=sg_curv(c,11,1)
* Calculate the interference function -- e=fil(d,iterate=2)
* Calculate the IDF -- f=idf(e,r=30)
* Save the IDF -- curwrite(f,'IDF.dat')

Here, only the main procedures are listed. The details are described in the IDF.py and the papers published by Ruland and Stribeck.  