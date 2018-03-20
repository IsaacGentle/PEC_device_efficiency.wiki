# Description of functions in library #

Discuss how this explains how all the functions work

Contents:

1. loadLightData
2. calcLight
3. modelPEC


## loadLightData ##
```
light = loadLightData(filename)
light = loadLightData(filename,Name,Value,...)
```

This function takes an input spectral data and processes it. Filename must refer to a .csv file where the first column is the wavelength in [nm] and the second is the spectral irradience in [W m-2 nm-1]

#### Output ####

light


#### Required arguments ####

Arguments | Description
----------|------------
filename  | character string of path to the .csv data file

#### Name-value pair arguments (optional) ####

Arguments | Options | Description
----------|------------|----------
'Interpolation'| {'on','off'} | (default = 'on')
'Spacing'| Value | (default = 0.1 nm)
'Method'| 'linear','nearest','next','previous','pchip','cubic','v5cubic','makima','spline' | (default = 'linear')
'P_solar'| Value |  if P_solar is not specified then it is calculated by integrating the input spectrum


## calcLight ##
```
photoabsorber = calcLight(light,photoabsorber)
photoabsorber = calcLight(light,photoabsorber,Name,Value,...)
```

## calcVoltages ##
```
[photoabsorber,electrolysis] = calcVoltages(photoabsorber,electrolysis)
```

## solvePECsystem ##

```
[J,V,exitflag] = solvePECsystem(photoabsorber,electrolysis)
```

#### Required arguments ####

Arguments | Description
----------|------------
light | 
photoabsorber | 

#### Name-value pair arguments (optional) ####


## modelPEC ##
```
[STH,J,V,exitflag] = modelPEC(light,photoabsorber,electrolysis,varargin)
```

# Other #

First Header | Second Header | s
-- | -- | --
Content from cell 1 | Content from cell 2 | s
Content in the first column | Content in the second column blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah |
