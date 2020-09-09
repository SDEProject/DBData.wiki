# DB Data API

**GET** /myda_data_layer/result/

GET parameters:

```json
{
  "name": "",
  "accomodation_type": "",
  "start_hour": "",
  "end_hour": "",
  "lat_1": 0.0,
  "long_1": 0.0,
  "lat_2": 0.0,
  "long_2": 0.0,
  "path_to": "", 
  "path_from": "", 
  "time": 0.0, 
  "path_length": 0.0,
  "path_difficulty": "",  
  "shop_enum": "", 
  "type": "",
  "user_id": "",  
}
```

Response: **200**

Array of: 

```json
{ 
  "id": 0, 
  "name": "", 
  "accomodation_type":"", 
  "start_hour": "", 
  "end_hour": "", 
  "lat_1": 0.0, 
  "long_1": 0.0, 
  "lat_2": 0.0, 
  "long_2": 0.0,
  "path_to": "", 
  "path_from": "", 
  "time": 0.0, 
  "path_length": 0.0, 
  "path_difficulty": "", 
  "shop_enum": "", 
  "type": "", 
  "user_id": "",
  "address": 0
}
```

**POST** /myda_data_layer/result/

Body request: 

```json
{ 
  "name": "", 
  "accomodation_type": "", 
  "start_hour": "", 
  "end_hour": "", 
  "lat_1": 0.0, 
  "long_1": 0.0, 
  "lat_2": 0.0, 
  "long_2": 0.0, 
  "path_to": "", 
  "path_from": "", 
  "time": 0.0, 
  "path_length": 0.0, 
  "path_difficulty": "", 
  "shop_enum": "", 
  "type": "", 
  "user_id": "",
  "address": 0
}
```

Response: **201**

```json
{ 
  "name": "", 
  "accomodation_type": "", 
  "start_hour": "", 
  "end_hour": "", 
  "lat_1": 0.0, 
  "long_1": 0.0, 
  "lat_2": 0.0, 
  "long_2": 0.0, 
  "path_to": "", 
  "path_from": "", 
  "time": 0.0, 
  "path_length": 0.0, 
  "path_difficulty": "", 
  "shop_enum": "", 
  "type": "", 
  "user_id": "",
  "address": 0
}
```

**DELETE** /myda_data_layer/result/{id}/

Response: **204**

Response: **404**

```json
{
  "detail": "Not found."
}
```


**GET** /myda_data_layer/search/

GET parameters:

```json
{
  "subject": "", 
  "checkin": "", 
  "city": "", 
  "region": "", 
  "poi_activity_from": "", 
  "poi_activity_to": "", 
  "path_number": "", 
  "information": "", 
  "shop_enum": "", 
  "path_difficulty": "", 
  "info_equipment": "", 
  "type": "",
  "user_id": ""
}
```

Response: **200**

Array of:

```json
{
  "id": 0,
  "subject": "", 
  "checkin": "", 
  "city": "", 
  "region": "", 
  "poi_activity_from": "", 
  "poi_activity_to": "", 
  "path_number": "", 
  "information": "", 
  "shop_enum": "", 
  "path_difficulty": "", 
  "info_equipment": "", 
  "type": "",
  "user_id": ""
}
```

**POST** /myda_data_layer/search/

Body request: 

```json
{
  "subject": "", 
  "checkin": "", 
  "city": "", 
  "region": "", 
  "poi_activity_from": "", 
  "poi_activity_to": "", 
  "path_number": "", 
  "information": "", 
  "shop_enum": "", 
  "path_difficulty": "", 
  "info_equipment": "", 
  "type": "",
  "user_id": ""
}
```

Response: 201

```json
{
  "id": 0,
  "subject": "", 
  "checkin": "", 
  "city": "", 
  "region": "", 
  "poi_activity_from": "", 
  "poi_activity_to": "", 
  "path_number": "", 
  "information": "", 
  "shop_enum": "", 
  "path_difficulty": "", 
  "info_equipment": "", 
  "type": "",
  "user_id": ""
}
```

**DELETE** /myda_data_layer/search/{id}/

Response: **204**

Response: **404**

```json
{
  "detail": "Not found."
}
```

**GET** /myda_data_layer/address/

GET parameters:

```json
{
  "street": "",
  "number": "", 
  "city": "", 
  "province": ""
}
```

Response: **200**

Array of: 

```json
{
  "id": 0,
  "street": "",
  "number": "", 
  "city": "", 
  "province": ""
}
```

**GET** /myda_data_layer/result/{id}/

Response: **200**

```json
{
  "id": 0,
  "street": "",
  "number": "", 
  "city": "", 
  "province": ""
}
```

**POST** /myda_data_layer/address/

Body request: 

```json
{
  "street": "",
  "number": "", 
  "city": "", 
  "province": ""
}
```

Response: **201**

```json
{
  "id": 0,
  "street": "",
  "number": "", 
  "city": "", 
  "province": ""
}
```

**DELETE** /myda_data_layer/address/{id}/

Response: **204**

Response: **404**

```json
{
  "detail": "Not found."
}
```
