**# DB Data API**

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

> Array of: `{ 'id': int, 'name': string, 'accomodation_type': string, 'start_hour': string, 'end_hour': string, 'lat_1': float, 'long_1': float, 'lat_2': float, 'long_2': float, 'path_to': string, 'path_from': string, 'time': float, 'path_length': float, 'path_difficulty': string, 'shop_enum': string, 'type': string, 'address': int
}`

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

Body request: `{
 'context': {
              'comune': string,
              'comune.original': string,
              'checkin': string,
              'checkin.original': string,
              'subject': string,
              'subject.original': string,
              'class_to': string,
              'class_to.original': string,
              'stop': string,
              'stop.original': string,
              'comune_from': string,
              'comune_from.original': string,
              'comune_to': string,
              'comune_to.original': string,
              'class_from': string,
              'class_from.original': string,
              'region': string,
              'region.original': string,
              'poi_activity_from': string,
              'poi_activity_from.original': string,
              'poi_activity_to': string,
              'poi_activity_to.original': string,
              'path_number': string,
              'path_number.original': string,
              'information': string,
              'information.original': string,
              'shop_enum': string,
              'shop_enum.original': string,
              'order': string,
              'order.original': string,
              'path_difficulty': string,
              'path_difficulty.original': string,
              'info_equipment': string,
              'info_equipment.original': string,
              'type_period': string,
              'type_period.original': string,
              'ordinal': int,
              'ordinal.original': int,
              'type': string,
              'type.original': string
            },
  'request_parameters': {
                          'ordinal': int,
                          'type': string,
                          'intentName': string
                        }
}`

Response: 200

> `{"fulfillmentMessages": [{"text": {"text": ["Search is saved successfully!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["The search is already saved!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["No search found to save!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

**POST** /myda_data_layer/search/

Body request:

`{'type': string, 'ordinal': int, 'Info': string, 'number': int, 'Class': string, 'DifficultyActivityPath': string, 'ShopEnum': string, 'intentName': string}`

Response: 200

>`{"fulfillmentMessages": [{"text": {"text": ["The search is successfully deleted!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["The result is successfully deleted!"]}}]}` 

> `{"fulfillmentMessages": [{"text": {"text": ["Search table is empty"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Result table is empty"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["Search not found!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Result not found!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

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

