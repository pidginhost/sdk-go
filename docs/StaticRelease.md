# StaticRelease

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**CreatedAt** | **string** |  | 
**Size** | **int64** |  | 
**Note** | **string** |  | 
**Live** | **bool** |  | 
**StoredBytes** | **NullableInt64** | Space an earlier version takes by itself. Null when the panel does not report it. | 
**Incomplete** | **bool** |  | 

## Methods

### NewStaticRelease

`func NewStaticRelease(id string, createdAt string, size int64, note string, live bool, storedBytes NullableInt64, incomplete bool, ) *StaticRelease`

NewStaticRelease instantiates a new StaticRelease object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticReleaseWithDefaults

`func NewStaticReleaseWithDefaults() *StaticRelease`

NewStaticReleaseWithDefaults instantiates a new StaticRelease object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *StaticRelease) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *StaticRelease) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *StaticRelease) SetId(v string)`

SetId sets Id field to given value.


### GetCreatedAt

`func (o *StaticRelease) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *StaticRelease) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *StaticRelease) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetSize

`func (o *StaticRelease) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *StaticRelease) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *StaticRelease) SetSize(v int64)`

SetSize sets Size field to given value.


### GetNote

`func (o *StaticRelease) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *StaticRelease) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *StaticRelease) SetNote(v string)`

SetNote sets Note field to given value.


### GetLive

`func (o *StaticRelease) GetLive() bool`

GetLive returns the Live field if non-nil, zero value otherwise.

### GetLiveOk

`func (o *StaticRelease) GetLiveOk() (*bool, bool)`

GetLiveOk returns a tuple with the Live field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLive

`func (o *StaticRelease) SetLive(v bool)`

SetLive sets Live field to given value.


### GetStoredBytes

`func (o *StaticRelease) GetStoredBytes() int64`

GetStoredBytes returns the StoredBytes field if non-nil, zero value otherwise.

### GetStoredBytesOk

`func (o *StaticRelease) GetStoredBytesOk() (*int64, bool)`

GetStoredBytesOk returns a tuple with the StoredBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoredBytes

`func (o *StaticRelease) SetStoredBytes(v int64)`

SetStoredBytes sets StoredBytes field to given value.


### SetStoredBytesNil

`func (o *StaticRelease) SetStoredBytesNil(b bool)`

 SetStoredBytesNil sets the value for StoredBytes to be an explicit nil

### UnsetStoredBytes
`func (o *StaticRelease) UnsetStoredBytes()`

UnsetStoredBytes ensures that no value is present for StoredBytes, not even an explicit nil
### GetIncomplete

`func (o *StaticRelease) GetIncomplete() bool`

GetIncomplete returns the Incomplete field if non-nil, zero value otherwise.

### GetIncompleteOk

`func (o *StaticRelease) GetIncompleteOk() (*bool, bool)`

GetIncompleteOk returns a tuple with the Incomplete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncomplete

`func (o *StaticRelease) SetIncomplete(v bool)`

SetIncomplete sets Incomplete field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


