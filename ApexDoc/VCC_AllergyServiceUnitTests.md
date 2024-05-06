
`ISTEST`

Unit Tests for the Allergy Service class.


**Author** Jonah Welt


**Since** 1/22/2024


**See** [VCC_AllergyService](../API---Bridg---Allergy/VCC_AllergyService.md)


**See** [VCC_AllergyControllerTest  Suppressing PMD rule enforcing use of System.runAs() to avoid false positives caused by System.runAs() being invoked in helperMethod 'getTestAllergy()'.  Each test method calls a private test util function called 'getTestAllergy(userToRunAs, request)' which wraps the tested method  in test.StartTest/StopTest and System.RunAs(). This allows us to not repeat this boilerplate in every unit test, and potentially reuse it for different personas.](VCC_AllergyControllerTest  Suppressing PMD rule enforcing use of System.runAs() to avoid false positives caused by System.runAs() being invoked in helperMethod 'getTestAllergy()'.  Each test method calls a private test util function called 'getTestAllergy(userToRunAs, request)' which wraps the tested method  in test.StartTest/StopTest and System.RunAs(). This allows us to not repeat this boilerplate in every unit test, and potentially reuse it for different personas.)

## Fields

### `private MOLLY_MIN_ACCESS` → `User`


### `private SYSTEM_UNDER_TEST` → `VCC_AllergyService`


---
## Methods
### `private static void unitTestGetAllergyNullParamNegative()`

`ISTEST`

Pass a null object to the Service method. Assert that System can handle Null input.

### `private static void unitTestGetAllergyRequestWithNullPropertiesNegative()`

`ISTEST`

Passes a request with null field values to the getAllergy() method.              Current code is supposed to return null.

### `private static void unitTestSetInternalEnviornmentVariablePositive()`

`ISTEST`

Tests that the member enviornment variable used in the Allergy gets set when it is null.

### `private static void unitTestOffSetStartDatePositive()`

`ISTEST`

Tests that the StartDate is offset correctly. Cannot currently be unit tested.

### `private static void unitTestOffSetStartDateLeapYearNegative()`

`ISTEST`

Tests that the StartDate is offset correctly during leap years. Cannot currently be unit tested.

### `private static void unitTestOffSetStartDateDaylightSavingsNegative()`

`ISTEST`

Tests that the date passed into the StartDate is offset correctly during the edge case of a request during Daylight savings.

### `private static void unitTestSetNationalIDPositive()`

`ISTEST`

Tests that the nationalID request body parameter is correctly set.

### `private static void unitTestSetNationalIDWhenQuerySelectorThrowsNPENegative()`

`ISTEST`

Test that asserts expected behavior of the VCC_QuerySelector when it throws a NPE. Is this fair?

### `private static VCC_AllergyResponseWrp testGetAllergy(User userToRunAs, VCC_AllergyLightningRequestWrp request)`

Calls  the getAllergy() method as the user passed in the function.

#### Parameters

|Param|Description|
|---|---|
|`userToRunAs`|`User` to run the getAllergy Service method as.|
|`request`|`VCC_AllergyLightningRequestWrp` object passed to VCC_AllergyService.getAllergy|

#### Returns

|Type|Description|
|---|---|
|`VCC_AllergyResponseWrp`|`VCC_AllergyResponseWrp` returns object from VCC_AllergyService.getAllergy() method.|


**See** [VCC_AllergyService VCC_AllergyResponseWrp](VCC_AllergyService VCC_AllergyResponseWrp)

---
