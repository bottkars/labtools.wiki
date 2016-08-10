##about
receives latest windows server iso images from Microsoft for eval

##EXAMPLE
receive latest Windows Server 2016TP5 in German language
```Powershell
Receive-LABWinservISO -Destination C:\test -winserv_ver 2016TP5 -lang de_DE
```
![image](https://cloud.githubusercontent.com/assets/8255007/17552632/52cc2b54-5f01-11e6-8db0-6a1bf3f3925e.png)


##getting valid Windows Server versions for Parameter -winserv_ver  
```Powershell
Get-Help Receive-LABWinservISO -Parameter winserv_ver
```   
![image](https://cloud.githubusercontent.com/assets/8255007/17552872/d5d35602-5f02-11e6-8fe6-5605386b8228.png)
