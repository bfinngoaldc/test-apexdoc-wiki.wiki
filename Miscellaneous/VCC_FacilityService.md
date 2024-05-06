

**Class** VCC_FacilityService A class for processing and searching for providers in healthcare facility context.

## Fields

### `private FACILITY_ID_REGEX` → `String`


three matching groups: 1: one or more lowercase letters followed by an underscore 2: 3 or more digits 3: one or more upper or lowercase letters groups 1 and 3 are optional

### `private privateInstance` → `VCC_FacilityService`

`TESTVISIBLE` 

---
## Properties

### `public instance` → `VCC_FacilityService`


Legacy Facility Service Code End ---------------------------------------------------------------------------------------------------------------------------------- New Facility Service Code Start

---
## Methods
### `public static List<VCC_VdifGetProvidersBySiteRS.ProviderTO> searchProviders(Schema facility, String searchString, String vdifToken)`

Searches for a list of providers using a Schema.Location object, a search string, and an authentication token.

#### Parameters

|Param|Description|
|---|---|
|`facility`|The Schema.Location object which contains the details of the facility.|
|`searchString`|The string that might match some criteria of the providers to be found.|
|`vdifToken`|The authentication token used for the session or task.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_VdifGetProvidersBySiteRS.ProviderTO>`|List<VCC_VdifGetProvidersBySiteRS.ProviderTO> A list of ProviderTO objects that match the given search string in the provided facility.|

### `public static List<VCC_VdifGetProvidersBySiteRS.ProviderTO> searchProviders(HealthcareFacility facility, String searchString, String vdifToken)`

This function is used to search for providers based on input parameters.

#### Parameters

|Param|Description|
|---|---|
|`facility`|The healthcare facility object.|
|`searchString`|A string value which could be part of a provider's name, id, etc.|
|`vdifToken`|A token for authenticating the Vdif service.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_VdifGetProvidersBySiteRS.ProviderTO>`|List<VCC_VdifGetProvidersBySiteRS.ProviderTO> Returns a list of provider objects associated with a given site.|

### `public static List<VCC_VdifGetProvidersBySiteRS.ProviderTO> searchProviders(String siteCode, String searchString, String vdifToken)`

This function searches for providers using the siteCode, searchString, and a vdifToken.

#### Parameters

|Param|Description|
|---|---|
|`siteCode`|A string that represents the site code where the search is conducted.|
|`searchString`|A string that represents the search query used to find the providers.|
|`vdifToken`|A string that represents the provider userId used for authentication in the request.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_VdifGetProvidersBySiteRS.ProviderTO>`|List<VCC_VdifGetProvidersBySiteRS.ProviderTO> Returns a list of ProviderTO objects. The list might be empty if there is no provider that matches the condition.|

### `private static VCC_Stub stub()`

`TESTVISIBLE`
### `public FacilityId parseFacilityId(String facilityId)`

This method is used to parse a given facility ID.

#### Parameters

|Param|Description|
|---|---|
|`facilityId`|The facility ID to be parsed.|

#### Returns

|Type|Description|
|---|---|
|`FacilityId`|FacilityId Returns a FacilityId object consisting of three parts: prefix, facilityNumber, and postfix. If the parsing does not find matches, it will return a new FacilityId object with all its fields set to null.|

---
## Classes
### FacilityId

This method is used to search for providers using a facility ID, a search string, and an authentication token.

#### Fields

##### `public facilityNumber` → `String`


##### `public postfix` → `String`


##### `public prefix` → `String`


---
#### Methods
##### `public override String toString()`

This method is used to convert a facility ID into a string.

###### Returns

|Type|Description|
|---|---|
|`String`|String Returns a string that represents the facility ID.|

##### `public Boolean equals(Object obj)`

This method is used to compare two facility IDs.

###### Parameters

|Param|Description|
|---|---|
|`obj`|The facility ID to be compared.|

###### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean Returns true if the two facility IDs are equal; otherwise, returns false.|

##### `public Integer hashCode()`

This method is used to generate a hash code for the facility ID.

###### Returns

|Type|Description|
|---|---|
|`Integer`|Integer Returns an integer that represents the hash code of the facility ID.|

---

---
