##Receive labbuildr os masters from azure repo

to view a list of supported masters, use 
```Powershell
Get-Help Receive-LABMaster -Parameter Master
```
![image](https://cloud.githubusercontent.com/assets/8255007/17550621/2c27a27c-5ef6-11e6-8771-5664a9e8691c.png)  
##example receive ubuntu 15_10 master
```Powershell
Receive-LABMaster -Destination C:\test -Master Ubuntu15_10
```
![image](https://cloud.githubusercontent.com/assets/8255007/17550722/a4137ed2-5ef6-11e6-8c14-10e515bf4028.png)


