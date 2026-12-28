# StaticRevisions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Available** | **bool** |  | 
**Enabled** | **bool** |  | 
**Keep** | **int32** |  | 
**Pending** | **bool** |  | 
**Versions** | **NullableInt64** |  | 
**Bytes** | **NullableInt64** |  | 

## Methods

### NewStaticRevisions

`func NewStaticRevisions(available bool, enabled bool, keep int32, pending bool, versions NullableInt64, bytes NullableInt64, ) *StaticRevisions`

NewStaticRevisions instantiates a new StaticRevisions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticRevisionsWithDefaults

`func NewStaticRevisionsWithDefaults() *StaticRevisions`

NewStaticRevisionsWithDefaults instantiates a new StaticRevisions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvailable

`func (o *StaticRevisions) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *StaticRevisions) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *StaticRevisions) SetAvailable(v bool)`

SetAvailable sets Available field to given value.


### GetEnabled

`func (o *StaticRevisions) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *StaticRevisions) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *StaticRevisions) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetKeep

`func (o *StaticRevisions) GetKeep() int32`

GetKeep returns the Keep field if non-nil, zero value otherwise.

### GetKeepOk

`func (o *StaticRevisions) GetKeepOk() (*int32, bool)`

GetKeepOk returns a tuple with the Keep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeep

`func (o *StaticRevisions) SetKeep(v int32)`

SetKeep sets Keep field to given value.


### GetPending

`func (o *StaticRevisions) GetPending() bool`

GetPending returns the Pending field if non-nil, zero value otherwise.

### GetPendingOk

`func (o *StaticRevisions) GetPendingOk() (*bool, bool)`

GetPendingOk returns a tuple with the Pending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPending

`func (o *StaticRevisions) SetPending(v bool)`

SetPending sets Pending field to given value.


### GetVersions

`func (o *StaticRevisions) GetVersions() int64`

GetVersions returns the Versions field if non-nil, zero value otherwise.

### GetVersionsOk

`func (o *StaticRevisions) GetVersionsOk() (*int64, bool)`

GetVersionsOk returns a tuple with the Versions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersions

`func (o *StaticRevisions) SetVersions(v int64)`

SetVersions sets Versions field to given value.


### SetVersionsNil

`func (o *StaticRevisions) SetVersionsNil(b bool)`

 SetVersionsNil sets the value for Versions to be an explicit nil

### UnsetVersions
`func (o *StaticRevisions) UnsetVersions()`

UnsetVersions ensures that no value is present for Versions, not even an explicit nil
### GetBytes

`func (o *StaticRevisions) GetBytes() int64`

GetBytes returns the Bytes field if non-nil, zero value otherwise.

### GetBytesOk

`func (o *StaticRevisions) GetBytesOk() (*int64, bool)`

GetBytesOk returns a tuple with the Bytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytes

`func (o *StaticRevisions) SetBytes(v int64)`

SetBytes sets Bytes field to given value.


### SetBytesNil

`func (o *StaticRevisions) SetBytesNil(b bool)`

 SetBytesNil sets the value for Bytes to be an explicit nil

### UnsetBytes
`func (o *StaticRevisions) UnsetBytes()`

UnsetBytes ensures that no value is present for Bytes, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


