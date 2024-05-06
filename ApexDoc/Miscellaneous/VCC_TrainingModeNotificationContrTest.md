
VCC_TrainingModeNotificationContrTest


**Author** Liberty


**Date** 12/7/2021 updated 01/16/2024 by Kyle Martin - PMD compliance

## Fields

### `private usernameTestPrefix` → `String`


---
## Methods
### `public static void makeData()`

`TESTSETUP`

creating test user to run test as

### `public static User getTestUser()`

retrieves the test user from setup

#### Returns

|Type|Description|
|---|---|
|`User`|`User`|

### `private static void ctor()`

`ISTEST`

testing the constructor

### `private static void getModel()`

`ISTEST`

testing the getModel method

### `private static void resetMyTrainingData()`

`ISTEST`

testing the resetMyTrainingData method

### `private static void resetTrainingDataForUsers()`

`ISTEST`

testing the resetTrainingDataForUsers method

### `private static void model()`

`ISTEST`

testing the model is initialized with true in the isTrainingModeEnabled field

---
