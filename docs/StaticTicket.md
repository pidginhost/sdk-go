# StaticTicket

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Ticket** | **string** |  | 
**UploadUrl** | **string** |  | 
**ExpiresAt** | **string** |  | 
**SliceBytes** | **int64** |  | 
**ArchiveBytes** | **int64** |  | 

## Methods

### NewStaticTicket

`func NewStaticTicket(id string, ticket string, uploadUrl string, expiresAt string, sliceBytes int64, archiveBytes int64, ) *StaticTicket`

NewStaticTicket instantiates a new StaticTicket object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticTicketWithDefaults

`func NewStaticTicketWithDefaults() *StaticTicket`

NewStaticTicketWithDefaults instantiates a new StaticTicket object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *StaticTicket) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *StaticTicket) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *StaticTicket) SetId(v string)`

SetId sets Id field to given value.


### GetTicket

`func (o *StaticTicket) GetTicket() string`

GetTicket returns the Ticket field if non-nil, zero value otherwise.

### GetTicketOk

`func (o *StaticTicket) GetTicketOk() (*string, bool)`

GetTicketOk returns a tuple with the Ticket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTicket

`func (o *StaticTicket) SetTicket(v string)`

SetTicket sets Ticket field to given value.


### GetUploadUrl

`func (o *StaticTicket) GetUploadUrl() string`

GetUploadUrl returns the UploadUrl field if non-nil, zero value otherwise.

### GetUploadUrlOk

`func (o *StaticTicket) GetUploadUrlOk() (*string, bool)`

GetUploadUrlOk returns a tuple with the UploadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadUrl

`func (o *StaticTicket) SetUploadUrl(v string)`

SetUploadUrl sets UploadUrl field to given value.


### GetExpiresAt

`func (o *StaticTicket) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *StaticTicket) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *StaticTicket) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.


### GetSliceBytes

`func (o *StaticTicket) GetSliceBytes() int64`

GetSliceBytes returns the SliceBytes field if non-nil, zero value otherwise.

### GetSliceBytesOk

`func (o *StaticTicket) GetSliceBytesOk() (*int64, bool)`

GetSliceBytesOk returns a tuple with the SliceBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSliceBytes

`func (o *StaticTicket) SetSliceBytes(v int64)`

SetSliceBytes sets SliceBytes field to given value.


### GetArchiveBytes

`func (o *StaticTicket) GetArchiveBytes() int64`

GetArchiveBytes returns the ArchiveBytes field if non-nil, zero value otherwise.

### GetArchiveBytesOk

`func (o *StaticTicket) GetArchiveBytesOk() (*int64, bool)`

GetArchiveBytesOk returns a tuple with the ArchiveBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchiveBytes

`func (o *StaticTicket) SetArchiveBytes(v int64)`

SetArchiveBytes sets ArchiveBytes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


