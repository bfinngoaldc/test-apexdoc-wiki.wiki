
Provides a centralized way to load parameters for SObject handlers & plugins,
             and casts the parameters to common data types


**Group** Configuration

## Fields

### `private mockParameterByDeveloperName` → `Map<String,SObject>`


### `private parametersToLoadDuringTests` → `Set<String>`


---
## Properties

### `public CALL_STATUS_API` → `Boolean`


Indicates if Logger will make an async callout to https://api.status.salesforce.com              to get additional details about the current org, which is then stored on the Logger__c record.              Controlled by the custom metadata record LoggerParamer.CallStatusApi, or `false` as the default

### `public ENABLE_SYSTEM_MESSAGES` → `Boolean`


Indicates if Logger will append its own log entries about the logging system.              Controlled by the custom metadata record LoggerParamer.EnableLoggerSystemMessages, or `false` as the default

### `public SEND_ERROR_EMAIL_NOTIFICATIONS` → `Boolean`


Indicates if Logger will send an error email notification if any internal exceptions occur.              Controlled by the custom metadata record LoggerParamer.SendErrorEmailNotifications, or `true` as the default

### `public SYSTEM_DEBUG_MESSAGE_FORMAT` → `String`


The merge-field syntax to use when calling System.debug().              Controlled by the custom metadata record LoggerParamer.SystemDebugMessageFormat, or `{OriginLocation__c}\n{Message__c}` as the default

### `public TAGGING_IS_ENABLED` → `Boolean`


Indicates if Logger's tagging system is enabled.              Controlled by the custom metadata record LoggerParamer.EnableTagging, or `true` as the default

### `public TAG_USING_TOPICS` → `Boolean`


Indicates if Logger's tagging will use Topic and TopicAssignment for storing tags, or `false` as the default

---
## Methods
### `public static Boolean getBoolean(String parameterDeveloperName, Boolean defaultValue)`

Returns the configured value of the field `Value__c` as a `Boolean`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Boolean`|The `Boolean` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Boolean> getBooleanList(String parameterDeveloperName, List<Boolean> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Boolean&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Boolean>`|The `List<Boolean>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Date getDate(String parameterDeveloperName, Date defaultValue)`

Returns the configured value of the field `Value__c` as a `Date`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Date`|The `Date` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Date> getDateList(String parameterDeveloperName, List<Date> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Date&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Date>`|The `List<Date>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Datetime getDatetime(String parameterDeveloperName, Datetime defaultValue)`

Returns the configured value of the field `Value__c` as a `Datetime`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Datetime`|The `Datetime` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Datetime> getDatetimeList(String parameterDeveloperName, List<Datetime> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Datetime&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Datetime>`|The `List<Datetime>` value configured in the matching instance of  `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Decimal getDecimal(String parameterDeveloperName, Decimal defaultValue)`

Returns the configured value of the field `Value__c` as a `Decimal`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Decimal`|The `Decimal` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Decimal> getDecimalList(String parameterDeveloperName, List<Decimal> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Decimal&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Decimal>`|The `List<Decimal>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Double getDouble(String parameterDeveloperName, Double defaultValue)`

Returns the configured value of the field `Value__c` as a `Double`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Double`|The `Double` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Double> getDoubleList(String parameterDeveloperName, List<Double> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Double&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Double>`|The `List<Double>` value configured in the matching instance of LLoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Id getId(String parameterDeveloperName, Id defaultValue)`

Returns the configured value of the field `Value__c` as a `Id`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Id`|The `Id` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Id> getIdList(String parameterDeveloperName, List<Id> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Id&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Id>`|The `List<Id>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Integer getInteger(String parameterDeveloperName, Integer defaultValue)`

Returns the configured value of the field `Value__c` as a `Integer`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Integer`|The `Integer` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Integer> getIntegerList(String parameterDeveloperName, List<Integer> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Integer&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Integer>`|The `List<Integer>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static Long getLong(String parameterDeveloperName, Long defaultValue)`

Returns the configured value of the field `Value__c` as a `Long`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`Long`|The `Long` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<Long> getLongList(String parameterDeveloperName, List<Long> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;Long&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<Long>`|The `List<Long>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static SObject getSObject(String parameterDeveloperName, SObject defaultValue)`

Returns the configured value of the field `Value__c` as a `SObject`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`SObject`|The `SObject` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static List<SObject> getSObjectList(String parameterDeveloperName, List<SObject> defaultValue)`

Returns the configured value of the field `Value__c` as a `List&lt;SObject&gt;`

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The developer name of the instance of `LoggerParameter__mdt`|
|`defaultValue`|A default value to return instead of null|

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|The `List<SObject>` value configured in the matching instance of `LoggerParameter__mdt`                                Returns the supplied `defaultValue` when no matching parameter is found, or the parameter value is null|

### `public static String getString(String parameterDeveloperName, String defaultValue)`

This method returns the actual parameter if it exists, or if it's empty returns the default value.

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The parameter to return if it exists.|
|`defaultValue`|The default value to return when the parameter doesn't exist.|

#### Returns

|Type|Description|
|---|---|
|`String`|A string that's retrieved using the parameter if it's not empty, otherwise the string is defaulted to defaultValue.|

### `public static List<String> getStringList(String parameterDeveloperName, List<String> defaultValue)`

This method returns the value of the parameter if it exists (cast as a list of strings), or if it's empty returns the default list.

#### Parameters

|Param|Description|
|---|---|
|`parameterDeveloperName`|The parameter of the list to return if it exists.|
|`defaultValue`|The default list to return when the parameter / value doesn't exist.|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|A list that's retrieved using the parameter if it's not null, otherwise the default list is returned.|

### `private static void setMockParameter(LoggerParameter__mdt parameter)`

`TESTVISIBLE`
### `private static Object castParameterValue(String parameterDeveloperName, Type dataType)`
### `private static String loadParameterValue(String parameterDeveloperName)`
---
