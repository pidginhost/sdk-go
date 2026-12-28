# StaticBadRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | Pointer to **string** |  | [optional] 
**Message** | **string** |  | 
**Extra** | **map[string]interface{}** |  | 
**Line** | Pointer to **int32** |  | [optional] 

## Methods

### NewStaticBadRequest

`func NewStaticBadRequest(message string, extra map[string]interface{}, ) *StaticBadRequest`

NewStaticBadRequest instantiates a new StaticBadRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticBadRequestWithDefaults

`func NewStaticBadRequestWithDefaults() *StaticBadRequest`

NewStaticBadRequestWithDefaults instantiates a new StaticBadRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *StaticBadRequest) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *StaticBadRequest) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *StaticBadRequest) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *StaticBadRequest) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetMessage

`func (o *StaticBadRequest) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *StaticBadRequest) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *StaticBadRequest) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetExtra

`func (o *StaticBadRequest) GetExtra() map[string]interface{}`

GetExtra returns the Extra field if non-nil, zero value otherwise.

### GetExtraOk

`func (o *StaticBadRequest) GetExtraOk() (*map[string]interface{}, bool)`

GetExtraOk returns a tuple with the Extra field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtra

`func (o *StaticBadRequest) SetExtra(v map[string]interface{})`

SetExtra sets Extra field to given value.


### GetLine

`func (o *StaticBadRequest) GetLine() int32`

GetLine returns the Line field if non-nil, zero value otherwise.

### GetLineOk

`func (o *StaticBadRequest) GetLineOk() (*int32, bool)`

GetLineOk returns a tuple with the Line field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLine

`func (o *StaticBadRequest) SetLine(v int32)`

SetLine sets Line field to given value.

### HasLine

`func (o *StaticBadRequest) HasLine() bool`

HasLine returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


