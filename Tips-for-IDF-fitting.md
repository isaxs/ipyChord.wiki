The IDF fitting is included in the package nonlin.py. Here, a brief description is proposed. 

* Read the IDF curve. -- a = cread('IDF.dat')
* Select the model according to the system and IDF fitting. -- res,cfit = fit_g1rstack(a,W,D1,D2) #Refer to the grammarin the function. 
* Check the fitting quality through the overlapping of the raw IDF and fitted IDF in the figure and the determined RSS. 
* Save the parameters and curves. -- fitwrite(res,cfit)