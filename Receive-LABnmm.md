##about Receive-LABnmm

receives a given Networker Modules for Microsoft fro EMC Legato´s FTP Site.  
for a list of possible versions enter
```Powershell
Get-Help Receive-LABnmm -Parameter nmm_ver
```
##Example
to receive Networker Modules for Microsoft, overwrite existing and Unzip   
```Powershell
Receive-LABnmm -nmm_ver nmm9011 -Destination C:\sources -force -unzip
```
![image](https://cloud.githubusercontent.com/assets/8255007/17669568/705a9af0-630e-11e6-9f17-2f653f02af27.png)  

the binaries will be stored in a renamed Major-Minor-Revision-Build namingconvention, eg nw9011_win_x64.zip

