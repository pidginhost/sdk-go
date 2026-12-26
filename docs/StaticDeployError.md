# StaticDeployError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  | 
**Message** | **string** |  | 
**Line** | **NullableInt32** |  | 

## Methods

### NewStaticDeployError

`func NewStaticDeployError(code string, message string, line NullableInt32, ) *StaticDeployError`

NewStaticDeployError instantiates a new StaticDeployError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticDeployErrorWithDefaults

`func NewStaticDeployErrorWithDefaults() *StaticDeployError`

NewStaticDeployErrorWithDefaults instantiates a new StaticDeployError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *StaticDeployError) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *StaticDeployError) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *StaticDeployError) SetCode(v string)`

SetCode sets Code field to given value.


### GetMessage

`func (o *StaticDeployError) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *StaticDeployError) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *StaticDeployError) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetLine

`func (o *StaticDeployError) GetLine() int32`

GetLine returns the Line field if non-nil, zero value otherwise.

### GetLineOk

`func (o *StaticDeployError) GetLineOk() (*int32, bool)`

GetLineOk returns a tuple with the Line field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLine

`func (o *StaticDeployError) SetLine(v int32)`

SetLine sets Line field to given value.


### SetLineNil

`func (o *StaticDeployError) SetLineNil(b bool)`

 SetLineNil sets the value for Line to be an explicit nil

### UnsetLine
`func (o *StaticDeployError) UnsetLine()`

UnsetLine ensures that no value is present for Line, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


