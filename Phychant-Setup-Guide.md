## Brief Introduction

Install the **app-debug1.apk** on two Android Devices, login with two different accounts and test them :)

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
CREATE DATABASE [enactus]

USE [enactus]

CREATE TABLE [dbo].[user](
	[Id] [int] IDENTITY(1,1) PRIMARY KEY NOT NULL,
	[Username] [varchar](50) NOT NULL,
	[Name] [varchar](50) NOT NULL,
	[Password] [varchar](50) NOT NULL,
	[FirebaseToken] [text] NULL,
	[Longitude] [float] NOT NULL,
	[Latitude] [float] NOT NULL
)

INSERT [dbo].[user] ([Username], [Name], [Password], [FirebaseToken], [Longitude], [Latitude]) VALUES (N'A1234567B', N'Holmes JJ', N'123456', N'cPrMsGr27Mw:APA91bGmzp1xvwtyz5FYK1cr3CNuu_o2mJC5QAcvMKVzkHzmI3lQwbW6kIbG90xGe9x0u3-40hAliKHnTHwblp9zjW8dJHNVoCKF5jalcBCMwyz46GwMAIcD0p0_F77qkX8l1EIOZCPw', 103.81, 1.271)
INSERT [dbo].[user] ([Username], [Name], [Password], [FirebaseToken], [Longitude], [Latitude]) VALUES (N'C1234567D', N'Zhang Zhiyao', N'123456', N'dWxAAwdxopA:APA91bHUiR1H-09jnItgL8k6X2-5tS14k0FGop1hcCzIDFmNsKBIXPP1GTO6uRFt4OUNTklWyfTwGtIsdToCYkSxKnv3eV2yE3awspfuKsdQUtn1SV3a0e5qAqCnftyutULz6m0NUX6C', 103.809, 1.271)
INSERT [dbo].[user] ([Username], [Name], [Password], [FirebaseToken], [Longitude], [Latitude]) VALUES (N'Q1234567W', N'Gu Sion', N'123456', NULL, 103.983, 1.345)
INSERT [dbo].[user] ([Username], [Name], [Password], [FirebaseToken], [Longitude], [Latitude]) VALUES (N'Z1234567X', N'Zi Long', N'123456', NULL, 103.849, 1.38)
INSERT [dbo].[user] ([Username], [Name], [Password], [FirebaseToken], [Longitude], [Latitude]) VALUES (N'F1234567G', N'Johnson', N'123456', NULL, 103.683, 1.348)

```

### Step 4: Deploy Publish Folder
Unzip **Publish.zip**
<br>
[Deployment Guide](https://www.youtube.com/watch?v=qDoeM2TI0Hk&t=223)
<br>
Note:
* Remove the **Default Web Site**
* The **Physical path** should be the path of the **Publish** Folder
<br><br>
![Physical path](https://user-images.githubusercontent.com/62185825/104755291-353f0c00-5795-11eb-8a61-c907c3adbff2.png)
* For the **permission** issue, please follow the steps below [Permission Guide](https://www.softwareok.com/?seite=faq-Windows-7&faq=105): 
1. Right click **Publish** Folder
2. Select **Property**
3. Click **Edit**
4. Click **Add**
5. Enter **Everyone**
6. Tick **Full Control**
7. Click **Apply**


### Step 5: Test the system
Try the link http://localhost/swagger/ui/index

### Step 6: Set up the Azure Virtual Machines so that the IP address is public to everyone

## Install APP

Prerequisite
* **app-debug1.apk** for Azure Server
* **app-debug2.apk** for Backup Server 1
* **app-debug3.apk** for Backup Server 2

### Install the APP on the Android device, make sure all the permissions are allowed (Some Android devices do not automatically apply for permissions)
<br>
<img width="300" alt="permissions" src="https://user-images.githubusercontent.com/62185825/104830168-294b6b00-58b7-11eb-9ac9-6feaff636e56.jpg">
<img width="300" alt="permissions" src="https://user-images.githubusercontent.com/62185825/104830213-93641000-58b7-11eb-925c-72a9d9d52b7e.jpg">

Note:
* **It is impossblie to turn on the both front and back cameras on the android device at the same time**, so the **Object Detection Feature** require an **Type-C External Camera**. Once the Type-C External Camera is plugged in, the Object Detection Feature will be activated
* **Muscle Sensor Feature** require the **Muscle Sensor Kits** created by us

## Usage of APP

Prerequisite
* **Type-C External Camera**
* **Muscle Sensor Kits**
* **Microphone** (Optional)

[Usage Guide](https://1drv.ms/u/s!AsRFK-pQ6j7Rh3bVLQPBfB6Qx1GA?e=QUdIGC)

* Install the APP on two Android devices with two different accounts as shown below, then try to chat with each other
* Eyes Calibration: Gazing at the red dots by sequential order at calibration part
* Speech to Text: Click the microphone at the bottom (change to red color), speak, wait for a while, the APP Will automatically convert speech to text (change to black color)
* If the message is not sent successfully, try to **kill both APPs and launch them again** (Sometimes the token is not updated in time)

|  User 1 | User 2 |
|  ----  | ----  |
| Username: A1234567B  | Username: C1234567D |
| Password: 123456  | Password: 123456 |

## Server Address

Azure Address: http://23.98.68.65/swagger/ui/index (Public IP: 23.98.68.65)

Due to the faster consumption of Azure Credits, we have also set up two backup servers.

Backup Server 1: http://47.241.120.210/swagger/ui/index (Public IP: 47.241.120.210)
<br>
Backup Server 2: http://47.241.35.144/api/Account/ (Public IP: 47.241.35.144)