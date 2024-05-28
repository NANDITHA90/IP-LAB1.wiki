# ANDROID COMPONENTS

### SAMPLE.APK

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f155d132-1f65-4961-aab9-c207e6438422)

> Open the SAMPLE.apk File

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c82a26c8-7d8a-4cdb-b7cf-79f4b1fe8c5b)

> Run it

> THE APPLICATION OPENS TO LOGIN / REGISTER

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f62d40b0-59b6-43b2-a676-dd9dd75009b7)

> LOGIN PAGE OPENS

- REGISTER AS A NEW USER

> When we try to Login without Registration, it says invalid credentials
>
> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6084840a-16bc-43ab-9755-2e095e9fd508)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ebc54dbc-ab6e-4f82-b5a4-5408afb4c531)

- NOW LOGIN

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8b018b6f-de5f-46fa-a461-5b0c695c2b5a)

## DATABASE

### DATABASE LOCATION

- COMMANDS

   - Open the Terminal in the Bin Directory (D:\Android Studio\bin)

   - `adb devices` 
  
> Check the Available Emulators
>
> Connect to it and open Shell Terminal

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f362bb93-3d49-4b8e-950c-71cf6d6daafd)

   - `adb shell`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/875812e6-937e-4330-a7b7-3b0f1246d5ff)

> Connect to the Emulators terminal

   - `ls`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ae9042d7-a312-4d4b-a8b1-1254c59c687d)

> List out the Folders in the Device

   - `cd /data/data`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/96bbe40a-81dc-4853-95a6-ba3aa3126ee5)
 
> Go to the Data directory in the Data Directory

   - `cd com.example.sampleapp/`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7b7662a3-bbee-4139-9cfc-b6a9f8ad9939)

> Go to the User created app folder

   - `ls`
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/57d1d8a1-d159-43eb-aefe-3ea1bca9c2da)

> List out the Folders in the Device

   - `cd databases/`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/231ab783-000f-4b8f-92fb-67271ad8b6ee)

> Open the Databases Directory from the Device

- `ls`
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/bb66d002-5481-44a1-80fc-d59545759539)

> List out the Folders in the Device

- `ls -l`
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/73653abb-5401-464b-897a-f6d3592d05e8)

> List out all the Databases Names : UserManager.db

- `readlink -f UserManager.db`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/aacc6dde-a28d-4048-92cf-99fce7461f60)

> Location of DATABASE (Stored in) : `/data/user/0/com.example.sampleapp/databases/UserManager.db`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/29a9f21d-7072-4748-8713-dc3890382fcd)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6e3bf6da-c852-47b1-abf1-68c7657777cd)

> Exit the Shell 

### COPYING THE LOCATION AND DATABASE

- `adb pull /data/user/0/com.example.sampleapp/databases/UserManager.db .`

> Copies the Data from the Database Location and Pastes it in the current working Directory (.)









