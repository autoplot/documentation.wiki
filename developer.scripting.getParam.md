Purpose: Discuss how getParam is used to create the GUIs, and how this
will be improved.

Audience: Autoplot developers and clients wanting to understand how
getParam is used to create GUIs.

# Current State

  - scrapes through the code looking for getParam lines, and these are
    parsed to get input parameters.

# Proposed new solution

Automatically simplify code to make it executable within 300 ms. This is
a describable process. The simplified code is run, and getParam calls
trigger the addition of GUI elements. See JythonUtil.removeSideEffects,
JythonUtil.getGetParams

# Example Test Codes

## Simplest that is currently working

`resourceURI=&nbsp;getParam(&nbsp;'resourceURI',&nbsp;'`&lt;ftp://satdat.ngdc.noaa.gov/sem/poes/data/raw/ngdc/2013/noaa19/poes_n19_20130409_raw.nc&gt;`',&nbsp;'example&nbsp;file&nbsp;to&nbsp;load'&nbsp;)`  
`parm=&nbsp;getParam(&nbsp;'parm',&nbsp;'mep_pro_tel0_cps_p3',&nbsp;'parameter&nbsp;to&nbsp;load',&nbsp;[&nbsp;&nbsp;'alt',&nbsp;'lat',&nbsp;'lon'&nbsp;)`

## Here's the problem

`resourceURI=&nbsp;getParam(&nbsp;'resourceURI',&nbsp;'`&lt;ftp://satdat.ngdc.noaa.gov/sem/poes/data/raw/ngdc/2013/noaa19/poes_n19_20130409_raw.nc&gt;`',&nbsp;'example&nbsp;file&nbsp;to&nbsp;load'&nbsp;)`  
`parm=&nbsp;getParam(&nbsp;'parm',&nbsp;'mep_pro_tel0_cps_p3',&nbsp;'parameter&nbsp;to&nbsp;load',&nbsp;[&nbsp;&nbsp;'alt',&nbsp;'lat',&nbsp;'lon',&nbsp;'mep_pro_tel0_cps_p1',&nbsp;'mep_pro_tel0_cps_p2',&nbsp;'mep_pro_tel0_cps_p3',&nbsp;'mep_pro_tel0_cps_p4',&nbsp;'mep_pro_tel0_cps_p5',&nbsp;'mep_pro_tel0_cps_p6',&nbsp;&nbsp;'mep_pro_tel90_cps_p1',&nbsp;'mep_pro_tel90_cps_p2',&nbsp;'mep_pro_tel90_cps_p3',&nbsp;'mep_pro_tel90_cps_p4',&nbsp;'mep_pro_tel90_cps_p5',&nbsp;'mep_pro_tel90_cps_p6',&nbsp;'mep_ele_tel0_cps_e1',&nbsp;'mep_ele_tel0_cps_e2',&nbsp;'mep_ele_tel0_cps_e3',&nbsp;'mep_ele_tel90_cps_e1',&nbsp;&nbsp;'mep_ele_tel90_cps_e2',&nbsp;&nbsp;'mep_ele_tel90_cps_e3',&nbsp;&nbsp;&nbsp;'mep_omni_cps_p6',&nbsp;'mep_omni_cps_p7',&nbsp;'mep_omni_cps_p8',&nbsp;&nbsp;'mep_omni_cps_p9'&nbsp;]&nbsp;)`

## simple case resolves variables

`parms=&nbsp;[&nbsp;'alt',&nbsp;'lat',&nbsp;'lon']`  
`parm=&nbsp;getParam(&nbsp;'parm',&nbsp;'alt',&nbsp;'parameter&nbsp;to&nbsp;load',&nbsp;params&nbsp;)`

## continuation supported

`parms=&nbsp;[&nbsp;\`  
`&nbsp;'alt',&nbsp;\`  
`&nbsp;'lat',&nbsp;\`  
`&nbsp;'lon']`  
`parm=&nbsp;getParam(&nbsp;'parm',&nbsp;'alt',&nbsp;'parameter&nbsp;to&nbsp;load',&nbsp;params&nbsp;)`

## branches supported

`sp=&nbsp;getParam(&nbsp;'species',&nbsp;'ele',&nbsp;'protons&nbsp;or&nbsp;electron&nbsp;species',&nbsp;['ele','pro','omni']&nbsp;)`  
  
`if&nbsp;(&nbsp;sp!='omni'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;t90=&nbsp;getParam(&nbsp;'angle',&nbsp;'tel0',&nbsp;'angle',&nbsp;[&nbsp;'tel0',&nbsp;'tel90'&nbsp;]&nbsp;)&nbsp;`  
  
`if&nbsp;(&nbsp;sp=='ele'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;ch=&nbsp;getParam(&nbsp;'ch',&nbsp;1,&nbsp;'channel&nbsp;to&nbsp;plot',&nbsp;[&nbsp;1,2,3&nbsp;]&nbsp;)`  
`elif&nbsp;(&nbsp;sp=='omni'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;ch=&nbsp;getParam(&nbsp;'ch',&nbsp;1,&nbsp;'channel&nbsp;to&nbsp;plot',&nbsp;[&nbsp;6,7,8,9&nbsp;]&nbsp;)`  
`else:`  
`&nbsp;&nbsp;&nbsp;ch=&nbsp;getParam(&nbsp;'ch',&nbsp;1,&nbsp;'channel&nbsp;to&nbsp;plot',&nbsp;[&nbsp;1,2,3,4,5,6&nbsp;]&nbsp;)`

# See Also

<https://sourceforge.net/p/autoplot/feature-requests/320/>

