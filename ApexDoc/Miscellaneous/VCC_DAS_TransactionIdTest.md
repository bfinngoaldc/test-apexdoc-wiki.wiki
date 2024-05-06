## Methods
### `private static Id getMockId(System sobjectType)`

Created as a temporary solution to mock SObject id's until BAH-prefixed classes become available in 1.10.0

#### Parameters

|Param|Description|
|---|---|
|`sobjectType`|the type of sobject to generate a mock Id for|

#### Returns

|Type|Description|
|---|---|
|`Id`|mock `Id` for the given SObject type|


**Deprecated** after 1.9.1 use VATEST_IdFactory

### `private static void unitValidateConstructorNullArgs()`

`ISTEST`

this test validates that validateConstructor throws an `InstantiationException` with the correct exception message when both constructor args are null

### `private static void unitValidateConstructorFirstArgNull()`

`ISTEST`

this test validates that validateConstructor throws an `InstantiationException` with the correct exception message when the first constructor arg is null

### `private static void unitValidateConstructorSecondArgNull()`

`ISTEST`

this test validates that validateConstructor throws an `InstantiationException` with the correct exception message when the second constructor arg is null

### `private static void unitValidateConstructorUnmappedEndpoint()`

`ISTEST`

this test validates that validateConstructor throws an `InstantiationException` with the correct exception message when the `VCC_DAS.Endpoint` provided does not have an associated string mapped to it

### `private static void unitValidateConstructorBadIdType()`

`ISTEST`

this test validates that validateConstructor throws an `InstantiationException` with the correct message when an Id for an unsupported SObject is provided (anything other than VCC_Progress_Note__c or VCC_Addendum__c)

### `private static void unitValidateConstructorIdPositive()`

`ISTEST`

this test validates that validateConstructor DOES NOT throw an `InstantiationException` when a valid Id is provided

### `private static void unitToStringPositive()`

`ISTEST`

this test validates that the x-conversationId string is composed of its part properly.

### `private static void funcFullTestPositive()`

`ISTEST`

full positive test that uses private 'TestVisible' class members to validate the correct output

---
