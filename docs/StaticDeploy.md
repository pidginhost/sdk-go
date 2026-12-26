# StaticDeploy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**State** | **string** |  | 
**Note** | **string** |  | 
**Size** | **int64** |  | 
**Received** | **int64** |  | 
**Notices** | **[]string** |  | 
**Error** | [**NullableStaticDeployError**](StaticDeployError.md) |  | 
**CreatedAt** | **string** |  | 

## Methods

### NewStaticDeploy

`func NewStaticDeploy(id string, state string, note string, size int64, received int64, notices []string, error_ NullableStaticDeployError, createdAt string, ) *StaticDeploy`

NewStaticDeploy instantiates a new StaticDeploy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticDeployWithDefaults

`func NewStaticDeployWithDefaults() *StaticDeploy`

NewStaticDeployWithDefaults instantiates a new StaticDeploy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *StaticDeploy) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *StaticDeploy) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *StaticDeploy) SetId(v string)`

SetId sets Id field to given value.


### GetState

`func (o *StaticDeploy) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *StaticDeploy) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *StaticDeploy) SetState(v string)`

SetState sets State field to given value.


### GetNote

`func (o *StaticDeploy) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *StaticDeploy) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *StaticDeploy) SetNote(v string)`

SetNote sets Note field to given value.


### GetSize

`func (o *StaticDeploy) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *StaticDeploy) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *StaticDeploy) SetSize(v int64)`

SetSize sets Size field to given value.


### GetReceived

`func (o *StaticDeploy) GetReceived() int64`

GetReceived returns the Received field if non-nil, zero value otherwise.

### GetReceivedOk

`func (o *StaticDeploy) GetReceivedOk() (*int64, bool)`

GetReceivedOk returns a tuple with the Received field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceived

`func (o *StaticDeploy) SetReceived(v int64)`

SetReceived sets Received field to given value.


### GetNotices

`func (o *StaticDeploy) GetNotices() []string`

GetNotices returns the Notices field if non-nil, zero value otherwise.

### GetNoticesOk

`func (o *StaticDeploy) GetNoticesOk() (*[]string, bool)`

GetNoticesOk returns a tuple with the Notices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotices

`func (o *StaticDeploy) SetNotices(v []string)`

SetNotices sets Notices field to given value.


### GetError

`func (o *StaticDeploy) GetError() StaticDeployError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *StaticDeploy) GetErrorOk() (*StaticDeployError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *StaticDeploy) SetError(v StaticDeployError)`

SetError sets Error field to given value.


### SetErrorNil

`func (o *StaticDeploy) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *StaticDeploy) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil
### GetCreatedAt

`func (o *StaticDeploy) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *StaticDeploy) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *StaticDeploy) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


