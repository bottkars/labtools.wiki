##about
retrieves system center eval versions along with prerequirements
all required prereqs like sqlcmdln, netframework and waik will be downloaded if not found in destination.
download/extraction of waik may take a while, do not Interrupt the waik download

##EXAMPLE Receive scvmm 2012r2 eval and unzip packages
```Powershell
 Receive-LABSysCtrInstallers -SC_VERSION SC2012_R2 -Component SCVMM -Destination C:\sources -unzip
```

![image](https://cloud.githubusercontent.com/assets/8255007/17587382/4f477d18-5fc8-11e6-8dbe-b289144291be.png)
