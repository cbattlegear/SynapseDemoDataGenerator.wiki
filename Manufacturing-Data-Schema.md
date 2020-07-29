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
|**VoltageTest**|bit|Boolean of pass or no pass|
|**SoftwareTest**|bit|Boolean of pass or no pass|
|**PowerCycleTest**|bit|Boolean of pass or no pass|
|**ClimateReadingTest**|bit|Boolean of pass or no pass|
|**ReportMeasurementsTest**|bit|Boolean of pass or no pass|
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
|**Temperature**|Float|Decimal integer (34.1, 62.2)|
|**TemperatureSetPointCool**|Int|Whole Number|
|**TemperatureSetPointHeat**|Int|Whole Number|
|**Humidity**|Float|Decimal integer (34.1, 62.2)|
|**LocationTemperature**|Float|Decimal integer (34.1, 62.2)|
|**LocationHumidity**|Float|Decimal integer (34.1, 62.2)|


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