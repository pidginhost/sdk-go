# StaticInventory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Complete** | **bool** |  | 
**Format** | [**FormatEnum**](FormatEnum.md) |  | 
**Base** | **string** |  | 
**Hashes** | **string** |  | 

## Methods

### NewStaticInventory

`func NewStaticInventory(complete bool, format FormatEnum, base string, hashes string, ) *StaticInventory`

NewStaticInventory instantiates a new StaticInventory object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticInventoryWithDefaults

`func NewStaticInventoryWithDefaults() *StaticInventory`

NewStaticInventoryWithDefaults instantiates a new StaticInventory object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComplete

`func (o *StaticInventory) GetComplete() bool`

GetComplete returns the Complete field if non-nil, zero value otherwise.

### GetCompleteOk

`func (o *StaticInventory) GetCompleteOk() (*bool, bool)`

GetCompleteOk returns a tuple with the Complete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComplete

`func (o *StaticInventory) SetComplete(v bool)`

SetComplete sets Complete field to given value.


### GetFormat

`func (o *StaticInventory) GetFormat() FormatEnum`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *StaticInventory) GetFormatOk() (*FormatEnum, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *StaticInventory) SetFormat(v FormatEnum)`

SetFormat sets Format field to given value.


### GetBase

`func (o *StaticInventory) GetBase() string`

GetBase returns the Base field if non-nil, zero value otherwise.

### GetBaseOk

`func (o *StaticInventory) GetBaseOk() (*string, bool)`

GetBaseOk returns a tuple with the Base field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBase

`func (o *StaticInventory) SetBase(v string)`

SetBase sets Base field to given value.


### GetHashes

`func (o *StaticInventory) GetHashes() string`

GetHashes returns the Hashes field if non-nil, zero value otherwise.

### GetHashesOk

`func (o *StaticInventory) GetHashesOk() (*string, bool)`

GetHashesOk returns a tuple with the Hashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashes

`func (o *StaticInventory) SetHashes(v string)`

SetHashes sets Hashes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


