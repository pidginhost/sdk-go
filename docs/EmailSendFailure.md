# EmailSendFailure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** |  | 
**Messages** | Pointer to [**[]SentMessage**](SentMessage.md) |  | [optional] 

## Methods

### NewEmailSendFailure

`func NewEmailSendFailure(message string, ) *EmailSendFailure`

NewEmailSendFailure instantiates a new EmailSendFailure object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEmailSendFailureWithDefaults

`func NewEmailSendFailureWithDefaults() *EmailSendFailure`

NewEmailSendFailureWithDefaults instantiates a new EmailSendFailure object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *EmailSendFailure) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *EmailSendFailure) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *EmailSendFailure) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetMessages

`func (o *EmailSendFailure) GetMessages() []SentMessage`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *EmailSendFailure) GetMessagesOk() (*[]SentMessage, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *EmailSendFailure) SetMessages(v []SentMessage)`

SetMessages sets Messages field to given value.

### HasMessages

`func (o *EmailSendFailure) HasMessages() bool`

HasMessages returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


