## Server info
- origin[development]: `http://api.magiconnect.oringnet.cloud:18087/api`
- origin[Production]: `http://api.magiconnect.oringnet.cloud:18085/api`


## Overview
**00-00** Get account information from PaaS
```
[GET] /v1/home/
```
Response body
```
Redirect to API:07-01
```

**01-01** Get account information from PaaS
```
[GET] /v1/account_info/
```
Response body  
```json
{
  "acc_name": "Felixliu", 
  "user_name": "Felix", 
  "acc_mail": "starwish110@gmail.com", 
  "acc_identity": "admin"
}
```
**02-01** Get all of machines
```
[GET] /v1/machines/
```
Example Response body  
```json
{
  "demo_mach_gateway": {
    "mach_connBy": "None",
    "mach_status": "On-Line",
    "mach_id": "SkS5_t9PM",
    "mach_name": "IMG-4312-4G",
    "mach_sn":"xxxxx",
    "mach_descr": "IMG-4312-4G, EU Band",
    "mach_lng": "23",
    "mach_lat": "23",
    "mach_mac_address":"xxxx",
    "mach_connect_type":"xxxx",
    "mach_connect_mode":"TUN",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo",
    "mach_wanip":"xxxx",
    "mach_lanip":"ooooo",
    "check_connection_info": 1,
    "connection_info": "[WARNING] xxx connection not successful"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None",
    "mach_status": "On-Line",
    "mach_id": "I am uniqueness",
    "mach_name": "IMG-4312-4G",
    "mach_sn":"xxxx",
    "mach_descr": "IMG-4312-4G, EU Band",
    "mach_lng": "23",
    "mach_lat": "23",
    "mach_mac_address":"xxxx",
    "mach_connect_type":"xxxx",
    "mach_connect_mode":"TAP",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo",
    "mach_wanip":"xxxx",
    "mach_lanip":"ooooo",
    "check_connection_info": 0,
    "connection_info": "[WARNING] xxx connection not successful"
}
```
**02-02** Add machines   
```
[POST] /v1/machines/ 
```

Example Request Body
```
{
  "mach_name":"xxxx",
  "mach_mac_address":"xxxx",
  "mach_connect_type":"xxxx",
  "mach_connect_mode":"TUN",
  "mach_lng": "23",
  "mach_lat": "23",
  "mach_descr":"xxxx",
  "mach_country":"xxxx",
  "mach_city":"xxxx",
  "mach_sn":"xxxx",
  "mach_remark":"ooooo"
}
```

Example Response body  
```json
{
  "mach_id_from_PaaS": {
  "mach_connBy": "None",
  "mach_status": "Off-Line",
  "mach_id": "I am uniqueness",
  "mach_name": "xxxx",
  "mach_sn": "xxxx",
  "mach_descr": "IMG-4312-4G, EU Band",
  "mach_lng": "23",
  "mach_lat": "23",
  "mach_mac_address":"xxxx",
  "mach_connect_type":"xxxx",
  "mach_connect_mode":"TUN",
  "mach_country":"xxxx",
  "mach_city":"xxxx",
  "mach_remark":"ooooo",
  "mach_wanip":"xxxx",
  "mach_lanip":"ooooo"
  }
}
```

**03-01** Get information about machine mach_id
```
[GET] /v1/machines/:mach_id
```

Example Response Body
```
{
  "mach_connBy": "None",
  "mach_status": "On-Line",
  "mach_id":"I am uniqueness",
  "mach_name":"xxxx",
  "mach_sn":"xxxx",
  "mach_descr":"xxxx",
  "mach_lng": "23",
  "mach_lat": "23",
  "mach_mac_address":"xxxx",
  "mach_connect_type":"xxxx",
  "mach_connect_mode":"TUN",
  "mach_country":"xxxx",
  "mach_city":"xxxx",
  "mach_remark":"ooooo",
  "mach_wanip":"xxxx",
  "mach_lanip":"ooooo",
  "check_connection_info": 1,
  "connection_info": "[WARNING] xxx connection not successful"
}
```

**03-02** modify information about machine mach_id
```
[POST] /v1/machines/:mach_id/
```

Example Request Body
```
{
  "mach_id":"old mach_id", 
  "mach_name":"new name",
  "mach_mac_address":"new address",
  "mach_connect_type":"new connect type",
  "mach_connect_mode":"TAP",
  "mach_lng": "23",
  "mach_lat": "23",
  "mach_descr":"new descr",
  "mach_country":"new country",
  "mach_city":"new city",
  "mach_sn":"new sn",
  "mach_remark":"ooooo"
}
```

Example Response body  
```json
{
  "old mach_id": {
    "mach_connBy": "None", 
    "mach_status": "On-Line",
    "mach_id":"old mach_id",
    "mach_name":"new mach_name",
    "mach_sn":"new sn",
    "mach_lng": "23",
    "mach_lat": "23",
    "mach_descr":"new descr",
    "mach_mac_address":"new address",
    "mach_connect_type":"new connect type",
    "mach_connect_mode":"TAP",
    "mach_country":"new country",
    "mach_city":"new city",
    "mach_remark":"new remark",
    "mach_wanip":"xxxx",
    "mach_lanip":"ooooo"
  }
}
```

**03-03** delete machine about mach_id
```
[DELETE] /v1/machines/:mach_id
```

Example Response Body
```
{
  "message":"ok"
}
```

**04-01** connect machines of mach_id
```
[GET] /v1/machines/:mach_id/connect/
```

```
[GET] /v1/machines/demo_mach_xxxx/connect/
```

Example Response body  
```json
{
  "demo_mach_xxxx": {
    "mach_connBy": "felixliu@oringnet.com", 
    "mach_status": "Change to Connected",
    "mach_wanip":"211.75.8.115",
    "mach_lanip":"192.168.10.8",
    "mach_id": "demo_mach_xxxx"
  }
}
```

**04-02** disconnect machines of mach_id

```
[GET] /v1/machines/:mach_id/disconnect/
```

```
[GET] /v1/machines/demo_mach_xxxx/disconnect/
```

Example Response body  
```json
{
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_wanip":"",
    "mach_lanip":"",
    "mach_id": "demo_mach_xxxx"
  }
}
```

**05-01** Get all of devices from machines of mach_id
```
[GET] /v1/machines/:mach_id/devices/
```

Example Response Body
```
{
  "device_id_1":{
    "device_name" : "demo_device",
    "device_ip" : "192.168.10.1",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for PLC",
    "device_type":"PLC",
    "device_proto":"9999",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_2":{
    "device_name" : "demo_camera",
    "device_ip" : "192.168.10.2",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for camera",
    "device_type":"IPCAM",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_3":{
    "device_name" : "demo_camera",
    "device_ip" : "192.168.10.2",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for HMI",
    "device_type":"HMI",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**05-02** Add a devices from machines of mach_id
```
[POST] /v1/machines/:mach_id/devices/
```

Example Request Body
```
{
  "device_name" : "new_device",
  "device_ip" : "192.168.10.3",
  "device_mask":"255.255.255.0",
  "device_descr":"Description for new device",
  "device_type":"HMI",
  "device_proto":"8888",
  "mach_id" : "SkS5_t9PM"
}
```

Example Response body
```json
{
  "device_id_from_PaaS":{
    "device_name" : "new_device",
    "device_ip" : "192.168.10.3",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for new device",
    "device_type":"HMI",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**06-01** Get devices_id of devices from machines of mach_id
```
[GET] /v1/machines/:mach_id/devices/:device_id/
```

Example Response Body
```
{
  "device_id":{
    "device_name" : "deivce name",
    "device_ip" : "192.168.10.3",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for get devices id deivce",
    "device_type":"HMI",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**06-02** modify devices_id of devices from machines of mach_id
```
[POST] /v1/machines/:mach_id/devices/:device_id/
```

Example Request Body
```
{
  "device_name" : "modify_device_name",
  "device_ip" : "modify_ip",
  "device_mask":"modify_mask",
  "device_descr":"Description for modify device",
  "device_type":"PC",
  "device_proto":"8888",
  "device_id": "device_id",
  "mach_id" : "SkS5_t9PM"
}
```

Example Response body
```json
{
  "device_id":{
    "device_name" : "modify_device_name",
    "device_ip" : "modify_ip",
    "device_mask":"modify_mask",
    "device_descr":"Description for modify device",
    "device_type":"PC",
    "device_proto":"8888",
    "device_id": "device_id",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**06-03** delete devices_id of devices from machines of mach_id
```
[DELETE] /v1/machines/:mach_id/devices/:device_id/
```

Example Response body
```json
{
  "message":"ok"
}
```

**07-01** login and redirect to PaaS for Oauth 2.0
```
[GET] /login
```

Example Response body
```json
redirect to index.html
```

**07-02** logout and redirect to MagiConnet home page
```
[GET] /logout
```

Example Response body
```json
redirect to home.html
```

**08-01** Get machine log of mach_id (level include:INFO, WARNING, ERROR, CRITICAL. machine log include below 5 action or more)
```
[GET] /v1/machines/:mach_id/logs/
```

Example Response Body
```
{
  "2017-12-14 23:36:22.305": {
    "timestamp": "2017-12-14 23:36:22.305",
    "level" : "INFO",
    "action": "add",
    "msg": "add by plutolin@oringnet.com"
  },
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO",
    "action": "connect",
    "msg": "connect by plutolin@oringnet.com"
  },
  "2017-12-15 09:37:22.305": {
    "timestamp": "2017-12-15 09:37:22.305",
    "level" : "INFO",
    "action": "disconnect",
    "msg": "disconnect by plutolin@oringnet.com"
  },
  "2017-12-15 10:37:22.305": {
    "timestamp": "2017-12-15 10:37:22.305",
    "level" : "INFO",
    "action": "updata",
    "msg": "update by plutolin@oringnet.com"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO",
    "action": "delete",
    "msg": "delete by felixliu@oringnet.com"
  }
}
```

**08-02** Download machine log of mach_id
```
[GET] /v1/machines/:mach_id/logs/download/
```

Example Response Body
```
Download the filename of last timestamp
example: mach_id_Log_2017-12-15_11:37:22.305.tar
```

**08-03** Get filter machine log of mach_id
```
[GET] /v1/machines/:mach_id/logs?level=info&action=connect&start=YYYYMMDDhhmmss&end=YYYYMMDDhhmmss/
```

Example Response Body
```
{
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO",
    "action": "connect",
    "msg": "connect by plutolin@oringnet.com"
  }
}7
```

**09-01** Get News of MagiConnect (level include:INFO, CRITICAL. MagiConnect system include below 4 action or more)
```
[GET] /v1/news/
```

Example Response Body
```
{
  "2017-12-14 23:36:22.305": {
    "timestamp": "2017-12-14 23:36:22.305",
    "level" : "INFO",
    "action": "release",
    "msg": "release new feature xxx at 2017-12-12 00:00:00"
  },
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO",
    "action": "fix",
    "msg": "bug fix xxx feature at 2017-12-13 00:00:00"
  },
  "2017-12-15 09:37:22.305": {
    "timestamp": "2017-12-15 09:37:22.305",
    "level" : "INFO",
    "action": "alarm",
    "msg": "system alarm xxxxx event"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO",
    "action": "maintain",
    "msg": "system maintain start at 2017-12-21 00:00:00"
  }
}
```


**09-02** Download News of MagiConnect
```
[GET] /v1/news/download/
```

Example Response Body
```
Download the filename of last timestamp
example: News_2017-12-15_11:37:22.305.tar
```

**09-03** Get filter News of MagiConnect system
```
[GET] /v1/news?level=info&action=release&start=YYYYMMDDhhmmss&end=YYYYMMDDhhmmss/
```

Example Response Body
```
{
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO",
    "action": "release",
    "msg": "release new feature xxx"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO",
    "action": "release",
    "msg": "release new feature xxx"
  }
}
```

**10-01** Register PC utility tool for connection use.
```
[GET] /v1/utility/register/
```

Example Response Body
```
{
  "id":"uRf79t2ZR"
}
```

**10-02** Check PC utility tool connection status.
```
[GET] /v1/utility/
```

Example Response Body
```
{
  "user_status":"On-Line"
}
```

**10-03** Download PC user utility tool
```
[GET] /v1/utility/download/
```

Example Response Body
```
Get magiConnectSetup.exe for windows 64 bits
```

**11-01** Download MagiConnect user Guide
```
[GET] /v1/guide/download/
```

Example Response Body
```
Get MagiConnect_User_Guide.pdf
```

**12-01** Check User seen already flag
```
[GET] /v1/machines/:mach_id/check_connection_info
```

Example Response Body
```
{
  "check_connection_info": 1
}
```