## Server info
- origin: `http://211.75.8.115:18085/api`  


## Overview

**01-01** Get account info from PaaS
```
[GET] /v1/account_info/
```
Response body  
```json
{
    "acc_name": "OringDemo", 
    "user_name": "FelixLiu", 
    "acc_mail": "Felixliu@oringnet.com", 
    "acc_identity": "administrator"
}
```
**02-01** Get all of machines from this account 
```
[GET] /v1/machines/
```
Response body  
```json
{
  "demo_mach_gateway": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "SkS5_t9PM", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0"
  }
}
```
**02-02** Add machines   
```
[POST] /v1/machines/ 
```

Example Request Body  
xxxx
```
{
  "mach_name":"xxxx"
	"mach_mac_address":"xxxx"
	"mach_connect_type":"xxxx"
	"mach_latitude_longitude":"xxxx"
	"mach_descr":"xxxx"
	"mach_country":"xxxx"
	"mach_city":"xxxx"
	"mach_sn":"xxxx"
}
```
**02-01** Get all of machines from this account   
```
[GET] /v1/machines/ 
[GET] /devices/:device-id
```


### 03-01 List devices
`[GET]` `/devices?name=my-device`  
Request query  
- name: find device by name

Response body  
```json
{
  "result": {
    "ok": true
  },
  "data": [
    {
      "id": "device-01",
      "name": "my-device-01",
      "type": "type-01",
    },
    {
      "id": "device-01",
      "name": "my-device-01",
      "type": "type-01",
    }
  ]
}
```


### 01-02 Create a device
`[POST]` `/devices`  
Request body  
```json
{
  "name": "my-device-03",
  "type": "type-03",
}
```

Response body  
```json
{
  "result": {
    "ok": true
  },
  "data": {
    "id": "device-03",
    "name": "my-device-03",
    "type": "type-03",
  }
}
```


### 01-02 Create a device
`[POST]` `/devices/:device-id`  
Request parameters  
```
device-id: the device id
```

Response body  
```json
{
  "result": {
    "ok": true
  },
  "data": {
    "id": "device-04",
    "name": "my-device-04",
    "type": "type-04",
  }
}
```