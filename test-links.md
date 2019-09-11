# Contents:
- [Basic_Details](basic_details)
- [Advanced_Details](advanced_details)

# Tables:

## Basic_Details
Stores basic details of a vessel

| column_name | column_type | column_default | column_comment|
|:-----------|:-----------|:-----------|:-----------|
| callsign | varchar(80) | NULL | |
| CreatedDate | timestamp | CURRENT_TIMESTAMP | |
| FID | varchar(40) | NULL | |
| imo | int(10) unsigned | NULL | |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP | |
| mmsi | int(10) unsigned | NULL | Unique international identifier for the tracking device ,  used for AIS devices|
| vessel_name | varchar(80) | NULL | |



## Advanced_Details
Stores more advanced details

| column_name | column_type | column_default | column_comment|
|:-----------|:-----------|:-----------|:-----------|
| flag_country | varchar(80) | NULL | |
| flag_code | int(10) unsigned | NULL | |
| from_longitude | float(10 , 8) | NULL | |
| from_latitude | float(10 , 8) | NULL | |
| length | int(10) unsigned | NULL | |
| vessel_class | char(2) | NULL | |
| vessel_type | varchar(40) | NULL | |
| width | int(10) unsigned | NULL | |
