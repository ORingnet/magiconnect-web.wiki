## Server info
- origin: `http://211.75.8.115:18085/api`  


## Overview

**01-01** List devices  
```
[GET] /devices?name=my-device
```
**01-02** Create a device  
```
[POST] /devices
```
**02-01** Get a device  
```
[GET] /devices/:device-id
```


### 01-01 List devices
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