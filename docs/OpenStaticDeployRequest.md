# OpenStaticDeployRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Size** | **int64** |  | 
**Sha256** | **string** |  | 
**Note** | Pointer to **string** |  | [optional] [default to ""]

## Methods

### NewOpenStaticDeployRequest

`func NewOpenStaticDeployRequest(size int64, sha256 string, ) *OpenStaticDeployRequest`

NewOpenStaticDeployRequest instantiates a new OpenStaticDeployRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpenStaticDeployRequestWithDefaults

`func NewOpenStaticDeployRequestWithDefaults() *OpenStaticDeployRequest`

NewOpenStaticDeployRequestWithDefaults instantiates a new OpenStaticDeployRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSize

`func (o *OpenStaticDeployRequest) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *OpenStaticDeployRequest) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *OpenStaticDeployRequest) SetSize(v int64)`

SetSize sets Size field to given value.


### GetSha256

`func (o *OpenStaticDeployRequest) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *OpenStaticDeployRequest) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *OpenStaticDeployRequest) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetNote

`func (o *OpenStaticDeployRequest) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *OpenStaticDeployRequest) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *OpenStaticDeployRequest) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *OpenStaticDeployRequest) HasNote() bool`

HasNote returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


