

**Author** Liberty


**Date** 12/9/2021

## Fields

### `public personAccountRecordTypeId` → `Id`


---
## Methods
### `public Account createMasterPersonAccount(List<Account> existingMasterTrainingModeAccounts, VCC_TrainingModeAccount trainingModeAccount)`

Training mode method for creating master person account.

#### Parameters

|Param|Description|
|---|---|
|`existingMasterTrainingModeAccounts`|existing training mode accounts|
|`trainingModeAccount`|training mode account|

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

### `private Account getExistingTrainingModeAccount(List<Account> existingMasterTrainingModeAccounts, VCC_TrainingModeAccount account)`

`TESTVISIBLE`

Test visible method to get existing training mode account.

#### Parameters

|Param|Description|
|---|---|
|`existingMasterTrainingModeAccounts`|existing master training mode accounts|
|`account`|training mode account|

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

### `public Account createPersonAccount(User user, VCC_TrainingModeAccount trainingModeAccount)`

Creates an account from training mode account data.

#### Parameters

|Param|Description|
|---|---|
|`user`|user used to derive account name|
|`trainingModeAccount`|training mode account|

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

### `public void setAccontGender(Account account, String genderString)`

Given gender string, sets appropriate value on Account.HealthCloudGA__Gender__pc

#### Parameters

|Param|Description|
|---|---|
|`account`|account to receive the gender value|
|`genderString`|MPI gender value|

### `public void setAccountPersonBirthdate(Account account, String dobString)`

Given dob string, sets Account.PersonBirthdate

#### Parameters

|Param|Description|
|---|---|
|`account`|account to receive the dob value|
|`dobString`|MPI dob string|

### `public void setAccountDateOfBirthText(Account account, String dobString)`

Given dob string, sets Account.VCC_Date_of_Birth_Text__pc

#### Parameters

|Param|Description|
|---|---|
|`account`|account to receive the dob value|
|`dobString`|MPI dob string|

### `public void setAccountDateOfDeath(Account account, String dodString)`

Given dod string, sets Account.HealthCloudGA__DeceasedDate__pc

#### Parameters

|Param|Description|
|---|---|
|`account`|account to receive the dob value|
|`dodString`|MPI dod string|

### `public Account createPersonAccount(Map<String,Object> javaScriptObject)`

Creates an account from MPI vetRetrieve response

#### Parameters

|Param|Description|
|---|---|
|`javaScriptObject`|MPI vetRetrieve response|

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

---
