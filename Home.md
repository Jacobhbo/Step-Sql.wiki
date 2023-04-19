# **Step by Step guide**
## Allow remote connections to sql Server

### Step 1: Open Sql Server Management Studio(SSMS) and connect to your server

<img src="https://user-images.githubusercontent.com/111510486/233051635-433f0812-4642-4e8e-8176-f2a509df0b01.png" width="600" height="400">

### Step 2: Right click on on your server and click on properties, now click on security on the left and choose SQL server

<img src="https://user-images.githubusercontent.com/111510486/233053134-5d8dd059-1438-46c6-8ff6-bf8b62cec9b7.png" width="600" height="400">

### Step 3: Go to connections and make sure the “Allow remote connections to this server” is checked

<img src="https://user-images.githubusercontent.com/111510486/233053714-ee2ff76c-3820-4dd5-81b7-b8dcbe0efd5e.png" width="600" height="400">

### Step 4: Now we need to create a universal Sql Server Authentication login so we can connect to the database, so press on Security and then Logins

<img src="https://user-images.githubusercontent.com/111510486/233054601-3af61e15-c4c8-4e4a-acd9-7672db65693c.png" width="600" height="600">

### Step 5: Right click on Logins and click on properties, this page will show up. Here you type a random Login name, you change the authentication to SQL Server, you give it a password and in the bottom you change the default database to your database you created

<img src="https://user-images.githubusercontent.com/111510486/233058965-3de6b001-66c9-4069-a20c-df36d91c83d1.png" width="550" height="500">

### Step 6: Go to User Mapping on the left and check all the boxes and then go to Server Roles and check the boxes

<img src="https://user-images.githubusercontent.com/111510486/233061265-23a04e66-9f3f-4f25-ad77-299cf7529ec0.png" width="500" height="500">
<img src="https://user-images.githubusercontent.com/111510486/233061351-01a9fc7b-1d70-4dc2-bb28-7b481f6973ab.png" width="500" height="500">

### Step 7: Open Sql Server Configuration Manager and press on SQL Server Network Configuration. Now double click on Protocols for MSSQLSERVER and enable all of the three protocols. Right click TCP/IP and click properties, locate IPAII and make sure the port is set to 1433, click apply and ok

<img src="https://user-images.githubusercontent.com/111510486/233063084-3ca57a46-c21f-4223-8357-a285e138f8eb.png" width="500" height="500">
<img src="https://user-images.githubusercontent.com/111510486/233066238-e72a5eda-9d47-440f-a926-47389853b152.png" width="500" height="500">

### Step 8: Go to SQL Server Services and right click on your server and press restart.

<img src="https://user-images.githubusercontent.com/111510486/233067428-12334772-14f1-4234-99d3-5ca4f788c19b.png" width="600" height="400">

### Step 9: Now its time for Windows Firewall Configuration. Open Windows Defender Firewall and press on advanced settings. Click on inbound rules and click on new rule.

<img src="https://user-images.githubusercontent.com/111510486/233067932-f41bb81f-ef78-4046-a3cc-cc02778752a1.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/111510486/233068169-e3d1725d-e362-4998-af91-1dd063369dbd.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/111510486/233070598-2492f7f9-bf4d-4688-84bf-82ff25433500.png" width="600" height="400">

### Step 10: Select "port" and click Next. Select "TCP" and enter the port 1433. Select "Allow the connection" and click next. All 3 boxes needs to be checked. Give it a random name and click finish

<img src="https://user-images.githubusercontent.com/111510486/233072326-e7f3afe2-e658-4f16-aaa2-eab6eda00e45.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/111510486/233074576-91758d92-aa96-41fc-93dd-5b22a46b2406.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/111510486/233075715-49de889e-795b-4c83-b20f-a640960508e6.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/111510486/233075974-02c772d0-ea54-4b40-8ca4-0fcf2bc9f196.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/111510486/233076040-7f9754fe-31ea-4964-a4ac-d671c239e950.png" width="600" height="400">



