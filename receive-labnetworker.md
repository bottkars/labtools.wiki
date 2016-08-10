###receive-labnetworker retrieves all versions of networker client and server from legato´s ftp site using powershell. 
##Example to retrieve and unzip networker 9.0.1.1 
```Powershell
Receive-LABNetworker -nw_ver nw9011 -Destination C:\sources -unzip -arch win_x64  
```
![image](https://cloud.githubusercontent.com/assets/8255007/17546689/aad80642-5ee3-11e6-804f-4467e37a8143.png)  
to get help on Parameters, use get-help -Parameter [parametername] 
##Example for Parameter _nw_ver
```Powershell
Get-Help Receive-LABNetworker -Parameter _nw_ver_  
```

![image](https://cloud.githubusercontent.com/assets/8255007/17546815/323839c2-5ee4-11e6-88fa-a5c9e3d37542.png)


