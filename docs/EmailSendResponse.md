# EmailSendResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MessageId** | **string** | Id of the message to the first recipient. | 
**QueuedAt** | **string** |  | 
**Status** | [**EmailSendResponseStatusEnum**](EmailSendResponseStatusEnum.md) | Partial means that some recipients were refused. See messages.  * &#x60;queued&#x60; - queued * &#x60;partial&#x60; - partial | 
**Messages** | [**[]SentMessage**](SentMessage.md) |  | 

## Methods

### NewEmailSendResponse

`func NewEmailSendResponse(messageId string, queuedAt string, status EmailSendResponseStatusEnum, messages []SentMessage, ) *EmailSendResponse`

NewEmailSendResponse instantiates a new EmailSendResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEmailSendResponseWithDefaults

`func NewEmailSendResponseWithDefaults() *EmailSendResponse`

NewEmailSendResponseWithDefaults instantiates a new EmailSendResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessageId

`func (o *EmailSendResponse) GetMessageId() string`

GetMessageId returns the MessageId field if non-nil, zero value otherwise.

### GetMessageIdOk

`func (o *EmailSendResponse) GetMessageIdOk() (*string, bool)`

GetMessageIdOk returns a tuple with the MessageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageId

`func (o *EmailSendResponse) SetMessageId(v string)`

SetMessageId sets MessageId field to given value.


### GetQueuedAt

`func (o *EmailSendResponse) GetQueuedAt() string`

GetQueuedAt returns the QueuedAt field if non-nil, zero value otherwise.

### GetQueuedAtOk

`func (o *EmailSendResponse) GetQueuedAtOk() (*string, bool)`

GetQueuedAtOk returns a tuple with the QueuedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueuedAt

`func (o *EmailSendResponse) SetQueuedAt(v string)`

SetQueuedAt sets QueuedAt field to given value.


### GetStatus

`func (o *EmailSendResponse) GetStatus() EmailSendResponseStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *EmailSendResponse) GetStatusOk() (*EmailSendResponseStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *EmailSendResponse) SetStatus(v EmailSendResponseStatusEnum)`

SetStatus sets Status field to given value.


### GetMessages

`func (o *EmailSendResponse) GetMessages() []SentMessage`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *EmailSendResponse) GetMessagesOk() (*[]SentMessage, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *EmailSendResponse) SetMessages(v []SentMessage)`

SetMessages sets Messages field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


