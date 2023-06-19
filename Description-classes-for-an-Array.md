# Array Desc
- dimensionDescs : description for dimensions of the array
- attributeDescs : description for attributes of the array


***

# Dimension Desc

Description for dimensions of the array
- Inherits std::vector<std::shared_ptr\<dimensionDesc\>>

## Member variables

| type | name | notes |
| ---  | ---  | ---   |
| dimensionId | id | |
| std::string | name_ | |
| dimension_type | start_ | |
| dimension_type | end_ | |
| position_t | chunkSize_ | |
| position_t | blockSize_ | |

***

# Attribute Desc

Description for attributes of the array
- Inherits std::vector<std::shared_ptr\<attributeDesc\>>

## Member variables

| type | name | notes |
| ---  | ---  | ---   |
| attributeId | id_ | |
| std::string | name_ | |
| dataType | dataType_| |
| [paramType](#Attribute-Parameters) | optionalParams_ | |
| size_t | typeSize_ | |
| int | compType_ | compression chunk type, default:NONE |
| materializedType | matType_ |	materialized chunk type, default:flatten |


## Attribute Parameters
paramType = std::map<std::string, std::string>


