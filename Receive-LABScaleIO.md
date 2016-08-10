##DESCRIPTION
   receives latest free and frictionless scaleio version from emc.com by query webbage

##EXAMPLE to retrieve ScaleIO for VMware
```Powershell
Receive-LABScaleIO -Destination C:\test -arch VMware
```
![image](https://cloud.githubusercontent.com/assets/8255007/17551025/2d44d376-5ef8-11e6-8152-f01b4c1e19f3.png)

##EXAMPLE to retrieve ScaleIO for Windows including unzip
```Powershell
Receive-LABScaleIO -Destination C:\test -arch Windows -unzip
```
![image](https://cloud.githubusercontent.com/assets/8255007/17552151/6ccd8ef6-5efe-11e6-8398-298ede971e4d.png)

###SYNTAX
```Powershell
Receive-LABScaleIO -Destination <Object> [-arch <String>] [-unzip] [-force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
    