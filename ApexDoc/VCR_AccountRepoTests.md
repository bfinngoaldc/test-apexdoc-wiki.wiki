
`ISTEST`

VCR_AccountRepo Tests


**Author** Booz Allen Hamilton


**Date** 2/2/24


**Group** Depeche Code


**See** [VCR_AccountRepo for class being tested NOTE: Suppressing warning for PMD.ApexUnitTestClassShouldHaveRunAs as there is no need to use System.RunAs for the  Repository functional tests.](VCR_AccountRepo for class being tested NOTE: Suppressing warning for PMD.ApexUnitTestClassShouldHaveRunAs as there is no need to use System.RunAs for the  Repository functional tests.)

## Methods
### `private static void buildData()`

`TESTSETUP`

Build test data for use in test methods

### `private static void unitTestFetchPersonAccountsWithContactInfoNoRecordsPositive()`

`ISTEST`

Test fetching PersonAccounts with Contact details for success path when there are no PersonAccounts

### `private static void unitTestFetchPersonAccountsWithContactInfoPositive()`

`ISTEST`

Test fetching PersonAccounts with Contact details for success path

---
## Classes
### VCR_TestPersonAccountDefaults

This is a custom defaults class for handling PersonAccount field defaults to
 instantiate in the tests


**Implemented types**

[VATEST_SObjectFactory.FieldDefaults](VATEST_SObjectFactory.FieldDefaults)

#### Methods
##### `public Map&lt;Schema.SObjectField,Object&gt; getFieldDefaults(SObject prototype)`

Interface required method returning default values for fields

###### Parameters

|Param|Description|
|---|---|
|`prototype`|SObject - any constructed SObject to populate|

###### Returns

|Type|Description|
|---|---|
|`Map&lt;Schema.SObjectField,Object&gt;`|Map&lt;Schema.SObjectField, Object&gt; map of fields and default values|

---

---
