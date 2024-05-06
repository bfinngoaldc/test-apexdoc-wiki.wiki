

**Author** Booz Allen Hamilton

## Methods
### `public static List<Result> getAdditionalSigners(List<Request> flowGetAdditionalSignersRequestList)`

`INVOCABLEMETHOD`

flow-exposed DAS api call getAdditionalSigners

#### Parameters

|Param|Description|
|---|---|
|`flowGetAdditionalSignersRequestList`|`List<GetAdditionalSignersRequest>`|

#### Returns

|Type|Description|
|---|---|
|`List<Result>`|`List<GetAdditionalSignersResult>`|

---
## Classes
### FlowGetAdditionalSignersException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
FlowGetAdditionalSignersException


### Request

Apex Type for use in flows for the getAdditionalSigners api call

#### Fields

##### `public itemId` → `String`

`INVOCABLEVARIABLE` 

##### `public providerLoginSiteCode` → `String`

`INVOCABLEVARIABLE` 

##### `public providerName` → `String`

`INVOCABLEVARIABLE` 

##### `public providerUserId` → `String`

`INVOCABLEVARIABLE` 

##### `public recordId` → `Id`

`INVOCABLEVARIABLE` 

##### `public supplementalParameters` → `List&lt;String&gt;`

`INVOCABLEVARIABLE` 

---

### Result

Result Apex Type given to the flow from the api call

#### Constructors
##### `public Result(VCC_DAS_GetAdditionalSignersRS getAdditionalSignersRs)`
---
#### Fields

##### `public addedSigners` → `List&lt;String&gt;`

`INVOCABLEVARIABLE` 

---

---
