## Set Up backend system on Azure Virtual Machines

Prerequisite
* Windows Server 2019
* SQL Server 2016
* Deployment Files **Publish.zip**
* Databse Files **enactus.mdf** **enactus_log.ldf**

### Step 1: Install IIS in Windows Server 2019
[Installation Guide](https://www.youtube.com/watch?v=HdJo3OumrGo)

### Step 2: Install SQL Server 2016
[Installation Guide](https://www.youtube.com/watch?v=zk-FnngDy0k)

Note: 
* Need to select **Mixed Mode**, setup password **199610240As** and **Add current user**
<br><br>
![Mixed Mode](https://user-images.githubusercontent.com/62185825/104738353-619c5d80-5780-11eb-9bef-3b08a355109d.png)

### Step 3: Import Database
Attch the database files **enactus.mdf** **enactus_log.ldf** <br>
[Database Attachment Guide](https://www.youtube.com/watch?v=zUdNyw4r5Tc)

If the import database unsuccessfully, can write Query Language to create database
```
```

### Step 4: Deploy Publish Folder
https://youtu.be/qDoeM2TI0Hk?t=223
[Deployment Guide](https://www.youtube.com/watch?v=qDoeM2TI0Hk&t=223)
<br>
Note:
* The **Physical path** should be the path of the **Publish** Folder
<br><br>
![Physical path](https://user-images.githubusercontent.com/62185825/104755291-353f0c00-5795-11eb-8a61-c907c3adbff2.png)
* For the **permission** issue, please follow the steps below: 
1. Right click **Publish** Folder
2. Select **Property**
3. Click **Edit**
4. Click **Add**
5. Enter **Everyone**
6. Click **Apply**

### Step 5: Test the system
Try the link http://localhost/swagger/ui/index

### Step 6: Set up the Azure Virtual Machines so that the system is public to everyone

## Install APP

Prerequisite
* **app-debug1.apk** for Azure Address
* **app-debug2.apk** for Backup Address

### Install the APP on the android device, make sure all the permissions are allowed

Note:
* **It is impossblie to turn on the both front and back cameras on the android device at the same time**, so the **Object Detection Feature** require an **Type-C external camera**. Once the Type-C external camera is plugged in, the Object Detection Feature will be activated
* **Muscle Sensor Feature** require the **Muscle Sensor Kits** created by us

## Server Address

Azure Address: http://

Due to the faster consumption of Azure Credits, we have also set up a backup server

Backup Address: http://