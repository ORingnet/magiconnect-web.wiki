## Server info
- origin: `http://211.75.8.115:18087/api`  


## Overview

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
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  }
}
```
**02-02** Add machines   
```
[POST] /v1/machines/ 
```

Example Request Body
```
{
  "mach_id":"I am uniqueness", 
  "mach_name":"xxxx",
  "mach_mac_address":"xxxx",
  "mach_connect_type":"xxxx",
  "mach_LngLat":"xxxx",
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
  "demo_mach_gateway": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "Off-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  }
}
```

**02-03** filter machines   
```
[POST] /v1/machines?mach_connBy=felixliu@oringnet&mach_status=Off-Line
```
```
[POST] /v1/machines?mach_name=mach_test_1&mach_country=taiwan
```
```
[POST] /v1/machines?mach_name=xxx&mach_connBy=xxx&mach_status=xxx&mach_mac_address=xxx&mach_LngLat=xxx&mach_descr=xxx&mach_country=xxx&mach_city=xxx&mach_remark=xxx
```

Example Request Body
```
{
  "mach_name":None,
  "mach_connBy": "felixliu@oringnet", 
  "mach_status": "Off-Line", 
  "mach_mac_address":None,
  "mach_LngLat":None,
  "mach_descr":None,
  "mach_country":None,
  "mach_city":None,
  "mach_remark":None
}
```

Example Response body  
```json
{
  "demo_mach_gateway": {
    "mach_connBy": "felixliu@oringnet", 
    "mach_status": "Off-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_oooo": {
    "mach_connBy": "felixliu@oringnet", 
    "mach_status": "Off-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "felixliu@oringnet", 
    "mach_status": "Off-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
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
  "mach_id":"I am uniqueness", 
  "mach_name":"xxxx",
  "mach_mac_address":"xxxx",
  "mach_connect_type":"xxxx",
  "mach_LngLat":"xxxx",
  "mach_descr":"xxxx",
  "mach_country":"xxxx",
  "mach_city":"xxxx",
  "mach_sn":"xxxx",
  "mach_remark":"ooooo"
}
```

**03-02** modify information about machine mach_id
```
[POST] /v1/machines/:mach_id
```

Example Request Body
```
{
  "mach_id":"old mach_id", 
  "mach_name":"new name",
  "mach_mac_address":"new address",
  "mach_connect_type":"new connect type",
  "mach_LngLat":"new Lng & Lat",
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
  "demo_mach_gateway": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id":"old mach_id",  
    "mach_mac_address":"new address",
    "mach_connect_type":"new connect type",
    "mach_LngLat":"new Lng & Lat",
    "mach_descr":"new descr",
    "mach_country":"new country",
    "mach_city":"new city",
    "mach_sn":"new sn",
    "mach_remark":"new ooooo"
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
  "demo_mach_gateway": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  }
}
```

**04-01** connect machines of mach_id
```
[GET] /v1/machines/:mach_id/connect
```

Example Response body  
```json
{
  "demo_mach_gateway": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "felixliu@oringnet.com", 
    "mach_status": "Change to Connected", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  }
}
```

**04-02** disconnect machines of mach_id
```
[GET] /v1/machines/:mach_id/disconnect
```

Example Response body  
```json
{
  "demo_mach_gateway": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "back to None", 
    "mach_status": "Change to Disconnect", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx",
    "mach_remark":"ooooo"
  }
}
```

**05-01** Get all of devices from machines of mach_id
```
[GET] /v1/machines/:mach_id/devices
```

Example Response Body
```
{
  "device_id_1":{
    "device_name" : "demo_device",
    "device_ip" : "192.168.0.1",
    "device_mask":"255.255.255.0",
    "device_descr":"Demo For MagiConnect",
    "device_info":"Info for demo device",
    "device_proto":"9999",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_2":{
    "device_name" : "demo_camera",
    "device_ip" : "192.168.0.2",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for camera",
    "device_info":"Info for camera",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**05-02** Add a devices from machines of mach_id
```
[POST] /v1/machines/:mach_id/devices
```

Example Request Body
```
{
  "device_name" : "new_device",
  "device_ip" : "192.168.0.3",
  "device_mask":"255.255.255.0",
  "device_descr":"Description for new device",
  "device_info":"Info for new device",
  "device_proto":"8888",
  "mach_id" : "SkS5_t9PM"
}
```

Example Response body
```json
{
  "device_id_1":{
    "device_name" : "demo_device",
    "device_ip" : "192.168.0.1",
    "device_mask":"255.255.255.0",
    "device_descr":"Demo For MagiConnect",
    "device_info":"Info for demo device",
    "device_proto":"9999",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_2":{
    "device_name" : "demo_camera",
    "device_ip" : "192.168.0.2",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for camera",
    "device_info":"Info for camera",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_3_by_backend_give":{
    "device_name" : "new_device",
    "device_ip" : "192.168.0.3",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for new device",
    "device_info":"Info for new device",
    "device_proto":"8888",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**06-01** Get devices_id of devices from machines of mach_id
```
[GET] /v1/machines/:mach_id/devices/:device_id
```

Example Response Body
```
{
  "device_name" : "demo_device",
  "device_ip" : "192.168.0.1",
  "device_mask":"255.255.255.0",
  "device_descr":"Demo For MagiConnect",
  "device_info":"Info for demo device",
  "device_proto":"9999",
  "device_id": "device_id",
  "mach_id" : "SkS5_t9PM"
}
```

**06-02** modify devices_id of devices from machines of mach_id
```
[POST] /v1/machines/:mach_id/devices/:device_id
```

Example Request Body
```
{
  "device_name" : "modify_device_name",
  "device_ip" : "modify_ip",
  "device_mask":"modify_mask",
  "device_descr":"Description for modify device",
  "device_info":"Info for modify device",
  "device_proto":"8888",
  "device_id": "device_id",
  "mach_id" : "SkS5_t9PM"
}
```

Example Response body
```json
{
  "device_id_1":{
    "device_name" : "demo_device",
    "device_ip" : "192.168.0.1",
    "device_mask":"255.255.255.0",
    "device_descr":"Demo For MagiConnect",
    "device_info":"Info for demo device",
    "device_proto":"9999",
    "device_id": "device_id_1",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_2":{
    "device_name" : "demo_camera",
    "device_ip" : "192.168.0.2",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for camera",
    "device_info":"Info for camera",
    "device_proto":"8888",
    "device_id": "device_id_2",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id":{
    "device_name" : "modify_device_name",
    "device_ip" : "modify_ip",
    "device_mask":"modify_mask",
    "device_descr":"Description for modify device",
    "device_info":"Info for modify device",
    "device_proto":"8888",
    "device_id": "device_id",
    "mach_id" : "SkS5_t9PM"
  }
}
```

**06-03** delete devices_id of devices from machines of mach_id
```
[DELETE] /v1/machines/:mach_id/devices/:device_id
```

Example Response body
```json
{
  "device_id_1":{
    "device_name" : "demo_device",
    "device_ip" : "192.168.0.1",
    "device_mask":"255.255.255.0",
    "device_descr":"Demo For MagiConnect",
    "device_info":"Info for demo device",
    "device_proto":"9999",
    "device_id": "device_id_1",
    "mach_id" : "SkS5_t9PM"
  },
  "device_id_2":{
    "device_name" : "demo_camera",
    "device_ip" : "192.168.0.2",
    "device_mask":"255.255.255.0",
    "device_descr":"Description for camera",
    "device_info":"Info for camera",
    "device_proto":"8888",
    "device_id": "device_id_2",
    "mach_id" : "SkS5_t9PM"
  }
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

**08-01** Get machine log of mach_id (machine log include below 5 action or more)
```
[GET] /v1/machines/:mach_id/logs
```

Example Response Body
```
{
  "2017-12-14 23:36:22.305": {
    "timestamp": "2017-12-14 23:36:22.305",
    "level" : "INFO"
    "action": "add", 
    "msg": "add by plutolin@oringnet.com"
  },
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO"
    "action": "connect", 
    "msg": "connect by plutolin@oringnet.com"
  },
  "2017-12-15 09:37:22.305": {
    "timestamp": "2017-12-15 09:37:22.305",
    "level" : "INFO"
    "action": "disconnect", 
    "msg": "disconnect by plutolin@oringnet.com"
  },
  "2017-12-15 10:37:22.305": {
    "timestamp": "2017-12-15 10:37:22.305",
    "level" : "INFO"
    "action": "updata", 
    "msg": "update by plutolin@oringnet.com"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO"
    "action": "delete", 
    "msg": "delete by felixliu@oringnet.com"
  }
}
```

**08-02** Download machine log of mach_id
```
[GET] /v1/machines/:mach_id/logs/download
```

Example Response Body
```
Download the filename of last timestamp
example: Log_2017-12-15_11:37:22.305.tar
```

**08-03** Get filter machine log of mach_id
```
[GET] /v1/machines/:mach_id/logs?level=info&action=connect&start=YYYYMMDDhhmmss&end=YYYYMMDDhhmmss
```

Example Response Body
```
{
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO"
    "action": "connect", 
    "msg": "connect by plutolin@oringnet.com"
  }
}
```

**09-01** Get account notes of acc_mail (account notes include below 2 action or more)
```
[GET] /v1/account_info/:acc_mail/notes
```

Example Response Body
```
{
  "2017-12-14 23:36:22.305": {
    "timestamp": "2017-12-14 23:36:22.305",
    "level" : "INFO"
    "action": "login", 
    "msg": "plutolin@oringnet.com login"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO"
    "action": "logout", 
    "msg": "plutolin@oringnet.com logout"
  }
}
```

**09-02** Download account notes of acc_mail
```
[GET] /v1/account_info/:acc_mail/notes/download
```

Example Response Body
```
Download the filename of last timestamp
example: Note_2017-12-15_11:37:22.305.tar
```

**09-03** Get filter account notes of acc_mail
```
[GET] /v1/account_info/:acc_mail/notes?level=info&action=login&start=YYYYMMDDhhmmss&end=YYYYMMDDhhmmss
```

Example Response Body
```
{
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO"
    "action": "login", 
    "msg": "plutolin@oringnet.com login"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO"
    "action": "login", 
    "msg": "plutolin@oringnet.com login"
  }
}
```

**09-04** Add account notes of acc_mail
```
[POST] /v1/account_info/:acc_mail/notes
```

Example Request Body
```
{
  "timestamp" : "2017-12-15 01:13:22.305",
  "level" : "INFO",
  "action": "UserInput",
  "msg": "test user input"
}
```

Example Response Body
```
{
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO"
    "action": "login", 
    "msg": "plutolin@oringnet.com login" 
  },
  "2017-12-15 01:13:22.305": {
    "timestamp" : "2017-12-15 01:13:22.305",
    "level" : "INFO",
    "action": "UserInput",
    "msg": "test user input"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO"
    "action": "login", 
    "msg": "plutolin@oringnet.com login",
  }
}
```

**10-01** Get News of MagiConnect (MagiConnect system include below 4 action or more)
```
[GET] /v1/news
```

Example Response Body
```
{
  "2017-12-14 23:36:22.305": {
    "timestamp": "2017-12-14 23:36:22.305",
    "level" : "INFO"
    "action": "release", 
    "msg": "release new feature xxx at 2017-12-12 00:00:00"
  },
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO"
    "action": "fix", 
    "msg": "bug fix xxx feature at 2017-12-13 00:00:00"
  },
  "2017-12-15 09:37:22.305": {
    "timestamp": "2017-12-15 09:37:22.305",
    "level" : "INFO"
    "action": "alarm", 
    "msg": "system alarm xxxxx event"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO"
    "action": "maintain", 
    "msg": "system maintain start at 2017-12-21 00:00:00"
  }
}
```


**10-02** Download News of MagiConnect
```
[GET] /v1/news/download
```

Example Response Body
```
Download the filename of last timestamp
example: News_2017-12-15_11:37:22.305.tar
```

**10-03** Get filter News of MagiConnect system
```
[GET] /v1/news?level=info&action=release&start=YYYYMMDDhhmmss&end=YYYYMMDDhhmmss
```

Example Response Body
```
{
  "2017-12-14 23:37:22.305": {
    "timestamp": "2017-12-14 23:37:22.305",
    "level" : "INFO"
    "action": "release", 
    "msg": "release new feature xxx"
  },
  "2017-12-15 11:37:22.305": {
    "timestamp": "2017-12-15 11:37:22.305",
    "level" : "INFO"
    "action": "release", 
    "msg": "release new feature xxx"
  }
}
```