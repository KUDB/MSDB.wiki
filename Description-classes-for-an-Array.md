# Array Desc

Each array has its description class.

| type | name | notes |
| ---  | ---  | ---   |
| arrayId | id_ | |
| std::string | name_ | |
| [pDimensionDescs](#dimension-desc) | dimDescs_ | description for dimensions of the array |
| [pAttributeDescs](#attribute-desc) | attrDescs_ | description for attributes of the array |

***

# Dimension Desc

Description for dimensions of the array.\


| Implemented in <array/dimensionDesc.h> |
|----------------------------------------|

**dimensionDescs** = std::vector<std::shared_ptr\<dimensionDesc\>>\
**pDimensionDescs** = std::shared_ptr\<dimensionDescs\>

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

Description for attributes of the array.

| Implemented in <array/attributeDesc.h> |
|----------------------------------------|

**attributeDescs** = std::vector<std::shared_ptr\<attributeDesc\>>\
**pAttributeDescs** = std::shared_ptr\<dimensionDescs\>

## Member variables

| type | name | notes |
| ---  | ---  | ---   |
| attributeId | id_ | |
| std::string | name_ | |
| dataType | dataType_| |
| [paramType](#attribute-parameters) | optionalParams_ | |
| size_t | typeSize_ | |
| int | compType_ | compression chunk type, default:NONE |
| materializedType | matType_ |	materialized chunk type, default:flatten |


## Attribute Parameters

| Implemented in <array/attributeDesc.h> |
|----------------------------------------|

**paramType** = std::map<std::string, std::string>

Use **make_attr_param(std::string key, std::string value)** to make attribute parameters.

***

# Chunk Desc

Each chunk of an array has its description class.

## Member variables

| type | name | notes |
| ---  | ---  | ---   |
| chunkId id_ | chunk id |
| pAttributeDesc | attrDesc_ | attribute desc |
| chunkSize | mSize_ | materialized size |
| chunkSize | cSize_ | compressed size, default: cSize == mSize or INVALID_CHUNK_SIZE |
| bool | useCompression_ | can be compressed |
| encodingType | cType_ | compressed method type, default: CompressionMethod::NONE |
| dimension | dims_ | dimensions |
| dimension | blockDims_ | block dimensions |
| coor | sp_ | start point |
| coor | ep_ | end point |
| coor | chunkCoor_ | chunk coordinate |

***

# Block Desc
Each block of a chunk has its description class.

## Member variables

| type | name | notes |
| ---  | ---  | ---   |
| blockId | id_ | Block id in a Chunk |
| blockSize | mSize_ | Materialized size |
| blockSize | mOffset_ | Memory offset in ChunkBuffer |
| dimension | dims_ | Dimensions |
| coor | blockCoor_ | Block coordinate in a Chunk |
| dataType | _dataType | Item data type |
| coor | sp_ | Start point in a Chunk |
| coor | ep_ | End point in a Chunk |
| coor | isp_ | Item start point |
| coor | iep_ | Item end point |
