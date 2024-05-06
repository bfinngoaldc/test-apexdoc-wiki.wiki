

**Author** Booz Allen Hamilton

## Methods
### `public String generateTransactionId(VCC_DAS dasEndpoint, Id progressNoteOrAddendumId)`
### `public String getProviderDuz(Id userId, String siteCode)`

get the provider duz for the given user id

#### Parameters

|Param|Description|
|---|---|
|`userId`|The `Id` of the user who's duz is needed|
|`siteCode`|The `String` siteCode of where the duz is located|

#### Returns

|Type|Description|
|---|---|
|`String`|`String` the duz|

### `public String getRecordTypeApiName(SObject noteSObject)`

Gives the record type for vdif/das-related sobjects. As I write this I wonder if this could be future proofed in the case that Addendums get record types.

#### Parameters

|Param|Description|
|---|---|
|`noteSObject`|The note sobject|

#### Returns

|Type|Description|
|---|---|
|`String`|`String` record type for `VCC_Progress_Note__c`. For `VCC_Addendum__c`, returns "VCC_Addendum__c". `null` otherwise.|

---
## Classes
### GetRecordTypeApiNameException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
GetRecordTypeApiNameException


---
