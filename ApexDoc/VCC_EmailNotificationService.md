
## Methods
### `public static List<EmailResponse> sendEmail(List<EmailInfo> emailInfoList)`

`INVOCABLEMETHOD`

This method is used to send an email(s) and return the status of the send.

#### Parameters

|Param|Description|
|---|---|
|`emailInfoList`|The list of email(s) to be sent.|

#### Returns

|Type|Description|
|---|---|
|`List<EmailResponse>`|List of EmailResponse with status and error if any.|

---
## Classes
### EmailInfo

This class is used to gather email information for sending.

#### Fields

##### `public emails` → `List&lt;String&gt;`

`INVOCABLEVARIABLE` 

Email Addresses

##### `public objectId` → `String`

`INVOCABLEVARIABLE` 

Object id which we want to send email

##### `public orgWideAddressId` → `String`

`INVOCABLEVARIABLE` 

Org Wide Address id

##### `public subject` → `String`

`INVOCABLEVARIABLE` 

Subject of the email

##### `public templateBody` → `String`

`INVOCABLEVARIABLE` 

Email Template Body

##### `public templateId` → `String`

`INVOCABLEVARIABLE` 

Email Template id

---

### EmailResponse

This class is used to return the status of the email sent.

#### Fields

##### `public error` → `String`

`INVOCABLEVARIABLE` 

Error message if any on email send.

##### `public status` → `Boolean`

`INVOCABLEVARIABLE` 

Email send status

---

---
