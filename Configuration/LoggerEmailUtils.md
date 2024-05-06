
Builds and sends email notifications when internal exceptions occur within the logging system


**Group** Configuration

## Properties

### `private CACHED_APEX_ERROR_RECIPIENTS` → `List<String>`

`TESTVISIBLE` 

### `private IS_EMAIL_DELIVERABILITY_ENABLED` → `Boolean`


### `private SENT_EMAILS` → `List<Messaging.SingleEmailMessage>`

`TESTVISIBLE` 

---
## Methods
### `public static void sendErrorEmail(Schema sobjectType, List<Database.SaveResult> saveResults)`

Sends an error email notification to the org's list of Apex Exception Email recipients,              configured under Setup --&gt; Email --&gt; Apex Exception Email

#### Parameters

|Param|Description|
|---|---|
|`sobjectType`|The SObjectType of records being saved.|
|`saveResults`|The list of Database.SaveResult instances to use in the email.                     If no errors are found in the provided list, then no email will be sent.|

### `public static void sendErrorEmail(Schema sobjectType, List<Database.UpsertResult> upsertResults)`

Sends an error email notification to the org's list of Apex Exception Email recipients,              configured under Setup --&gt; Email --&gt; Apex Exception Email

#### Parameters

|Param|Description|
|---|---|
|`sobjectType`|The SObjectType of records being saved.|
|`upsertResults`|The list of Database.UpsertResult instances to use in the email.                     If no errors are found in the provided list, then no email will be sent.|

### `private static void sendErrorEmail(Schema sobjectType, List<String> errorMessages)`

`SUPPRESSWARNINGS`
### `private static List<String> getErrorMessages(List<Database.SaveResult> saveResults)`
### `private static List<String> getErrorMessages(List<Database.UpsertResult> upsertResults)`
### `private static void sendEmail(Messaging message)`

`SUPPRESSWARNINGS`
### `private static String buildSubject(List<String> errorMessages)`
### `private static String buildHtmlBody(Schema sobjectType, List<String> errorMessages)`
### `private static List<String> queryApexErrrorRecipients()`

`SUPPRESSWARNINGS`
---
