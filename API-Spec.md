## Server info
- origin: `http://211.75.8.115:18085/api`  


## Overview

**01-01** Get account information from PaaS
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
    "mach_city":"xxxx"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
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
  "mach_sn":"xxxx"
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
    "mach_city":"xxxx"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "None", 
    "mach_status": "Off-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
  }
}
```


**03-01** Get mach_id of machine information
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
  "mach_sn":"xxxx"
}
```

**03-02** modify mach_id of machine information
```
[POST] /v1/machines/:mach_id
```

Example Response Body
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
  "mach_sn":"new sn"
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
    "mach_city":"xxxx"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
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
    "mach_sn":"new sn"
  }
}
```

**03-03** delete mach_id of machine information
```
[DELETE] /v1/machines/:mach_id
```

Example Response Body
```
{
  "msg":"ok"
}
```

**04-01** connect mach_id of machine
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
    "mach_city":"xxxx"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "felixliu@oringnet.com", 
    "mach_status": "Change to Connected", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
  }
}
```

**05-01** disconnect mach_id of machine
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
    "mach_city":"xxxx"
  },
  "demo_mach_oooo": {
    "mach_connBy": "None", 
    "mach_status": "On-Line", 
    "mach_id": "I am uniqueness", 
    "mach_name": "IMG-4312-4G", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
  },
  "demo_mach_xxxx": {
    "mach_connBy": "back to None", 
    "mach_status": "Change to Disconnect", 
    "mach_id": "I am uniqueness", 
    "mach_name": "xxxx", 
    "mach_descr": "IMG-4312-4G, EU Band", 
    "mach_LngLat": "0,0",
    "mach_country":"xxxx",
    "mach_city":"xxxx"
  }
}
```