### Device Manufacturing
| FieldName | Data Type | Description |
|------|------|------|
|**DeviceId**|Integer|Sequential Id Number|
|**SerialNumber**|String|Alphanumberic String|
|**SchematicId**|Int|Number|
|**FactoryLine**|Int|Number|
|**BatchNumber**|Int|Number|
|**BuildStart**|DateTime|Date/Time of Account creation|
|**BuildEnd**|DateTime|Date/Time of Account creation|

### Quality Control
| FieldName | Data Type | Description |
|------|------|------|
|**DeviceId**|Integer|Sequential Id Number|
|**Test1**|bit|Boolean of pass or no pass|
|**Test2**|bit|Boolean of pass or no pass|
|**Test3**|bit|Boolean of pass or no pass|
|**Test4**|bit|Boolean of pass or no pass)|
|**Test5**|bit|Boolean of pass or no pass|
|**QcPass**|bit|Boolean of pass or no pass|

### Schematic Info
| FieldName | Data Type | Description |
|------|------|------|
|**SchematicId**|Integer|Sequential Id Number|
|**SchematicVersion**|Float|Decimal integer (1.0, 1.1, 1.2)|
|**DeviceModel**|String|Alphanumeric Model Number|
|**TemperatureSensor**|String|Alphanumeric Model Number|
|**Processor**|String|Alphanumeric Model Number|
|**SchematicStart**|DateTime|Date/Time of Account creation|
|**SchematicEnd**|DateTime|Date/Time of Account creation|

### Device Operational Metrics
| FieldName | Data Type | Description |
|------|------|------|
|**DeviceId**|Integer|Sequential Id Number|
|**Timestamp**|DateTime|Date/Time of Account creation| 
|**TemperatureIndoor**|Float|Decimal integer (34.1, 62.2)|
|**TemperatureOutdoor**|Float|Decimal integer (34.1, 62.2)|
|**HumidityIndoor**|Float|Decimal integer (34.1, 62.2)|
|**HumidityOutdoor**|Float|Decimal integer (34.1, 62.2)|

### Measurement External Controls
| FieldName | Data Type | Description |
|------|------|------|
|**Timestamp**|DateTime|Date/Time of Account creation|
|**DatasourceId**|Int|Number|
|**DeviceId**|Integer|Sequential Id Number|
|**Temperature**|Float|Decimal integer (34.1, 62.2)|
|**Humidity**|Float|Decimal integer (34.1, 62.2)|

### External Control Sources
| FieldName | Data Type | Description |
|------|------|------|
|**DatasourceId**|Sequential Id Number|
|**SourceName**|String|Alphanumeric Company/Org Name|
|**TemperatureSD**|Float|Decimal integer (1.0)|
|**HumiditySD**|Float|Decimal integer (1.0)|


### User Accounts
| FieldName | Data Type | Description |
|------|------|------|
|**AccountId**|Integer|Sequential Id Number|
|**FirstName**|String|Alphabetic First Name|
|**LastName**|String|Alphabetic Last Name|
|**Email**|String|Structured as FirstName.LastName@domain.tld|
|**Password**|String|Format as Encrypted String|
|**CreateDate**|DateTime|Date/Time of Account creation|

### User Locations
| FieldName | Data Type | Description |
|------|------|------|
|**LocationId**|Integer|Sequential Id Number|
|**AccountId**|Integer|Sequential Id Number|
|**Latitude**|Decimal|Latitude Geo Coordinate|
|**Longitude**|Decimal|Longitude Geo Coordinate|
|**CreateDate**|DateTime|Date/Time of Account creation|

### Device Registrations
| FieldName | Data Type | Description |
|------|------|------|
|**RegistrationId**|Integer|Sequential Id Number|
|**DeviceId**|Integer|Sequential Id Number|
|**AccountId**|Integer|Sequential Id Number|
|**LocationId**|Integer|Sequential Id Number|
|**RegistrationDate**|DateTime|Date/Time of Account creation|