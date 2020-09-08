# DB Data API

**GET** /myda_data_layer/result/

GET parameters:
* name
* accomodation_type
* start_hour
* end_hour
* lat_1
* long_1
* lat_2
* long_2
* path_to
* path_from
* time
* path_length
* path_difficulty
* shop_enum
* type

Response: 200

> Array of: 
```json
{ 
  "id": int, 
  "name": string, 
  "accomodation_type": string, 
  "start_hour": string, 
  "end_hour": string, 
  "lat_1": float, 
  "long_1": float, 
  "lat_2": float, 
  "long_2": float,
  "path_to": string, 
  "path_from": string, 
  "time": float, 
  "path_length": float, 
  "path_difficulty": string, 
  "shop_enum": string, 
  "type": string, 
  "address": int
}
```

**POST** /myda_data_layer/result/

Body request: `{ 'name': string, 'accomodation_type': string, 'start_hour': string, 'end_hour': string, 'lat_1': float, 'long_1': float, 'lat_2': float, 'long_2': float, 'path_to': string, 'path_from': string, 'time': float, 'path_length': float, 'path_difficulty': string, 'shop_enum': string, 'type': string, 'address': int
}`

Response: 201

> `{ 'name' : string, 'accomodation_type': string, 'start_hour': string, 'end_hour': string, 'lat_1': float, 'long_1': float, 'lat_2': float, 'long_2': float, 'path_to': string, 'path_from': string, 'time': float, 'path_length': float, 'path_difficulty': string, 'shop_enum': string, 'type': string, 'address': int
}`

**DELETE** /myda_data_layer/result/{id}/

Response:

> 204 

> 404 `{
  "detail": "Not found."
}`


**GET** /myda_data_layer/search/

GET parameters:
* subject
* checkin
* city
* comune_from
* comune_to
* class_to
* class_from
* region
* poi_activity_from
* poi_activity_to
* path_number
* information
* shop_enum
* order
* path_difficulty
* info_equipment
* time_period
* type
* ordinal

Response: 200

> Array of `{'id': int, 'subject': string, 'checkin': string, 'city': string, 'comune_from': string, 'comune_to': string, 'class_to': string, 'class_from': string, 'region': string, 'poi_activity_from': string, 'poi_activity_to': string, 'path_number': string, 'information': string, 'shop_enum': string, 'order': string, 'path_difficulty': string, 'info_equipment': string, 'time_period': string, 'type': 'search', 'ordinal': string}`

**POST** /myda_data_layer/search/

Body request: `{'subject': string, 'checkin': string, 'city': string, 'comune_from': string, 'comune_to': string, 'class_to': string, 'class_from': string, 'region': string, 'poi_activity_from': string, 'poi_activity_to': string, 'path_number': string, 'information': string, 'shop_enum': string, 'order': string, 'path_difficulty': string, 'info_equipment': string, 'time_period': string, 'type': 'search', 'ordinal': string}`

Response: 201

>`{'id': int, 'subject': string, 'checkin': string, 'city': string, 'comune_from': string, 'comune_to': string, 'class_to': string, 'class_from': string, 'region': string, 'poi_activity_from': string, 'poi_activity_to': string, 'path_number': string, 'information': string, 'shop_enum': string, 'order': string, 'path_difficulty': string, 'info_equipment': string, 'time_period': string, 'type': 'search', 'ordinal': string}`

**DELETE** /myda_data_layer/search/{id}/

Response:

> 204 

> 404 `{
  "detail": "Not found."
}`

**GET** /myda_data_layer/address/

GET parameters:
* Street
* City
* Number
* Province

Response: 200

> Array of: `{'id': int, 'city': string, 'street': string, 'number': string, 'province': string
  }`

**GET** /myda_data_layer/result/{id}/

Response: 200

> `{'id': int, 'city': string, 'street': string, 'number': string, 'province': string
  }`

**POST** /myda_data_layer/address/

Body request: `{'city': string, 'street': string, 'number': string, 'province': string}`

Response: 201

> `{'id': int, 'city': string, 'street': string, 'number': string, 'province': string
  }`

**DELETE** /myda_data_layer/address/{id}/

Response:

> 204 

> 404 `{
  "detail": "Not found."
}`

