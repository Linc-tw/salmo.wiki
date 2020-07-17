

Let's assume that some key properties of our survey, such as number density and shape noise, have some spatial variability. Let's also assume that this variability is linear with regard to a quantity called "depth". Then, if configured correctly, _Salmo_ can generate mocks containing this selection effect.

A framework in which this has been used is the dependence of KiDS galaxy properties on its pointings. However, this can be extended to a more 



```
doVariableDepth		0		## [int] 0 = no, 1 = apply the below settings

nbDepthMaps	0			## [int] Number of depth maps
#depthMapPath	0	-
#depthMapPath	1	-
					## [1 int, 1 string] Index of type and path to depth map for that type

N_depth		0			## [int] Number of depth bins
bin_depth	
					## [int] Bin edge values for depth bins

nbTomo		0			## [int] Number of tomographic bins
a_n_gal		
					## [int array] Slope parameters for n_gal = a*depth + b
					##   The k-th value for the k-th tomographic bin
b_n_gal		
					## [int array] Intercept parameters for n_gal = a*depth + b
					##   The k-th value for the k-th tomographic bin
a_sigma_eps	
					## [int array] Slope parameters for sigma_eps = a*depth + b
					##   The k-th value for the k-th tomographic bin
b_sigma_eps	
					## [int array] Intercept parameters for sigma_eps = a*depth + b
					##   The k-th value for the k-th tomographic bin

#VD_nOfZPath	0	-
#VD_nOfZPath	1	-
					## [1 int, 1 string] Path to variable depth n(z)
					##   index = ind_depth + ind_tomo * N_depth
```


