We present the code in analyzing the SAXS data collected on 2020.07.22. in ssrf_16b.py.

The work we did can be seen clearly from the code.
* Read the cbf file and the count of ion chamber.
* Insert the strain-stress data
* Normalization with respect to the constant beam and variable thickness of sample during the stretching.
* Calculate the CDF. The details can be seen in the function calc_cdf() 