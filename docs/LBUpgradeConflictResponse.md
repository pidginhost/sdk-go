# LBUpgradeConflictResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InspectionId** | Pointer to **string** |  | [optional] 
**Convergence** | Pointer to **string** |  | [optional] 
**Level** | Pointer to **NullableInt32** |  | [optional] 
**Actions** | Pointer to **[]string** |  | [optional] 
**Blockers** | Pointer to **[]string** |  | [optional] 
**CanExecute** | Pointer to **bool** |  | [optional] 
**Code** | Pointer to **string** |  | [optional] 
**Message** | Pointer to **string** |  | [optional] 
**Extra** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewLBUpgradeConflictResponse

`func NewLBUpgradeConflictResponse() *LBUpgradeConflictResponse`

NewLBUpgradeConflictResponse instantiates a new LBUpgradeConflictResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLBUpgradeConflictResponseWithDefaults

`func NewLBUpgradeConflictResponseWithDefaults() *LBUpgradeConflictResponse`

NewLBUpgradeConflictResponseWithDefaults instantiates a new LBUpgradeConflictResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInspectionId

`func (o *LBUpgradeConflictResponse) GetInspectionId() string`

GetInspectionId returns the InspectionId field if non-nil, zero value otherwise.

### GetInspectionIdOk

`func (o *LBUpgradeConflictResponse) GetInspectionIdOk() (*string, bool)`

GetInspectionIdOk returns a tuple with the InspectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInspectionId

`func (o *LBUpgradeConflictResponse) SetInspectionId(v string)`

SetInspectionId sets InspectionId field to given value.

### HasInspectionId

`func (o *LBUpgradeConflictResponse) HasInspectionId() bool`

HasInspectionId returns a boolean if a field has been set.

### GetConvergence

`func (o *LBUpgradeConflictResponse) GetConvergence() string`

GetConvergence returns the Convergence field if non-nil, zero value otherwise.

### GetConvergenceOk

`func (o *LBUpgradeConflictResponse) GetConvergenceOk() (*string, bool)`

GetConvergenceOk returns a tuple with the Convergence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConvergence

`func (o *LBUpgradeConflictResponse) SetConvergence(v string)`

SetConvergence sets Convergence field to given value.

### HasConvergence

`func (o *LBUpgradeConflictResponse) HasConvergence() bool`

HasConvergence returns a boolean if a field has been set.

### GetLevel

`func (o *LBUpgradeConflictResponse) GetLevel() int32`

GetLevel returns the Level field if non-nil, zero value otherwise.

### GetLevelOk

`func (o *LBUpgradeConflictResponse) GetLevelOk() (*int32, bool)`

GetLevelOk returns a tuple with the Level field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLevel

`func (o *LBUpgradeConflictResponse) SetLevel(v int32)`

SetLevel sets Level field to given value.

### HasLevel

`func (o *LBUpgradeConflictResponse) HasLevel() bool`

HasLevel returns a boolean if a field has been set.

### SetLevelNil

`func (o *LBUpgradeConflictResponse) SetLevelNil(b bool)`

 SetLevelNil sets the value for Level to be an explicit nil

### UnsetLevel
`func (o *LBUpgradeConflictResponse) UnsetLevel()`

UnsetLevel ensures that no value is present for Level, not even an explicit nil
### GetActions

`func (o *LBUpgradeConflictResponse) GetActions() []string`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *LBUpgradeConflictResponse) GetActionsOk() (*[]string, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *LBUpgradeConflictResponse) SetActions(v []string)`

SetActions sets Actions field to given value.

### HasActions

`func (o *LBUpgradeConflictResponse) HasActions() bool`

HasActions returns a boolean if a field has been set.

### GetBlockers

`func (o *LBUpgradeConflictResponse) GetBlockers() []string`

GetBlockers returns the Blockers field if non-nil, zero value otherwise.

### GetBlockersOk

`func (o *LBUpgradeConflictResponse) GetBlockersOk() (*[]string, bool)`

GetBlockersOk returns a tuple with the Blockers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockers

`func (o *LBUpgradeConflictResponse) SetBlockers(v []string)`

SetBlockers sets Blockers field to given value.

### HasBlockers

`func (o *LBUpgradeConflictResponse) HasBlockers() bool`

HasBlockers returns a boolean if a field has been set.

### GetCanExecute

`func (o *LBUpgradeConflictResponse) GetCanExecute() bool`

GetCanExecute returns the CanExecute field if non-nil, zero value otherwise.

### GetCanExecuteOk

`func (o *LBUpgradeConflictResponse) GetCanExecuteOk() (*bool, bool)`

GetCanExecuteOk returns a tuple with the CanExecute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanExecute

`func (o *LBUpgradeConflictResponse) SetCanExecute(v bool)`

SetCanExecute sets CanExecute field to given value.

### HasCanExecute

`func (o *LBUpgradeConflictResponse) HasCanExecute() bool`

HasCanExecute returns a boolean if a field has been set.

### GetCode

`func (o *LBUpgradeConflictResponse) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *LBUpgradeConflictResponse) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *LBUpgradeConflictResponse) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *LBUpgradeConflictResponse) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetMessage

`func (o *LBUpgradeConflictResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *LBUpgradeConflictResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *LBUpgradeConflictResponse) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *LBUpgradeConflictResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetExtra

`func (o *LBUpgradeConflictResponse) GetExtra() map[string]interface{}`

GetExtra returns the Extra field if non-nil, zero value otherwise.

### GetExtraOk

`func (o *LBUpgradeConflictResponse) GetExtraOk() (*map[string]interface{}, bool)`

GetExtraOk returns a tuple with the Extra field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtra

`func (o *LBUpgradeConflictResponse) SetExtra(v map[string]interface{})`

SetExtra sets Extra field to given value.

### HasExtra

`func (o *LBUpgradeConflictResponse) HasExtra() bool`

HasExtra returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


