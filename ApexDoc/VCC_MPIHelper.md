

**Group** API - MPI


**Author** Various VAHC Devs.


**Since** 6/30/2021


**Author** Patrick Skamarak


**Since** 02/08/2024 CCCM-29964

## Fields

### `private NULL_ARG_MESSAGE` → `String`

`TESTVISIBLE` 

---
## Methods
### `public static Account updateESRFields(Account account, VCC_MPIParser esrDetails)`

updateESRFields

#### Parameters

|Param|Description|
|---|---|
|`account`|Current account|
|`esrDetails`|Detailed returned from callout|

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

### `private static void setPrimaryFacility(Account account, VCC_MPIParser esrDetails)`

setPrimaryFacility

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`esrDetails`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setEnrolled(Account account, VCC_MPIParser esrDetails)`

setEnrolled

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`esrDetails`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setContacts(Account account, VCC_MPIParser esrDetails)`

setContacts

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`esrDetails`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setContact(Account account, VCC_MPIParser association)`

setContact

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`association`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `public static void updateAccountNameFromMpi(String accountId, VCC_MPIParser mviData)`

if the account First/Middle/LastName fields differ from first/middle/lastName from MPI, update it

#### Parameters

|Param|Description|
|---|---|
|`accountId`|`Account` Id, in string form, of the account to update|
|`mviData`|`VCC_MPIParser.MPI` data from MPI from which the name data comes|


**Deprecated** after 1.9.0 do not use this method without checking with Lisa M. or Patrick S. we are meant to start using the MPI package provided by DTC. This method was made as a (probably) one-time exception.

### `public static void updateESR(String recordId, VCC_MPIParser esrDetails)`

Performs update on ESR.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`esrDetails`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `public static void getFacilityNames(List<VCC_MPIParser.MedicalCenterFacility> facilityList)`

Loads Facility Names into the Facility Map.

#### Parameters

|Param|Description|
|---|---|
|`facilityList`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `public static String generateMPIBody(String icn, Set<String> datasets)`

Generates MPI body

#### Parameters

|Param|Description|
|---|---|
|`icn`||
|`datasets`|additional datasets are BGS and EE, eg.: "datasets": ["BGS", "VA_PROFILE", "EE"]|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static Account updateVAProfileFields(Account account, VCC_MPIParser vaProfileData)`

update VA Profile Fields

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

### `public static Account updateVAProfileFields(Account account, VCC_MPIParser vaProfileData)`

update VA Profile Fields

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`Account`|Account|

### `private static void setEmail(Account account, VCC_MPIParser vaProfileData)`

setEmail

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setEmail(Account account, VCC_MPIParser vaProfileData)`

setEmail

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setPhone(Account account, VCC_MPIParser vaProfileData)`

setPhone

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setPhone(Account account, VCC_MPIParser vaProfileData)`

setPhone

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setAddress(Account account, List<VCC_MPIParser.VAProfileAddress> addresses)`

setAddress

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`addresses`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setBillingAddress(Account account, VCC_MPIParser address)`

setBillingAddress

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`address`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `private static void setPersonAddress(Account account, VCC_MPIParser address)`

setPersonAddress

#### Parameters

|Param|Description|
|---|---|
|`account`||
|`address`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `public static void updateVAProfile(String recordId, VCC_MPIParser vaProfileData)`

Updates the VA Profile.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `public static void updateVAProfile(String recordId, VCC_MPIParser vaProfileData)`

Updates the VA Profile.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`vaProfileData`||

#### Returns

|Type|Description|
|---|---|
|`void`|Nothing|

### `public static Map<Id,Map<String,String>> getPatientParameters(String recordId)`

Fetches Patient Params related to the Account.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`Map<Id,Map<String,String>>`|Map<Id, Map<String, String>>|

---
## Classes
### UpdatePatientNameException

**Inheritance**

UpdatePatientNameException


### VAHCException

Exception extender method


**Inheritance**

VAHCException


---
