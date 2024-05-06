
VCC_TrainingModeNotificationController


**Author** Liberty


**Date** 12/6/2021

## Fields

### `private IS_TRAINEE` → `Boolean`


### `private IS_TRAINER` → `Boolean`


### `private IS_TRAINING_MODE_ENABLED` → `Boolean`


---
## Methods
### `public static Model getModel()`

`AURAENABLED`
### `public static String resetMyTrainingData()`

`AURAENABLED`
### `public static String resetTrainingDataForUsers(List<String> userIds)`

`AURAENABLED`
### `public static AsyncApexJob checkJobStatus(String asyncApexJobId)`

`AURAENABLED`
### `private static List<TrainingUser> getTrainingUsers()`
---
## Classes
### Model
#### Constructors
##### `public Model()`
---
#### Properties

##### `public isTrainee` → `Boolean`

`AURAENABLED` 

##### `public isTrainer` → `Boolean`

`AURAENABLED` 

##### `public isTrainingModeEnabled` → `Boolean`

`AURAENABLED` 

##### `public trainingUsers` → `List&lt;TrainingUser&gt;`

`AURAENABLED` 

---

### TrainingUser
#### Constructors
##### `public TrainingUser()`
##### `public TrainingUser(String assigneeId, String firstName, String lastName, String username, String employeeNumber)`
---
#### Properties

##### `public employeeNumber` → `String`

`AURAENABLED` 

##### `public firstName` → `String`

`AURAENABLED` 

##### `public lastName` → `String`

`AURAENABLED` 

##### `public userId` → `String`

`AURAENABLED` 

##### `public username` → `String`

`AURAENABLED` 

---

---
