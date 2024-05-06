

**Author** Booz Allen Hamilton


**Since** 2-7-24

## Methods
### `public PageReference getFlowRedirectPageReference(String targetFlowName, String targetRecordId)`

getFlowRedirectPageReference retrieves a PageReference to the specified Flow, adding the current record ID as a parameter and adding the flow name                                           allowing automatic redirection to the flow when called.

#### Parameters

|Param|Description|
|---|---|
|`targetFlowName`|Name of the flow to start|
|`targetRecordId`|Incoming Record ID|

#### Returns

|Type|Description|
|---|---|
|`PageReference`|PageReference Redirect to the Flow page with the current record ID as a parameter.|

#### Example
```apex
'new VCC_PageRefHelper().getFlowRedirectPageReference(targetFlowName, targetRecordId);'
```


---
