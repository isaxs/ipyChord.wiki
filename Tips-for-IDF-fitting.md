The IDF fitting is included in the package nonlin.py. Here, a brief description is proposed. 

* Read the IDF curve. -- a = cread('IDF.dat')
* Select the model according to the system and IDF fitting. -- res,f = fit_g1rstack(a,)
* Check the fitting quality. -- 
* Save the parameters and curves. -- fitwrite()